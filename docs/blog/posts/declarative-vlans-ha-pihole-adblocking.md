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

# Star Wars VLANs, Off-Cluster Blocky VRRP on NixOS Pis, and 100% Declarative Ad-Blocking

In [my last post](hardening-my-homelab-defense-in-depth.md), I locked down the cluster from the
Tailscale edge to individual pods. Right after that wrapped up, two new robot vacuums showed
up at the house—and plugging cloud-connected IoT hardware straight onto the same flat LAN as
personal laptops felt like undoing half of what I'd just hardened.

What started as "let's spin up an IoT VLAN" snowballed into a full network, DNS, and
observability overhaul across four repositories (`infrastructure`, `k8s-gitops`, `nix-config`,
and `heimdall`): five segmented UniFi VLANs managed in OpenTofu, an architectural pivot from
HA Pi-hole on k3s to a **full-stack Blocky** topology spanning **two independent failure
domains** (2× headless NixOS ARM64 Raspberry Pi 4Bs running Keepalived unicast VRRP as Primary
DNS + a 2-replica stateless `restricted` PSA Blocky Deployment on k3s as Secondary DNS + a 3rd
Pi out-of-band Uptime Kuma watchdog), encrypted Cloudflare Malware Blocking over DNS-over-TLS,
Nix-enforced browser policies, and a 13-panel Grafana DNS dashboard with Discord failover
alerts.

!!! abstract "TL;DR"
    - **Five-VLAN / four-zone UniFi segmentation in OpenTofu:** Trusted LAN (`Episode IV - A
      New LAN`), Homelab (`Kamino`), IoT (`Droid Depot` / `LAN Solo`), Guest (`Episode VI -
      Return of the Guest` / `Mos Eisley Cantina` with a printable QR code and no captive
      portal), and a Guest-isolated Work VLAN intentionally excluded from IPS and DNS filtering
      so corporate sites never break.
    - **From HA Pi-hole on k3s to two-failure-domain Blocky:** Started with HA Pi-hole on k3s
      (`_postFTL.sh` SQLite hook + HaGeZi), then migrated the entire stack to **Blocky** —
      **Primary DNS (`10.0.10.200`)** on 2× headless NixOS ARM64 Raspberry Pi 4Bs (`pi-1`
      MASTER / `pi-2` BACKUP) with Keepalived unicast VRRP (**4s failover, 2s failback**
      verified live) + **Secondary DNS (`10.0.10.205`)** as a 2-replica stateless `restricted`
      PSA Blocky Deployment on k3s, plus `pi-3` (`10.0.10.112`) as an out-of-band Uptime Kuma
      watchdog.
    - **Encrypted DoT + closing browser DoH bypasses in Git:** DNS-over-TLS to Cloudflare
      Malware Blocking (`1.1.1.2:853#security.cloudflare-dns.com`), HaGeZi `wildcard/` lists,
      `NXDOMAIN` Firefox/iCloud Private Relay canaries, and `nix-darwin`/NixOS Chrome & Firefox
      policies — scoring **97% DNS-only (126/126 DNS checks)** and **100%** with uBlock Origin
      Lite while exempting my corporate MacBook.
    - **Full observability, CI, and fleet ops:** 13-panel Grafana Blocky dashboard, fixing a
      silent `kube-prometheus-stack` `ruleSelectorNilUsesHelmValues` alert blind spot,
      `KeepalivedDnsFailoverActive` Discord alerts, headless GitHub Actions ARM64 SD image
      builds, 16-second `x86_64` NixOS `blocky validate` + `keepalived --config-test` CI checks
      (with 50 Nix invariants), and BACKUP-first VRRP rolling updates in `heimdall pi update`.

<!-- more -->

## The network topology: five VLANs, four zones, two DNS failure domains

Before this pass, IoT devices sat on a 2.4 GHz SSID bridged onto the same default LAN as my
Macs, phones, and Apple TVs. Meanwhile, the firewall policy from the workstation VLAN to the
cluster VLAN was still `ALLOW ANY`, IPS was only inspecting one VLAN while whitelisting the
entire cluster subnet, there was no Guest network, and every DNS query depended on a single
Kubernetes cluster staying up.

Every VLAN, Wi-Fi SSID, Zone-Based Firewall policy, and IPS rule is now declared in
`infrastructure/unifi/` and applied through Digger CI on my self-hosted `arc-infrastructure`
runner—feeding two completely independent DNS failure domains inside `Kamino`:

```mermaid
flowchart TB
    subgraph Zones["UDM Pro SE Zone-Based Firewall (OpenTofu)"]
        INT["Internal Zone<br/>Episode IV - A New LAN (10.0.20.0/24)<br/>SSID: Episode V - The LAN Strikes Back<br/>DHCP DNS: .200 / .205 | IPS: On"]

        subgraph LAB["Homelab Zone — Kamino (10.0.10.0/24) | IPS: On (SSH SIDs suppressed)"]
            PIS["Off-Cluster Primary DNS (Keepalived VRRP VIP .200)<br/>pi-1 (.110, MASTER prio 150) + pi-2 (.111, BACKUP prio 100)<br/>NixOS ARM64 + Blocky (DoT -> 1.1.1.2:853)"]
            K3S["k3s Cluster (.100-.105)<br/>Secondary DNS: 2x Blocky pods (MetalLB VIP .205)<br/>Traefik Ingress (.202) | Prometheus & Grafana"]
            PI3["Out-of-Band Watchdog — pi-3 (.112)<br/>NixOS ARM64 + Uptime Kuma (:3001)<br/>Direct 1.1.1.2 DNS -> Discord alerts"]
        end

        IOT["IoT Zone<br/>Droid Depot (10.0.30.0/24)<br/>SSID: LAN Solo (2.4 GHz, enhanced_iot)<br/>DHCP DNS: .200 / .205 | IPS: On"]
        GST["Guest Zone (L2 + L3 Isolated)<br/>Episode VI - Return of the Guest (10.0.40.0/24)<br/>SSID: Mos Eisley Cantina | DNS: 1.1.1.2 / 1.0.0.2 | IPS: On<br/>Work VLAN (10.0.50.0/24) | ISP DNS | IPS: Off"]
    end

    EXT["External (WAN) — Cloudflare DoT 1.1.1.2:853 / 1.0.0.2:853"]

    INT -->|"TCP/UDP 22,53,80,443,3001,6443,8123,9100,41641 + ICMP"| LAB
    INT -->|"Allow All (Return)"| IOT
    LAB -->|"Allow All (Home Assistant -> IoT)"| IOT
    IOT -->|"TCP/UDP 53 -> .200 / .205 ONLY"| LAB
    IOT -.->|"BLOCK NEW/INVALID"| INT
    LAB -.->|"BLOCK NEW/INVALID"| INT
    GST -.->|"BLOCK ALL"| INT
    GST -.->|"BLOCK ALL"| LAB
    GST -.->|"BLOCK ALL"| IOT
    PIS -->|"DoT :853"| EXT
    K3S -->|"DoT :853"| EXT
    PI3 -->|"Direct 1.1.1.2 + Discord"| EXT
    INT --> EXT
    IOT --> EXT
    GST --> EXT
```

*(Internal subnets above are sanitized RFC1918 examples matching my previous post.)*

### Treating work laptops like guests (without breaking corporate VPNs)

One practical lesson from living with a hardened home network: **never put a spouse's
corporate laptop behind homelab ad-blocking or IPS.** Work laptops already run corporate
MDM/EDR/VPN stacks, and nothing ruins a Monday morning faster than UniFi Suricata signatures or
an aggressive blocklist breaking a corporate SSO portal.

On the flip side, a work laptop has zero reason to scan personal devices, Home Assistant, or
the Kubernetes cluster. Putting the **Work VLAN** into UniFi's `Guest` firewall zone with
`network_isolation = true`, `multicast_dns = false`, and `l2_isolation = true` on Wi-Fi gives
us the exact right posture:

- Full outbound internet and corporate VPN (`Guest -> External`).
- Completely blocked from initiating traffic to Trusted LAN, Homelab, IoT, or even other
  devices on the same VLAN (`l2_isolation = true`).
- **Explicitly excluded from `unifi_setting.ips`** and kept on default gateway/ISP DHCP DNS
  so zero corporate sites ever get false-positive blocked.

### Narrowing `Internal -> Homelab` and fixing IPS

On the Homelab zone (`Kamino`), two things tightened immediately:

1. **Explicit ports on `Internal -> Homelab`:** Replaced `ALLOW ANY` with explicit ports for
   SSH (`22`), DNS (`53`), HTTP/HTTPS (`80`/`443`), Uptime Kuma (`3001`), k3s API (`6443`),
   Home Assistant (`8123`), `node_exporter` (`9100`), and Tailscale WireGuard (`41641` for
   direct `<1 ms` LAN tunnels), plus a separate IPv4 ICMP policy for ping diagnostics.
2. **Targeted IPS suppression instead of a subnet bypass:** Previously, my entire cluster
   subnet was whitelisted out of IPS so `deploy-rs` and `heimdall` SSH bursts wouldn't trigger
   false positives. Replacing `suppression.whitelist` with targeted `suppression.alerts` for
   just the two Suricata SSH scan signatures (`2001219` and `2003068`) restored full IPS
   coverage across four of the five VLANs (all except the Work VLAN):

```hcl
resource "unifi_setting" "ips" {
  site = local.site

  ips = {
    ips_mode                      = "ips"
    advanced_filtering_preference = "manual"
    memory_optimized              = true
    enabled_networks = [
      unifi_network.episode_iv_a_new_lan.id,
      unifi_network.homelab.id,
      unifi_network.iot.id,
      unifi_network.guest.id,
      # Work VLAN intentionally excluded to avoid false positives on corporate sites/VPN
    ]

    suppression = {
      whitelist = []
      alerts = [
        {
          category  = "emerging-scan"
          gid       = 1
          id        = 2001219
          signature = "ET SCAN Potential SSH Scan"
          type      = "track"
          tracking  = [{ direction = "both", mode = "subnet", value = "10.0.10.0/24" }]
        },
        {
          category  = "emerging-scan"
          gid       = 1
          id        = 2003068
          signature = "ET SCAN Potential SSH Scan OUTBOUND"
          type      = "track"
          tracking  = [{ direction = "both", mode = "subnet", value = "10.0.10.0/24" }]
        },
      ]
    }
  }
}
```

### Ordering `IoT -> DNS` ahead of `Block IoT to Homelab`

In UniFi's Zone-Based Firewall, custom policies within a zone pair evaluate top-down by
creation index, and the `ubiquiti-community/unifi` provider treats `index` as read-only. To
guarantee `Allow IoT to DNS` (UDP/TCP `53` to `.200` and `.205` only) always lands at index
`10000` ahead of `Block IoT to Homelab` at `10001`, an explicit `depends_on` did the trick:

```hcl
resource "unifi_firewall_policy" "iot_to_homelab_block" {
  site                  = local.site
  name                  = "Block IoT to Homelab"
  action                = "BLOCK"
  protocol              = "all"
  ip_version            = "BOTH"
  connection_state_type = "CUSTOM"
  connection_states     = ["NEW", "INVALID"]
  logging               = true

  depends_on = [unifi_firewall_policy.iot_to_pihole_dns]
  ...
}
```

Better yet, because the firewall rule pins only the two DNS VIPs (`.200` and `.205`), moving
`.200` off Kubernetes onto Raspberry Pis later required **zero firewall or DHCP changes** for
clients across any VLAN.

### Guest Wi-Fi QR code without captive-portal popups

For `Mos Eisley Cantina` (`Episode VI - Return of the Guest`), I intentionally set
`is_guest = false` on the WLAN while keeping `l2_isolation = true` on the SSID and
`network_isolation = true` on the VLAN. In UniFi, `is_guest = true` turns on the Hotspot
captive-portal engine, which makes phones pop up a blank sign-in sheet when guests scan a
Wi-Fi QR code. Skipping the captive portal while enforcing full L2/L3 zone isolation gives
guests instant QR-code onboarding with zero access to anything inside the house—plus
Cloudflare's free malware-blocking DNS (`1.1.1.2` / `1.0.0.2`) via Guest DHCP.

## Why we pivoted from HA Pi-hole on k3s to Blocky + off-cluster Raspberry Pis

### Chapter 1: HA Pi-hole on k3s worked—until the friction piled up

My first cut at declarative DNS was an HA split-horizon Pi-hole pair on k3s: a primary pod on
MetalLB VIP `10.0.10.200` backed by a 1 GiB `local-path` PVC, plus a stateless
`pihole-secondary` Argo CD app on `10.0.10.205` with mutual `podAntiAffinity`,
`externalTrafficPolicy: Local` (so MetalLB preserved real LAN/IoT client IPs), Cloudflare
`1.1.1.2` / `1.0.0.2` upstreams, and explicit-FQDN split-horizon records so
`*.cyborgcomputing.net` portals hit Traefik (`10.0.10.202`) locally while keeping
`blog.cyborgcomputing.net` on public GitHub Pages.

Out of the box, Pi-hole's default StevenBlack list (~92k domains) let ad-heavy sites like Icy
Veins sail straight through. Adding [HaGeZi's DNS Blocklists](https://github.com/hagezi/dns-blocklists)
(`Multi PRO` + `Threat Intelligence Feed Medium` — `614,165` unique domains) worked, except
`mojo2600/pihole` only imports `/etc/pihole/adlists.list` on a brand-new `gravity.db`. I had to
mount a custom ConfigMap over s6-overlay's `/usr/local/bin/_postFTL.sh` hook to mutate SQLite
on every pod start and bump both deployments to `768 MiB` memory limits just so gravity
rebuilds wouldn't OOMKill.

It worked, and it immediately validated the network design—but four structural flaws stood out
within days:

1. **Single-cluster failure domain:** Both `.200` and `.205` still lived on the same k3s
   cluster. Any full-cluster maintenance or control-plane hiccup still took out DNS for the
   entire house.
2. **Fighting SQLite for GitOps:** Injecting `sqlite3` statements in `_postFTL.sh` to keep a
   stateful `gravity.db` synced with Git felt like duct tape around an imperative app.
3. **Plaintext upstream DNS:** Stock Pi-hole v5 forwards over unencrypted UDP/53 unless you bolt
   on a sidecar like `unbound` or `cloudflared`.
4. **No native Prometheus metrics:** Getting query latency, block ratio, or list-download
   health into Grafana meant running a separate exporter scraping the PHP API.

!!! warning "Never put a plain resolver (`1.1.1.1`) as DNS #3"
    It's tempting to add `1.1.1.1` or your router gateway as a third DHCP DNS server "just in
    case internal DNS goes down." Don't do it: macOS, Linux, Windows, and Android don't treat
    DHCP DNS servers as strict primary/secondary failover—they load-balance and race across
    every configured resolver. Putting an unfiltered resolver in slot #3 leaks 10–30% of
    queries past ad-blocking and causes intermittent split-horizon mismatches. Every resolver
    handed out by DHCP must run matching blocklists and split-horizon overrides.

### Chapter 2: Full-stack Blocky across two failure domains

[**Blocky**](https://0xerr0r.github.io/blocky/) solved every one of those four issues in a
single static Go binary: 100% YAML-configured (zero SQLite, zero PVC), native DNS-over-TLS
(`tcp-tls`), native `/metrics` Prometheus exporter with per-client labels, native `nxDomain`
blocking, ~100–250 MiB RSS with 600k+ domains loaded in memory, and strict non-root container
support.

For the hardware layer, I intentionally resisted the temptation to build a second k3s cluster
on Raspberry Pis. DNS is foundational infrastructure—it should be **boring, minimal, and have
zero dependency on Kubernetes**. Two PoE-powered Raspberry Pi 4Bs running declarative **NixOS
ARM64 + Blocky + Keepalived** give us rock-solid off-cluster HA with a tiny blast radius, while
k3s runs a matching stateless Blocky deployment as our second failure domain.

#### The golden rule: never share a VIP between MetalLB and Keepalived

MetalLB (L2 mode) and Keepalived (VRRP) both claim virtual IPs via gratuitous ARP. Letting
both advertise the same IP on the same VLAN causes constant ARP fights and split-brain packet
loss. Splitting ownership cleanly across our existing two DHCP DNS VIPs avoids any overlap:

- **Primary DNS (`10.0.10.200`) — Off-Cluster Pis (Keepalived unicast VRRP):** Owned
  exclusively by `pi-1` (`10.0.10.110`, `MASTER`, priority `150`) and `pi-2` (`10.0.10.111`,
  `BACKUP`, priority `100`). Unicast VRRP avoids switch multicast/IGMP snooping quirks on UniFi
  switches. During cutover validation, I tested VRRP failover on a dedicated staging VIP
  (`10.0.10.206`) before retiring Pi-hole and swinging `.200` straight onto the Pis.
- **Secondary DNS (`10.0.10.205`) — In-Cluster k3s (MetalLB L2):** A 2-replica stateless
  `blocky` Deployment in a `pod-security.kubernetes.io/enforce: restricted` namespace (non-root
  UID/GID `100`, `readOnlyRootFilesystem: true`, `capabilities.drop: [ALL]`, non-privileged
  port `5353` mapped to service port `53`, `externalTrafficPolicy: Local`, `PodDisruptionBudget`,
  and `reloader.stakater.com/auto: "true"`).

*(And just like before, the k3s nodes and DNS Pis themselves keep static `1.1.1.2` / `1.0.0.2`
host nameservers in `nix-config` so a cold power-on never hits a circular bootstrap loop.)*

### Headless NixOS ARM64 SD images—zero monitor, zero keyboard

Raspberry Pis on NixOS have a reputation for 12-hour kernel compiles if you pull in custom
vendor kernels. By sticking to the stock cached `nixpkgs` ARM64 kernel
(`boot.loader.generic-extlinux-compatible.enable = true`), almost everything pulls straight
from `cache.nixos.org`.

Three small NixOS base choices in `hosts/pi/pi-base.nix` prevent the classic Pi gotchas:

- **`networking.usePredictableInterfaceNames = false`:** Guarantees the onboard Gigabit NIC is
  always `eth0` so `systemd-networkd` and Keepalived never disagree over `eth0` vs `end0`.
- **MicroSD wear protection:** `services.journald.settings.Journal.Storage = "volatile"`
  (`RuntimeMaxUse = "100M"`), `zramSwap.enable = true`, and `services.smartd.enable = false`
  keep constant log writes off the flash card.
- **Pre-baked headless SD images in GitHub Actions:** `.github/workflows/build-pi-images.yaml`
  registers QEMU `arm64` binfmt (`docker/setup-qemu-action@v3`), builds
  `sd-image-pi-1`, `sd-image-pi-2`, and `sd-image-pi-3` directly from the flake, and uploads
  compressed `.img.zst` + `.sha256` files to a rolling `nixos-pi-images` GitHub Release.
  Provisioning a Pi is literally flashing the image, plugging in PoE Ethernet, and SSHing to
  its static IP 90 seconds later.

### Declarative Blocky DoT + HaGeZi `wildcard/` + split-horizon config

In `nix-config/modules/server/blocky-dns.nix`, both Pis render the exact same Blocky YAML
(mirrored in `k8s-gitops/apps/blocky/configmap.yaml` for the k3s secondary):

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
        # blog.cyborgcomputing.net intentionally omitted -> resolves publicly on GitHub Pages
      };
    };

    blocking = {
      denylists.ads = [
        "https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts"
        "https://raw.githubusercontent.com/hagezi/dns-blocklists/main/wildcard/pro.txt"
        "https://raw.githubusercontent.com/hagezi/dns-blocklists/main/wildcard/tif.medium.txt"
        # Official Firefox DoH & Apple iCloud Private Relay opt-out canaries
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

Notice two subtle details that make this sing:

1. **`#security.cloudflare-dns.com`** sets the TLS SNI/CommonName override for Cloudflare's
   `1.1.1.2:853` malware-blocking endpoint (more on why that mattered in the scars section!).
2. **`blockType = "nxDomain"`** lets the three browser DoH/Private Relay canary domains live
   inline right inside `denylists.ads`, automatically returning `NXDOMAIN` without any extra
   dnsmasq plumbing.

### Live-verified 4-second failover and 2-second failback

Keepalived tracks a lightweight local `chk_blocky` script (`interval = 2`, `fall = 2`,
`rise = 2`, `weight = -60`) that runs `dig @127.0.0.1 homelab.cyborgcomputing.net` and checks
for `10.0.10.202`. Stopping `blocky` on `pi-1` drops its effective priority from `150` to `90`
(below `pi-2`'s `100`), handing `10.0.10.200` over automatically; starting `blocky` back
reclaims `MASTER`:

```text
# On pi-1 (10.0.10.110, MASTER prio 150) — systemctl stop blocky
14:22:01 pi-1 Keepalived_vrrp[612]: Script `chk_blocky` now returning 1
14:22:03 pi-1 Keepalived_vrrp[612]: VRRP_Script(chk_blocky) failed (exited with status 1)
14:22:03 pi-1 Keepalived_vrrp[612]: (VI_DNS) Changing effective priority from 150 to 90
14:22:05 pi-1 Keepalived_vrrp[612]: (VI_DNS) Master received advert from 10.0.10.111 with higher priority 100, ours 90
14:22:05 pi-1 Keepalived_vrrp[612]: (VI_DNS) Entering BACKUP STATE
14:22:05 pi-1 Keepalived_vrrp[612]: (VI_DNS) removing VIPs: 10.0.10.200/24

# On pi-2 (10.0.10.111, BACKUP prio 100) — takes over in ~4s
14:22:05 pi-2 Keepalived_vrrp[598]: (VI_DNS) Entering MASTER STATE
14:22:05 pi-2 Keepalived_vrrp[598]: (VI_DNS) setting VIPs: 10.0.10.200/24

# After systemctl start blocky on pi-1 — reclaims MASTER in ~2s
14:22:32 pi-1 Keepalived_vrrp[612]: VRRP_Script(chk_blocky) succeeded
14:22:32 pi-1 Keepalived_vrrp[612]: (VI_DNS) Changing effective priority from 90 to 150
14:22:34 pi-1 Keepalived_vrrp[612]: (VI_DNS) Entering MASTER STATE
14:22:34 pi-1 Keepalived_vrrp[612]: (VI_DNS) setting VIPs: 10.0.10.200/24
```

Four seconds to fail over, two seconds to fail back—and even during that 4-second window,
clients have Secondary DNS (`10.0.10.205`) on k3s ready to answer with identical rules.

### Out-of-band watchdog, `heimdall pi`, 16-second Nix CI, and Grafana

A few supporting pieces turned this from "neat DNS setup" into something I can genuinely forget
about and trust:

- **`pi-3` (`10.0.10.112`) out-of-band Uptime Kuma watchdog:** Alertmanager runs inside k3s,
  which means it can't tell me when k3s itself is dark. A third NixOS Pi runs native
  `services.uptime-kuma` on TCP `3001` (Tailscale client-only, excluded from VRRP peers) with
  its host nameservers pointed directly at `1.1.1.2` / `1.0.0.2`—so it can still resolve
  Discord webhooks and page me even if **both** internal DNS VIPs and the entire Kubernetes
  cluster go offline.
- **BACKUP-first rolling updates (`heimdall pi update`):** Added a full `heimdall pi` subcommand
  (`nodes`, `status`, `ssh`, `exec`, `reboot-needed`, `update`) wrapping `deploy-rs`. Rolling
  updates always patch and verify **`pi-2` (BACKUP) first** (checking `blocky`, `keepalived`,
  split-horizon resolution, and ad-blocking), and only touch **`pi-1` (MASTER) last**—so VRRP
  smoothly shifts traffic during kernel reboots with zero client-visible downtime.
- **16-second native `x86_64` NixOS CI (`hosts/pi/checks.nix`):** Running QEMU on every PR is
  slow, so `hosts/pi/checks.nix` evaluates the real `aarch64-linux` Pi configs, verifies parity
  against an `x86_64-linux` evaluation of `blocky-dns.nix`, runs real `blocky validate` on the
  serialized YAML, runs real `keepalived --config-test` against both MASTER and BACKUP configs,
  and asserts **50 NixOS evaluation invariants** (volatile `journald`, `eth0` naming,
  `ip_nonlocal_bind = 1`, `blog.cyborgcomputing.net` exclusion, `pi-3` excluded from VRRP
  peers, firewall ports, etc.)—all natively on `x86_64` in ~14–16 seconds with zero KVM or
  emulation overhead.
- **13-panel Grafana Blocky dashboard + Discord alerts:** Prometheus scrapes both off-cluster
  Pis (`pi-blocky` on port `4000` + `node_exporter` systemd states on `9100`) alongside the k3s
  Blocky pods via `ServiceMonitor`. A GitOps-provisioned 13-panel Grafana dashboard tracks total
  queries, blocked %, cache hit rate, denylist entries, p50/p95/p99 latency, RSS memory, top 10
  clients, top 10 block reasons, and query types—backed by 8 `PrometheusRule` alerts
  (`BlockyBlockingDisabled`, `BlockyListDownloadFailed`, `BlockyHighErrorRate`,
  `PiNodeUnreachable`, `PiBlockyScrapeDown`, `PiDnsServiceDown`,
  `KeepalivedDnsFailoverActive`, and `DnsVipProbeFailed`) routed straight to Discord.

## Closing the browser DoH bypass in `nix-config`

Even with 600k+ domains blocked at the DNS layer, modern browsers still sneak past local DNS in
two ways:

1. **DNS-over-HTTPS (DoH) and iCloud Private Relay** send DNS queries over port 443 straight
   to Google, Cloudflare, or Apple, bypassing DHCP DNS completely.
2. **Same-origin cosmetic ad slots and inline scripts** can't be blocked by DNS at all.

Returning `NXDOMAIN` for `use-application-dns.net`, `mask.icloud.com`, and `mask-h2.icloud.com`
triggers Mozilla's and Apple's official network-level opt-out canaries—meaning Firefox, Safari,
iPhones, and iPads automatically respect Blocky on home Wi-Fi while keeping DoH and Private
Relay active when I leave the house.

For Chrome (which doesn't honor a network canary) and browser-side cosmetic filtering across
all personal Macs and NixOS desktops, I added declarative policies in `nix-config`:

**macOS (`modules/apps/darwin/chrome.nix`):** Gated behind a boolean option so my corporate
MacBook opts out cleanly via `my.chrome.managePolicies = false`. Chrome on unmanaged macOS
honors `DnsOverHttpsMode = "off"` from user `defaults`, but ignores `ExtensionInstallForcelist`
without an MDM profile—so uBlock Origin Lite is provisioned via Chrome's root-owned External
Extensions JSON directory instead:

```nix
{ config, lib, ... }:
let
  ubolExtId = "ddkjiahejlhfcafbddmgiahcphecmpfh";
  extDir = "/Library/Application Support/Google/Chrome/External Extensions";
in
{
  options.my.chrome.managePolicies = lib.mkOption {
    type = lib.types.bool;
    default = true;
    description = "Disable Chrome DoH and pre-install uBlock Origin Lite (disable on corporate/MDM Macs).";
  };

  config = {
    homebrew.casks = [ "google-chrome" ];

    system.defaults.CustomUserPreferences = lib.mkIf config.my.chrome.managePolicies {
      "com.google.Chrome".DnsOverHttpsMode = "off";
    };

    system.activationScripts.postActivation.text = lib.mkIf config.my.chrome.managePolicies (
      lib.mkAfter ''
        install -d -m 0755 -o root -g admin \
          "/Library/Application Support/Google" \
          "/Library/Application Support/Google/Chrome" \
          "${extDir}"
        printf '{"external_update_url":"https://clients2.google.com/service/update2/crx"}\n' \
          > "${extDir}/${ubolExtId}.json"
        chown root:admin "${extDir}/${ubolExtId}.json" && chmod 0644 "${extDir}/${ubolExtId}.json"
      ''
    );
  };
}
```

**NixOS (`modules/apps/nixos/chrome.nix` and `modules/apps/nixos/firefox.nix`):** Because
`/etc/opt/chrome/policies/managed/` is root-owned on Linux, Chrome honors both
`DnsOverHttpsMode = "off"` and `ExtensionInstallForcelist` natively, while NixOS Firefox
force-installs full **uBlock Origin** (`uBlock0@raymondhill.net`) pinned to the toolbar via
`programs.firefox.policies.ExtensionSettings`.

## Scars and debugging notes

Almost every layer turned up at least one real-world edge case worth saving someone else an
hour on:

### 1. Cloudflare `1.1.1.2:853` X.509 cert SAN doesn't include `1.1.1.2`

Enabling Blocky DNS-over-TLS with bare `tcp-tls:1.1.1.2:853` immediately failed upstream TLS
handshakes with an `x509: cannot validate certificate for 1.1.1.2` error. Unlike `1.1.1.1`,
Cloudflare's malware-blocking cert only lists hostnames (`security.cloudflare-dns.com`,
`*.cloudflare-dns.com`) in its Subject Alternative Names—not the `1.1.1.2` IP literal. Running
`openssl s_client -connect 1.1.1.2:853 -servername security.cloudflare-dns.com` confirmed it in
ten seconds, and appending Blocky's `#security.cloudflare-dns.com` CommonName override fixed
both `1.1.1.2:853` and `1.0.0.2:853` cleanly.

### 2. Silent `kube-prometheus-stack` `ruleSelectorNilUsesHelmValues` blind spot + loopback failover noise

Writing `PrometheusRule` manifests and watching Argo CD mark them `Synced` doesn't guarantee
Prometheus actually loads them. By default, `kube-prometheus-stack` sets
`ruleSelectorNilUsesHelmValues: true`, which silently ignores every `PrometheusRule` that
doesn't carry the Helm release's own label. All of our custom DNS and hardware alert rules were
sitting cleanly in etcd—and completely invisible to Prometheus!

Setting `ruleSelectorNilUsesHelmValues: false` loaded every rule immediately—and promptly
surfaced a second fun bug: `KeepalivedDnsFailoverActive` fired falsely on healthy `pi-2`
because Keepalived's own 2-second `chk_blocky` health check queries `127.0.0.1` (`0.5 qps`),
tripping the `> 0.05 qps` backup-traffic threshold. Excluding loopback clients
(`client!~"127\\.0\\.0\\.1|localhost|::1|pi-2"`) fixed the false positive while keeping real
VRRP failovers loud in Discord.

### 3. First-boot `expand-root-partition.service` race on 16 GB microSD

Right after flashing `pi-1`'s pre-baked NixOS SD image and verifying SSH came up, firing
`deploy-rs` immediately threw `No space left on device` halfway through copying closures. The
official `sd-image-aarch64.nix` root filesystem starts tightly sized (~2–3 GB) and expands
asynchronously on first boot via `expand-root-partition.service`; deploying before `resize2fs`
finished filled the unexpanded partition. Waiting 30 seconds for `df -h /` to show the full
16 GB before the first deploy completely avoids the race.

### 4. UniFi `enhanced_iot = true` silently overrides three WLAN fields

The first post-merge Digger apply created all 16 new UniFi resources cleanly—then threw three
`Provider produced inconsistent result after apply` errors on `unifi_wlan.lan_solo`:

```text
unexpected new value: .group_rekey: was cty.NumberIntVal(3600), but now cty.NumberIntVal(0).
unexpected new value: .no2ghz_oui: was cty.True, but now cty.False.
unexpected new value: .bss_transition: was cty.True, but now cty.False.
```

Enabling `enhanced_iot = true` ("Enhanced IoT Connectivity" in the UniFi UI) makes the
controller force `bss_transition = false`, `group_rekey = 0`, and `no2ghz_oui = false`
server-side for flaky 2.4 GHz IoT radios. Matching those three values in `unifi/wlans.tf`
brought `tofu plan` straight back to `No changes`.

### 5. Personal devices roaming onto `LAN Solo` during AP reprovision

Ten minutes after migrating `LAN Solo` onto `Droid Depot`, UniFi Flows lit up with 14
`Block IoT to Internal` and `Block IoT to Homelab` alerts—from my own Pixel and MacBook trying
to reach Google Nest speakers and an Apple TV. Because `LAN Solo` used to live on the default
LAN, both devices still had its Wi-Fi profile saved from old smart-home setups. When the 5 GHz
SSID briefly reprovisioned for WPA3-Transition, they roamed onto `LAN Solo` and landed inside
the isolated IoT jail. Forgetting `LAN Solo` on personal devices fixed it in ten seconds—and
proved the IoT firewall rules were doing their job.

### 6. 152-byte Tailscale DISCO probes after narrowing `Internal -> Homelab`

Right after narrowing `Internal -> Homelab` from `ANY` to explicit ports, `Block Homelab to
Internal` started logging periodic single-packet 152-byte UDP drops from a k3s node to my Mac
mini's ephemeral WireGuard port. That wasn't an intrusion—it was Tailscale's DISCO NAT
traversal probing for a direct LAN WireGuard upgrade while Prometheus scraped `node_exporter`
over Tailscale. Adding UDP `41641` to `Internal -> Homelab` restored direct LAN WireGuard
sessions without reopening any other ports.

### 7. Spinning-HDD `k8s-agent-2` image pulls and ARC DinD cold-start races

Two k3s scheduling/CI timing traps showed up during all these rollouts:

- **`k8s-agent-2` still boots off an older spinning HDD:** Whenever a large image pull or
  ephemeral runner pod landed on `k8s-agent-2`, slow disk unpack I/O stretched container cold
  starts well past the other SSD-backed nodes.
- **Ephemeral ARC DinD cold-starts racing post-merge Digger applies:** Merging a UniFi PR right
  after its PR plan finished repeatedly tripped `pick-runner` with
  `No online arc-infrastructure runner found`. Because ARC runners are ephemeral, the pod that
  ran `tofu plan` terminates on completion, and the replacement DinD pod takes ~55–60 seconds
  to boot and register online. Adding a 95-second online-wait loop in `digger.yml` whenever
  `unifi/` changes eliminated the race.

### 8. HaGeZi's retired `domains/` path, list formats, and DNS caching (80% → 97% / 126/126)

A few quick traps when wiring up HaGeZi:

- HaGeZi retired the older `domains/` directory (returning HTTP 404). Pi-hole `>= 5.16`
  consumed `adblock/` ABP-style lists (`||domain^`)—where Pi-hole v5's `adlist.number` column
  misleadingly prints `0` even with 557k+ ABP rules loaded—whereas **Blocky** consumes HaGeZi's
  `wildcard/` format cleanly out of the box.
- Right after swapping blocklists, `adblock.turtlecute.org` initially scored **80% (104/130)**
  because macOS (`mDNSResponder`) and Chrome had cached pre-update answers for Sentry,
  LuckyOrange, and Huawei telemetry domains. Direct `dig` checks against both `.200` and `.205`
  returned blocked responses on every single one. Flushing macOS and Chrome DNS caches
  immediately jumped the score from **80% to 97% (126/130)**—**126 out of 126 (100%) of every
  DNS check on the entire test**, leaving only the four same-origin cosmetic and script checks
  for browser-side filtering (note: uBlock's anti-breakage `noopjs` stubs can actually make
  synthetic test harnesses underreport even while blocking zero-byte locally).

## What's next

A few clean hardware follow-ups remain on the list:

- **Retiring `k8s-agent-2`'s spinning HDD:** Swapping in a DDR4 i7 box with an SSD as
  `k8s-agent-3` to put slow container image pulls and disk I/O stalls behind us for good.
- **Flashing `pi-3` (`10.0.10.112`):** Dropping the pre-built NixOS Uptime Kuma SD image onto
  our third Pi and wiring out-of-band external probes straight to Discord.
- **Proper homelab NAS storage:** Saving up for a future **UniFi UNAS Pro** with fresh SATA
  drives instead of burning 100W+ of wall power keeping old Dell PowerEdge R710 SAS spinners
  alive.

For a project kicked off by a couple of robot vacuums, ending up with five segmented UniFi
VLANs, two-failure-domain Blocky DoT DNS with 4-second VRRP failover on headless NixOS Pis,
16-second `x86_64` config-validation CI, a 13-panel Grafana dashboard with Discord alerts, and
100% DNS ad/tracker blocking across every personal device—all declared in Git—felt like a
pretty great trade.
