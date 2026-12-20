---
date: 2026-12-20
slug: declarative-vlans-ha-pihole-adblocking
authors: [austin]
categories:
  - Infrastructure
  - Kubernetes
  - Nix
tags:
  - homelab
  - unifi
  - vlans
  - opentofu
  - blocky
  - keepalived
  - raspberry-pi
  - pihole
  - dns
  - k3s
  - argocd
  - nixos
  - nix-darwin
  - prometheus
  - grafana
  - adblocking
  - security
---

# Star Wars VLANs, Off-Cluster DNS on NixOS Pis, and Finally Fixing Home Ad-Blocking

In [my last post](hardening-my-homelab-defense-in-depth.md), I spent a lot of time locking down
the cluster from the Tailscale edge all the way down to individual pods. Right after that
wrapped up, two new robot vacuums showed up at the house. Plugging cloud-connected vacuums onto
the same flat network as our laptops and phones felt like undoing half of what I had just built.

What started as a quick afternoon project ("let's throw the vacuums on an IoT VLAN") turned into
a full weekend overhaul of how the house handles networking, DNS, and ad-blocking. Along the way
I built out HA Pi-hole on Kubernetes, realized I didn't actually trust my house internet to a
single cluster, pulled three Raspberry Pis out of a drawer, switched everything over to Blocky,
and learned the hard way why you can still get blasted with ads even when your DNS blocker is
working fine.

!!! abstract "TL;DR"
    - **Segmented the house in OpenTofu:** Split UniFi into proper VLANs with Star Wars names
      (Trusted LAN, Homelab, IoT, Guest with a scannable QR code, and a separate isolated Work
      VLAN that stays untouched by IPS and ad-blocking).
    - **Moved Primary DNS off Kubernetes:** Started with HA Pi-hole on k3s, hit the friction of
      managing SQLite in GitOps and tying house DNS to one cluster, and switched to **Blocky**
      across two independent failure domains—two headless NixOS Raspberry Pis running Keepalived
      as Primary DNS, a stateless Blocky backup on k3s as Secondary DNS, and a third Pi running
      Uptime Kuma to watch the cluster from the outside.
    - **Closed the browser leaks:** Fixed DNS-over-HTTPS and iCloud Private Relay bypasses, hit
      macOS's guardrails around browser policies, and started migrating personal machines to a
      de-bloated Brave setup.
    - **Kept it real:** Caught a few painful gotchas along the way—from Cloudflare's TLS cert
      refusing its own IP to Prometheus silently ignoring every alert rule I wrote.

<!-- more -->

## Starting with the network: VLANs, Star Wars names, and keeping the peace at home

Before this weekend, our smart-home gear lived on a 2.4 GHz SSID bridged straight onto the same
default LAN as our Macs, phones, and Apple TVs. Meanwhile, the firewall between my workstations
and the homelab subnet was still wide open, IPS was only watching one VLAN while whitelisting
the entire cluster subnet, and we didn't have a real Guest Wi-Fi.

Everything—VLANs, Wi-Fi networks, Zone-Based Firewall rules, switch ports, and IPS settings—now
lives in `infrastructure/unifi/` in OpenTofu and rolls out through Digger CI. And because a
homelab should still be fun, the Original Trilogy finally got completed in UniFi:

```mermaid
flowchart TB
    subgraph Zones["UDM Pro SE Zone-Based Firewall (OpenTofu)"]
        INT["Internal Zone<br/>Episode IV - A New LAN (10.0.20.0/24)<br/>SSID: Episode V - The LAN Strikes Back<br/>DHCP DNS: .200 / .205 | IPS: On"]

        subgraph LAB["Homelab Zone — Kamino (10.0.10.0/24) | IPS: On"]
            PIS["Primary DNS — Keepalived VRRP (.200)<br/>pi-1 (.110) + pi-2 (.111)<br/>NixOS ARM64 + Blocky (DoT -> 1.1.1.2)"]
            K3S["k3s Cluster (.100-.105)<br/>Secondary DNS: Blocky on MetalLB (.205)<br/>Traefik (.202) | Prometheus & Grafana"]
            PI3["External Watchdog — pi-3 (.112)<br/>NixOS ARM64 + Uptime Kuma<br/>Direct 1.1.1.2 DNS -> Discord"]
        end

        IOT["IoT Zone<br/>Droid Depot (10.0.30.0/24)<br/>SSID: LAN Solo (2.4 GHz)<br/>DHCP DNS: .200 / .205 | IPS: On"]
        GST["Guest Zone (L2 + L3 Isolated)<br/>Episode VI - Return of the Guest (10.0.40.0/24)<br/>SSID: Mos Eisley Cantina | DNS: 1.1.1.2 | IPS: On<br/>Work VLAN (10.0.50.0/24) | ISP DNS | IPS: Off"]
    end

    EXT["Internet — Cloudflare Malware-Blocking DoT (1.1.1.2 / 1.0.0.2)"]

    INT -->|"Allowed homelab ports + ICMP"| LAB
    INT -->|"Allow (with return)"| IOT
    LAB -->|"Allow (Home Assistant -> IoT)"| IOT
    IOT -->|"DNS :53 to .200 / .205 only"| LAB
    IOT -.->|"BLOCK"| INT
    LAB -.->|"BLOCK"| INT
    GST -.->|"BLOCK"| INT
    GST -.->|"BLOCK"| LAB
    GST -.->|"BLOCK"| IOT
    PIS -->|"DoT :853"| EXT
    K3S -->|"DoT :853"| EXT
    PI3 -->|"Direct 1.1.1.2 + Discord"| EXT
    INT --> EXT
    IOT --> EXT
    GST --> EXT
```

*(As in my last post, the `10.0.x.0/24` subnets above are sanitized examples.)*

### Rule #1 of a home network: don't break your spouse's workday

If you only take one practical tip away from this post, make it this one: **don't put work
laptops behind your homelab ad-blocking or IPS.**

Corporate machines already run their own EDR, MDM, and VPN stacks. The fastest way to lose
goodwill at home is having a Suricata signature or an overzealous blocklist quietly kill a
corporate SSO login on a Monday morning. At the same time, a work laptop has zero business
talking to Home Assistant, our personal laptops, or the Kubernetes cluster.

Putting the Work VLAN in UniFi's **Guest** firewall zone with L2 client isolation turned on,
explicitly leaving it *out* of IPS, and letting it use standard gateway/ISP DNS solves both
problems at once. Work laptops get clean, untouched internet and VPN access, and they can't see
a single device on the rest of the network.

### A Guest Wi-Fi QR code that doesn't annoy people

I also wanted to put a printed QR code out for friends visiting the house on `Mos Eisley
Cantina`. One small UniFi quirk worth knowing: if you flip `is_guest = true` on a Wi-Fi network,
UniFi turns on its Hotspot captive-portal engine, which makes guests' phones pop up a clunky
blank sign-in screen right after scanning the QR code.

Instead, I left `is_guest = false` on the SSID while keeping `l2_isolation = true` on the Wi-Fi
and `network_isolation = true` in the Guest firewall zone. Guests scan the code, hop straight
onto the internet with Cloudflare's malware-blocking DNS (`1.1.1.2`), and still can't reach
anything inside the house—not even each other.

### Tightening up the homelab firewall and IPS

While I was already touching UniFi, I cleaned up two shortcuts from earlier:

1. **No more `ALLOW ANY` into the cluster:** Replaced it with the actual ports I use (SSH, DNS,
   HTTP/HTTPS, k3s API, Home Assistant, Uptime Kuma, Prometheus node metrics, and Tailscale's
   WireGuard UDP port `41641` so Tailscale traffic stays direct on the LAN instead of bouncing
   through relays).
2. **Targeted IPS suppression instead of a blanket bypass:** Before this, the whole cluster
   subnet was whitelisted out of IPS because `deploy-rs` and `heimdall` SSH bursts tripped
   Suricata's SSH scan alerts. Suppressing just those two noisy SSH scan signatures let me turn
   real IPS back on across every VLAN except the Work lane.

One small OpenTofu detail on `Droid Depot` (IoT): UniFi's Zone-Based Firewall evaluates custom
rules in creation order, and the provider doesn't let you set the rule index directly. Adding an
explicit `depends_on` on `Block IoT to Homelab` guarantees that `Allow IoT to DNS` (port 53 to
`.200` and `.205` only) is always created first. Even better, because that rule only cares about
those two DNS VIPs, moving `.200` off Kubernetes onto Raspberry Pis later didn't require a
single firewall or DHCP change.

## From HA Pi-hole on k3s to Blocky on Raspberry Pis

### Why I started with Pi-hole—and why I walked away from it

My first version of this setup was an HA Pi-hole pair running inside k3s: a primary pod on
MetalLB VIP `10.0.10.200` and a stateless secondary on `10.0.10.205`, both wired with
`externalTrafficPolicy: Local` (so logs showed real client IPs instead of Kubernetes node IPs)
and split-horizon records so `*.cyborgcomputing.net` apps hit Traefik locally while
`blog.cyborgcomputing.net` still resolved to public GitHub Pages.

Out of the box, Pi-hole's default blocklist barely put a dent in ad-heavy sites. Adding
[HaGeZi's DNS Blocklists](https://github.com/hagezi/dns-blocklists) (`Multi PRO` plus `Threat
Intelligence Feed Medium`) fixed the blocking immediately—but keeping Pi-hole declarative in
GitOps turned into a fight. The container image only imports `adlists.list` on a brand-new
database, so I ended up mounting a custom startup hook that ran `sqlite3` commands against
`gravity.db` on every boot and bumping memory limits so gravity rebuilds wouldn't OOMKill pods.

It worked, and it proved out the whole VLAN and split-horizon design. Then I sat back and asked
an honest question: **what happens to the house internet when I break or reboot the Kubernetes
cluster?**

Even with two Pi-hole pods, both lived inside the same k3s cluster. Add in the SQLite GitOps
duct tape, plaintext upstream DNS (unless you bolt on another container like `unbound` or
`cloudflared`), and needing a separate exporter just to get metrics into Grafana, and it was
pretty clear I was fighting the wrong tool.

!!! warning "Don't put `1.1.1.1` as a fallback third DNS server"
    It's tempting to hand out `1.1.1.1` as DNS #3 in DHCP "just in case the lab goes down."
    Don't fall for it—macOS, Linux, Windows, and phones don't treat DNS servers as strict
    failover. They race and load-balance across every resolver in the list. Slip an unfiltered
    resolver into slot #3 and ads leak straight through while internal domains randomly fail to
    resolve. Every DNS server handed out by DHCP needs to run the same blocklists and local
    overrides.

### Keeping DNS boring: Blocky across two failure domains

[**Blocky**](https://0xerr0r.github.io/blocky/) fixed every one of those annoyances in a single
stateless Go binary: pure YAML config (no SQLite, no persistent volume), built-in DNS-over-TLS,
native Prometheus `/metrics` with client labels, and a tiny footprint that happily runs as a
non-root container under Kubernetes's `restricted` Pod Security Standard.

For the hardware side, I already had a stack of Raspberry Pi 4Bs sitting around. For about five
minutes I considered building a mini k3s cluster on them, then talked myself out of it. **DNS is
foundational infrastructure—it should be boring and have zero dependency on Kubernetes.**

So I split the two existing DNS IPs cleanly across two independent physical failure domains:

- **Primary DNS (`10.0.10.200`) — Two PoE Raspberry Pi 4Bs (`pi-1` + `pi-2`):** Running bare
  NixOS ARM64 with Blocky and Keepalived unicast VRRP. If I take down the entire k3s cluster,
  nobody in the house even notices—internet and ad-blocking keep humming along. If I reboot or
  unplug `pi-1`, Keepalived hands `.200` over to `pi-2` in a few seconds and takes it right back
  once `pi-1` is healthy again.
- **Secondary DNS (`10.0.10.205`) — k3s Cluster (MetalLB):** Two stateless Blocky pods running
  the exact same YAML rules and blocklists. If both Pis somehow went dark at the same time, k3s
  still catches every query.

One rule worth etching in stone: **never share a virtual IP between MetalLB and Keepalived.**
Both claim IPs using gratuitous ARP, and letting them fight over the same address on the same
VLAN is a guaranteed way to create miserable, intermittent packet loss. Giving Keepalived `.200`
and MetalLB `.205` keeps them completely out of each other's way.

*(And just like the k3s nodes, the Pis themselves use `1.1.1.2` and `1.0.0.2` for their own host
DNS so everything can boot cleanly from a cold power outage without a chicken-and-egg loop.)*

### Headless NixOS on Raspberry Pis without a 12-hour compile

If you've ever looked at running NixOS on a Raspberry Pi, you've probably seen horror stories
about compiling custom kernels for half a day. Sticking to the stock cached `nixpkgs` ARM64
kernel completely sidesteps that—almost everything downloads straight from `cache.nixos.org`.

I wanted provisioning a Pi to mean zero monitors and zero keyboards: flash an SD card, plug in a
PoE Ethernet cable, and SSH in a couple minutes later. A few small choices in `hosts/pi/` made
that painless:

- Pinning classic interface names (`networking.usePredictableInterfaceNames = false`) so the
  Ethernet port is always `eth0` and Keepalived never trips over `end0` vs `eth0`.
- Keeping `journald` logs in RAM and enabling `zramSwap` so constant writes don't chew through
  microSD cards.
- Letting GitHub Actions build the compressed `.img.zst` SD images with QEMU `arm64` emulation
  and upload them to a rolling release whenever the Pi configs change.

Here is the core Blocky config shared between the Pis (`modules/server/blocky-dns.nix`) and the
k3s secondary:

```nix
services.blocky = {
  enable = true;
  settings = {
    ports = { dns = 53; http = 4000; freeBind = true; };

    upstreams = {
      groups.default = [
        "tcp-tls:1.1.1.2:853#security.cloudflare-dns.com"
        "tcp-tls:1.0.0.2:853#security.cloudflare-dns.com"
      ];
      strategy = "parallel_best";
      timeout = "2s";
    };

    customDNS = {
      customTTL = "1h";
      filterUnmappedTypes = true;
      mapping = {
        "homelab.cyborgcomputing.net" = "10.0.10.202";
        "docs.cyborgcomputing.net"    = "10.0.10.202";
        "argocd.cyborgcomputing.net"  = "10.0.10.202";
        "grafana.cyborgcomputing.net" = "10.0.10.202";
        "home.cyborgcomputing.net"    = "10.0.10.202";
        "unifi.cyborgcomputing.net"   = "10.0.10.202";
        "vault.cyborgcomputing.net"   = "10.0.10.202";
        "delistd.cyborgcomputing.net" = "10.0.10.202";
        # blog.cyborgcomputing.net stays unmapped -> public GitHub Pages
      };
    };

    blocking = {
      denylists.ads = [
        "https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts"
        "https://raw.githubusercontent.com/hagezi/dns-blocklists/main/wildcard/pro.txt"
        "https://raw.githubusercontent.com/hagezi/dns-blocklists/main/wildcard/tif.medium.txt"
        # Official Firefox DoH & Apple iCloud Private Relay network opt-out canaries
        "use-application-dns.net\nmask.icloud.com\nmask-h2.icloud.com\n"
      ];
      clientGroupsBlock.default = [ "ads" ];
      blockType = "nxDomain";
      blockTTL = "1m";
      loading = { refreshPeriod = "12h"; strategy = "fast"; };
    };

    caching = { minTime = "5m"; maxTime = "30m"; prefetching = true; };
    rebindingProtection.enable = true;
    prometheus = { enable = true; path = "/metrics"; enableClientLabel = true; };
  };
};
```

To round out day-to-day operations, I also:

- **Added a third Pi (`pi-3`) running Uptime Kuma** pointed straight at `1.1.1.2` for its own
  DNS. Alertmanager lives inside k3s, which is great until the whole cluster goes dark and
  nothing is left to send the alert. Having a tiny out-of-band box watching k3s, DNS, and the
  router—and able to reach Discord even if internal DNS is dead—closes that blind spot.
- **Extended `heimdall` with `heimdall pi update`**, which always patches and health-checks the
  backup Pi (`pi-2`) first before touching `pi-1`, so rolling OS updates don't knock out DNS.
- **Wired fast CI validation** (`blocky validate` and `keepalived --config-test` running
  natively on `x86_64`) so a typo in a YAML or VRRP block fails a PR immediately instead of
  after flashing a card.
- **Built a Grafana dashboard and Discord alerts** scraping Blocky and `node_exporter` on both
  Pis alongside the k3s pods so I don't lose visibility just because Primary DNS moved off the
  cluster.

## The browser wake-up call: why DNS alone isn't enough

Right after getting the DNS stack online, I opened a gaming site I use all the time (Icy Veins)
and immediately got slapped with a wall of banner ads.

A quick `dig` confirmed our DNS servers were blocking `doubleclick.net` just fine. The problem
was the browser itself:

1. **Modern browsers quietly ignore your local DNS.** Chrome, Firefox, and Safari all try to use
   DNS-over-HTTPS (DoH) or Apple's iCloud Private Relay over port 443, routing right around your
   homelab resolver.
2. **DNS can't clean up the page itself.** Even when an ad domain is blocked, DNS can't collapse
   empty ad boxes or stop first-party scripts served from the site's own domain.

Firefox and Apple actually behave nicely if you ask them the right way: returning `NXDOMAIN` for
`use-application-dns.net`, `mask.icloud.com`, and `mask-h2.icloud.com` tells Firefox and iOS/macOS
devices to respect local DNS on home Wi-Fi while automatically re-enabling DoH and Private Relay
the second you leave the house. With Blocky's `blockType = "nxDomain"`, all three canaries just
sit right inline in the denylist.

Chrome doesn't honor a network canary, so I turned off DoH declaratively in `nix-config`
(leaving my corporate MacBook opted out via `my.chrome.managePolicies = false`). One quick
platform wrinkle: on Linux, `/etc/opt/chrome/policies/managed/` is root-owned so Chrome happily
honors `ExtensionInstallForcelist` for uBlock Origin Lite, whereas on unmanaged macOS Chrome
ignores `ExtensionInstallForcelist` in user `defaults` without an MDM profile—so macOS uses
Chrome's root-owned External Extensions JSON directory instead.

Testing against [adblock.turtlecute.org](https://adblock.turtlecute.org/) also taught me a funny
lesson about ad-blocker benchmarks. Blocky + HaGeZi alone hit the hard DNS ceiling on the test
(every single host check blocked). The moment I added uBlock Origin Lite on top of it, the
displayed score *dropped*—not because blocking got worse, but because uBlock intercepts tracker
scripts like `doubleclick.net` and swaps in local empty no-op stubs (`200 OK`) so real websites
don't break, and the test page mistakes those empty stubs for loaded ads.

Even knowing that, Google's Manifest V3 limits and wrestling with macOS browser policies pushed
me to start migrating my personal machines over to **Brave**—sideloaded right alongside Chrome
in `nix-config` while I move passwords over to Vaultwarden, with native Group Policies (a
`.mobileconfig` profile on macOS and `/etc/brave/policies/managed/` on NixOS) stripping out
Rewards, Wallet, VPN, Leo AI, News, and telemetry so it behaves like a clean, fast browser with
built-in ad-blocking. Pairing that with Blocky finally gave me the wall of green I'd been
chasing all weekend:

![100% (130 of 130) ad and tracker checks blocked on adblock.turtlecute.org](images/declarative-vlans-ha-pihole-adblocking/adblocktest-100-landscape.png){ loading=lazy }

## Things that tripped me up along the way

Almost every layer had at least one gotcha worth saving someone else an hour on:

- **Cloudflare `1.1.1.2:853` won't validate against its own IP.** Pointing Blocky's DoT upstream
  at bare `tcp-tls:1.1.1.2:853` immediately failed TLS verification. Unlike `1.1.1.1`,
  Cloudflare's malware-blocking cert only includes hostnames (`security.cloudflare-dns.com`,
  `*.cloudflare-dns.com`) in its SAN list, not the IP literal. Appending
  `#security.cloudflare-dns.com` to tell Blocky what hostname to verify fixed it in seconds.
- **Prometheus was silently ignoring all my custom `PrometheusRule` alerts.** Argo CD showed
  every alert manifest as green and synced, yet none of them were actually loaded in
  Alertmanager. Turns out `kube-prometheus-stack` defaults `ruleSelectorNilUsesHelmValues: true`,
  which means Prometheus ignores any `PrometheusRule` missing its release label unless you flip
  that setting to `false`. Catching that bug alone was worth the weekend.
- **Local health checks almost paged me every night.** My Keepalived failover alert watches for
  DNS queries hitting the standby Pi (`pi-2`). Right before shipping it, we caught that `pi-2`'s
  own `chk_blocky` health script queries `127.0.0.1` every couple of seconds—which would have
  made the alert fire nonstop while everything was completely healthy. Filtering out loopback
  clients solved it cleanly.
- **Freshly flashed Pi SD cards take a minute to finish expanding.** Running `deploy-rs`
  immediately after first boot hit `No space left on device` because the root filesystem was
  still sitting at its tiny initial image size while the first-boot resize finished. Waiting a
  few seconds (or verifying `df -h /` first) cleared it right up.
- **UniFi Terraform + Digger runner timeouts.** While merging switch port updates, our old CI
  worker (`k8s-agent-2`) kept timing out just pulling the GitHub Actions runner image off its
  aging spinning SATA hard drive. Good reminder that it's time to swap in the spare DDR4 i7 box
  with an SSD as `k8s-agent-3`.

## Where things go from here

A couple hardware projects are next on deck:

- Getting `pi-3` flashed and plugged into PoE port 4 so Uptime Kuma is watching the cluster from
  the outside.
- Swapping out `k8s-agent-2`'s slow spinning disk by bringing up `k8s-agent-3` on port 20.
- Finishing the browser migration to Brave on personal machines and retiring Chrome there.
- Saving up for a proper UniFi UNAS Pro down the road instead of burning a ton of wall power
  keeping old enterprise SAS spinners alive.

All in all, not bad for a weekend kicked off by two robot vacuums. The house network is cleanly
segmented, nobody's workday gets interrupted, I can reboot the entire Kubernetes cluster without
killing the Wi-Fi, and every last switch port, firewall rule, DNS record, and Raspberry Pi image
lives in Git.
