---
date: 2026-12-20
slug: declarative-vlans-ha-pihole-adblocking
authors: [austin]
categories:
  - Infrastructure
  - Kubernetes
  - Nix
  - Networking
tags:
  - homelab
  - unifi
  - vlans
  - opentofu
  - pihole
  - dns
  - k3s
  - argocd
  - nixos
  - nix-darwin
  - adblocking
  - security
---

# Star Wars VLANs, HA Pi-hole on k3s, and 100% Declarative Ad-Blocking

In [my last post](hardening-my-homelab-defense-in-depth.md), I locked down the cluster from the
Tailscale edge to individual pods. Right after that wrapped up, two new robot vacuums showed
up at the house—and plugging cloud-connected IoT hardware straight onto the same flat LAN as
personal laptops felt like undoing half of what I'd just hardened.

What started as "let's spin up an IoT VLAN" snowballed into a full network and DNS overhaul
across three repositories (`infrastructure`, `k8s-gitops`, and `nix-config`): five segmented
UniFi VLANs managed in OpenTofu, a high-availability split-horizon Pi-hole pair on k3s with
614,000+ GitOps-reconciled blocklist entries, Cloudflare `1.1.1.2` malware-blocking upstreams,
and Nix-enforced browser policies so Chrome, Firefox, and Safari actually use Pi-hole instead
of sneaking around it over DNS-over-HTTPS.

!!! abstract "TL;DR"
    - **Five-VLAN UniFi segmentation in OpenTofu:** Trusted LAN (`Episode IV - A New LAN`),
      Homelab (`Kamino`), IoT (`Droid Depot` / `LAN Solo`), Guest (`Episode VI - Return of the
      Guest` / `Mos Eisley Cantina` with a printable QR code), and a Guest-isolated Work VLAN
      intentionally excluded from IPS and Pi-hole so corporate sites never break.
    - **HA split-horizon Pi-hole on k3s:** Primary + stateless secondary on separate MetalLB
      VIPs with `externalTrafficPolicy: Local` (real client IPs in logs), explicit-FQDN
      split-horizon DNS (keeping public GitHub Pages untouched), and a declarative `_postFTL.sh`
      hook that reconciles HaGeZi Multi PRO + TIF Medium (`614,165` unique domains) into
      `gravity.db` on every pod boot.
    - **Closing browser DoH bypasses in Git:** `NXDOMAIN` canary domains for Firefox and Apple
      iCloud Private Relay, plus `nix-darwin` and NixOS policies setting Chrome
      `DnsOverHttpsMode = "off"` and pre-installing **uBlock Origin Lite** (`complete` mode)
      while exempting my corporate MacBook—taking `adblock.turtlecute.org` from **80% to 97%
      DNS-only (126/126 DNS checks)** and **100%** with uBO Lite.

<!-- more -->

## The network topology: five VLANs, four zones, zero flat trust

Before this pass, IoT devices sat on a 2.4 GHz SSID bridged onto the same default LAN as my
Macs, phones, and Apple TVs. Meanwhile, the firewall policy from the workstation VLAN to the
cluster VLAN was still `ALLOW ANY`, IPS was only inspecting one VLAN while whitelisting the
entire cluster subnet, and there was no Guest network at all.

I wanted every VLAN, Wi-Fi SSID, Zone-Based Firewall policy, and IPS rule declared in
`infrastructure/unifi/` and applied through Digger CI on my self-hosted `arc-infrastructure`
runner:

```mermaid
flowchart TB
    subgraph Zones["UDM Pro SE Zone-Based Firewall (OpenTofu)"]
        INT["Internal Zone<br/>Episode IV - A New LAN (10.0.20.0/24)<br/>SSID: Episode V - The LAN Strikes Back<br/>DHCP DNS: Pi-hole .200 / .205 | IPS: On"]
        LAB["Homelab Zone<br/>Kamino (10.0.10.0/24)<br/>k3s nodes .100-.104 | VIPs .200-.250<br/>Static upstream DNS | IPS: On (SSH SIDs suppressed)"]
        IOT["IoT Zone<br/>Droid Depot (10.0.30.0/24)<br/>SSID: LAN Solo (2.4 GHz, enhanced_iot)<br/>DHCP DNS: Pi-hole .200 / .205 | IPS: On"]
        GST["Guest Zone (L2 + L3 Isolated)<br/>Episode VI - Return of the Guest (10.0.40.0/24)<br/>SSID: Mos Eisley Cantina | DNS: 1.1.1.2 / 1.0.0.2 | IPS: On<br/>Work VLAN (10.0.50.0/24) | ISP DNS | IPS: Off"]
    end

    EXT["External (WAN)"]

    INT -->|"TCP/UDP 22,53,80,443,6443,8123,9100,41641 + ICMP"| LAB
    INT -->|"Allow All (Return)"| IOT
    LAB -->|"Allow All (Home Assistant -> IoT)"| IOT
    IOT -->|"TCP/UDP 53 -> .200 / .205 ONLY"| LAB
    IOT -.->|"BLOCK NEW/INVALID"| INT
    LAB -.->|"BLOCK NEW/INVALID"| INT
    GST -.->|"BLOCK ALL"| INT
    GST -.->|"BLOCK ALL"| LAB
    GST -.->|"BLOCK ALL"| IOT
    INT --> EXT
    LAB --> EXT
    IOT --> EXT
    GST --> EXT
```

*(Internal subnets above are sanitized RFC1918 examples matching my previous post.)*

### Treating work laptops like guests (without breaking corporate VPNs)

One practical lesson from living with a hardened home network: **never put a spouse's
corporate laptop behind Pi-hole or IPS.** Work laptops already run corporate MDM/EDR/VPN
stacks, and nothing ruins a Monday morning faster than UniFi Suricata signatures or an adlist
blocking a corporate SSO portal.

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

1. **Explicit ports on `Internal -> Homelab`:** Replaced `ALLOW ANY` with TCP/UDP
   `22,53,80,443,6443,8123,9100,41641` (SSH, Pi-hole DNS, HTTP/HTTPS, k3s API, Home Assistant,
   `node_exporter`, and Tailscale WireGuard for direct `<1 ms` LAN tunnels) plus a separate
   IPv4 ICMP policy for ping diagnostics.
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

### Ordering `IoT -> Pi-hole DNS` ahead of `Block IoT to Homelab`

In UniFi's Zone-Based Firewall, custom policies within a zone pair evaluate top-down by
creation index, and the `ubiquiti-community/unifi` provider treats `index` as read-only. To
guarantee `Allow IoT to Pi-hole DNS` (UDP/TCP `53` to `.200` and `.205` only) always lands at
index `10000` ahead of `Block IoT to Homelab` at `10001`, an explicit `depends_on` did the
trick:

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

### Guest Wi-Fi QR code without captive-portal popups

For `Mos Eisley Cantina` (`Episode VI - Return of the Guest`), I intentionally set
`is_guest = false` on the WLAN while keeping `l2_isolation = true` on the SSID and
`network_isolation = true` on the VLAN. In UniFi, `is_guest = true` turns on the Hotspot
captive-portal engine, which makes phones pop up a blank sign-in sheet when guests scan a
Wi-Fi QR code. Skipping the captive portal while enforcing full L2/L3 zone isolation gives
guests instant QR-code onboarding with zero access to anything inside the house—plus
Cloudflare's free malware-blocking DNS (`1.1.1.2` / `1.0.0.2`) via Guest DHCP.

## High-availability split-horizon Pi-hole on k3s

Before pointing UniFi DHCP at Pi-hole for the whole house, I had to solve two problems:

1. **Single point of failure:** A single Pi-hole pod pinned to a `local-path` PVC goes down
   every time its node drains during weekly NixOS updates.
2. **Real client IPs and split-horizon DNS:** Default `externalTrafficPolicy: Cluster` SNATs
   all LAN queries through `kube-proxy`, hiding which device queried what—and on-LAN browsers
   still bounced through Tailscale to reach `*.cyborgcomputing.net` portals.

### Primary + stateless secondary on separate MetalLB VIPs

In `k8s-gitops`, I kept primary `pihole` (`10.0.10.200`) with its 1 GiB PVC for query history
and added a second Argo CD `Application`, `pihole-secondary`, on a dedicated MetalLB VIP
(`10.0.10.205`) with `persistentVolumeClaim.enabled: false` and mutual `podAntiAffinity` across
`kubernetes.io/hostname`:

- Primary stays on `k8s-server-1` (`10.0.10.200`); stateless secondary floats freely onto
  another node (`k8s-agent-1`, `10.0.10.205`) during drains or reboots.
- Both set `externalTrafficPolicy: Local` so MetalLB announces each VIP only from the node
  actually running that pod, preserving real LAN (`10.0.20.x`) and IoT (`10.0.30.x`) client
  IPs in Pi-hole's Query Log.
- Both forward unblocked queries to **Cloudflare Malware Blocking** (`1.1.1.2` / `1.0.0.2`),
  layering real-time threat-intel filtering underneath our blocklists.

!!! warning "Never put a plain resolver (`1.1.1.1`) as DNS #3"
    It's tempting to add `1.1.1.1` or your router gateway as a third DHCP DNS server "just in
    case both Pi-holes go down." Don't do it: macOS, Linux, Windows, and Android don't treat
    DHCP DNS servers as strict primary/secondary failover—they load-balance and race across
    every configured resolver. Putting an unfiltered resolver in slot #3 leaks 10–30% of
    queries past ad-blocking and causes intermittent split-horizon mismatches. Any fallback
    DNS server handed out by DHCP must run matching blocklists and split-horizon overrides.

*(Note: the k3s NixOS nodes themselves keep static upstream DNS in `nix-config` rather than
pointing at Pi-hole, avoiding a circular bootstrap dependency if the whole cluster cold-boots.)*

### Scoped split-horizon DNS (without breaking GitHub Pages)

Instead of a blanket wildcard `address=/cyborgcomputing.net/10.0.10.202`—which would hijack
`blog.cyborgcomputing.net` (hosted on GitHub Pages) and public MX/TXT email records—both
Pi-hole instances declare explicit `dnsmasq` entries only for the nine private cluster portals:

```yaml
dnsmasq:
  customDnsEntries:
    - address=/homelab.cyborgcomputing.net/10.0.10.202
    - address=/docs.cyborgcomputing.net/10.0.10.202
    - address=/argocd.cyborgcomputing.net/10.0.10.202
    - address=/grafana.cyborgcomputing.net/10.0.10.202
    - address=/pihole.cyborgcomputing.net/10.0.10.202
    - address=/home.cyborgcomputing.net/10.0.10.202
    - address=/unifi.cyborgcomputing.net/10.0.10.202
    - address=/vault.cyborgcomputing.net/10.0.10.202
    - address=/delistd.cyborgcomputing.net/10.0.10.202
    # Official DoH / Private Relay network opt-out canaries (returns NXDOMAIN)
    - server=/use-application-dns.net/
    - server=/mask.icloud.com/
    - server=/mask-h2.icloud.com/
```

On home Wi-Fi, `homelab.cyborgcomputing.net` now hits Traefik's LAN MetalLB VIP directly over
HTTPS with the same Let's Encrypt wildcard cert—even when Tailscale is turned off—while
`blog.cyborgcomputing.net` still resolves publicly to GitHub Pages.

## Making Pi-hole blocklists truly declarative in GitOps

Out of the box, Pi-hole ships with only the default StevenBlack hosts list (~92,000 domains).
Ad-heavy gaming sites like Icy Veins sailed straight past it.

Adding [HaGeZi's DNS Blocklists](https://github.com/hagezi/dns-blocklists) (`Multi PRO` +
`Threat Intelligence Feed Medium`) was the obvious upgrade, except the `mojo2600/pihole` Helm
chart has a well-known GitOps snag: mounting `/etc/pihole/adlists.list` from a ConfigMap only
gets imported on a brand-new database. Once `gravity.db` exists on primary's PVC, editing
`adlists:` in Git does nothing—and stateless `pihole-secondary` needed a guaranteed way to
reconcile the exact same lists on every reschedule without manual `kubectl exec` commands.

Inspecting `pi-hole/docker-pi-hole`'s s6-overlay startup chain turned up a super clean hook:
`/etc/s6-overlay/s6-rc.d/_postFTL/up` executes `/usr/local/bin/_postFTL.sh` in the background
right after `pihole-FTL` and `lighttpd` start serving traffic. By mounting a tiny ConfigMap
over `/usr/local/bin/_postFTL.sh` on both `pihole` and `pihole-secondary`, every pod start
reconciles `/etc/pihole/adlists.list` directly into `gravity.db`:

```yaml
adlists:
  - https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts
  - https://raw.githubusercontent.com/hagezi/dns-blocklists/main/adblock/pro.txt
  - https://raw.githubusercontent.com/hagezi/dns-blocklists/main/adblock/tif.medium.txt

extraObjects:
  - apiVersion: v1
    kind: ConfigMap
    metadata:
      name: pihole-postftl
      namespace: pihole
    data:
      _postFTL.sh: |
        #!/bin/bash
        set -euo pipefail
        gravityDBfile="/etc/pihole/gravity.db"
        if [ ! -f "${gravityDBfile}" ]; then
          pihole -g
        fi
        if [ -f /etc/pihole/adlists.list ] && [ -f "${gravityDBfile}" ]; then
          sqlite3 "${gravityDBfile}" "DELETE FROM adlist WHERE comment = 'managed-by-gitops';"
          while IFS= read -r url; do
            url="${url#"${url%%[![:space:]]*}"}"
            url="${url%"${url##*[![:space:]]}"}"
            [ -z "$url" ] && continue
            case "$url" in \#*) continue ;; esac
            sqlite3 "${gravityDBfile}" "INSERT INTO adlist (address, enabled, comment) VALUES ('${url}', 1, 'managed-by-gitops') ON CONFLICT(address) DO UPDATE SET enabled = 1, comment = 'managed-by-gitops';"
          done < /etc/pihole/adlists.list
        fi
        pihole -g
        pihole updatechecker || true
        pihole -v || true
```

Because the Helm chart already hashes `configmap-adlists.yaml` into a pod template annotation
(`checksum.config.adlists`), adding or removing a blocklist URL in Git automatically rolls
both pods, purges removed `managed-by-gitops` rows (leaving any manually added UI lists
untouched), upserts the current list, and rebuilds gravity in the background while FTL keeps
answering DNS:

```text
[i] Target: https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts
[✓] Parsed 91975 exact domains and 0 ABP-style domains

[i] Target: https://raw.githubusercontent.com/hagezi/dns-blocklists/main/adblock/pro.txt
[✓] Parsed 0 exact domains and 236985 ABP-style domains

[i] Target: https://raw.githubusercontent.com/hagezi/dns-blocklists/main/adblock/tif.medium.txt
[✓] Parsed 0 exact domains and 320271 ABP-style domains

[i] Number of gravity domains: 649231 (614165 unique domains)
```

I also bumped `limits.memory` from `512Mi` to `768Mi` on both Pi-hole deployments for safe
headroom during SQLite gravity rebuilds.

## Closing the browser DoH bypass in `nix-config`

Even with `614,165` domains blocked at the DNS layer, modern browsers still sneak past Pi-hole
in two ways:

1. **DNS-over-HTTPS (DoH) and iCloud Private Relay** send DNS queries over port 443 straight
   to Google, Cloudflare, or Apple, bypassing DHCP DNS completely.
2. **Same-origin cosmetic ad slots and inline scripts** can't be blocked by DNS at all.

The `dnsmasq` `server=/use-application-dns.net/`, `server=/mask.icloud.com/`, and
`server=/mask-h2.icloud.com/` rules return `NXDOMAIN` to Mozilla's and Apple's official
network-level opt-out canaries—meaning Firefox, Safari, iPhones, and iPads automatically
respect Pi-hole on home Wi-Fi while keeping DoH and Private Relay active when I leave the
house.

For Chrome (which doesn't honor a network canary) and browser-side cosmetic filtering across
all personal Macs and NixOS desktops, I added declarative policies in `nix-config`:

**macOS (`modules/apps/darwin/chrome.nix`):** Gated behind a boolean option so my work MacBook
opts out cleanly via `my.chrome.managePolicies = false`:

```nix
{ config, lib, ... }:
{
  options.my.chrome.managePolicies = lib.mkOption {
    type = lib.types.bool;
    default = true;
    description = "Disable Chrome DoH and force-install uBlock Origin Lite (disable on corporate/MDM Macs).";
  };

  config = {
    homebrew.casks = [ "google-chrome" ];

    system.defaults.CustomUserPreferences = lib.mkIf config.my.chrome.managePolicies {
      "com.google.Chrome" = {
        DnsOverHttpsMode = "off";
        ExtensionInstallForcelist = [
          "ddkjiahejlhfcafbddmgiahcphecmpfh;https://clients2.google.com/service/update2/crx"
        ];
      };
      "com.google.Chrome.extensions.ddkjiahejlhfcafbddmgiahcphecmpfh" = {
        defaultFiltering = "complete";
        disableFirstRunPage = true;
      };
    };
  };
}
```

**NixOS (`modules/profiles/nixos-gaming.nix` and `modules/desktops/plasma.nix`):** Drops the
identical Chrome policy at `/etc/opt/chrome/policies/managed/homelab.json` on `gaming-pc` and
`razer-blade`, and force-installs full **uBlock Origin** (`uBlock0@raymondhill.net`) pinned to
the toolbar in NixOS Firefox via `programs.firefox.policies.ExtensionSettings`.

## Scars and debugging notes

Just like last time, almost every layer turned up at least one subtle edge case in real life:

### 1. UniFi `enhanced_iot = true` silently overrides three WLAN fields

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

### 2. Personal devices roaming onto the IoT SSID during AP reprovision

Ten minutes after migrating `LAN Solo` onto `Droid Depot`, UniFi Flows lit up with
14 `Block IoT to Internal` and `Block IoT to Homelab` alerts—from my own Pixel and MacBook
trying to reach Google Nest speakers and an Apple TV.

Because `LAN Solo` used to live on the default LAN, both devices still had its Wi-Fi profile saved from
old smart-home setups. When the 5 GHz SSID briefly reprovisioned for WPA3-Transition, they
automatically roamed onto `LAN Solo` and landed inside the isolated IoT jail. Forgetting
`LAN Solo` (or disabling Auto-Join) on personal devices fixed it in ten seconds—and proved the
IoT firewall rules were doing their job.

### 3. 152-byte Tailscale DISCO probes after narrowing `Internal -> Homelab`

Right after narrowing `Internal -> Homelab` from `ANY` to explicit ports, `Block Homelab to
Internal` started logging periodic single-packet 152-byte UDP drops from a k3s node to my Mac
mini's ephemeral WireGuard port. That wasn't an intrusion—it was Tailscale's DISCO NAT
traversal probing for a direct LAN WireGuard upgrade while Prometheus scraped `node_exporter`
over Tailscale. Adding UDP `41641` to `Internal -> Homelab` restored direct LAN WireGuard
sessions without reopening any other ports.

### 4. Ephemeral ARC DinD cold-starts racing post-merge Digger applies

Merging a UniFi PR right after its PR plan finished repeatedly tripped `pick-runner` with
`No online arc-infrastructure runner found`. Because ARC runners are ephemeral, the pod that
ran `tofu plan` terminates on completion, and the replacement DinD pod takes ~55–60 seconds to
boot and register online. Adding a 95-second online-wait loop in `digger.yml` whenever
`unifi/` changes eliminated the race.

### 5. HaGeZi's retired `domains/` path, Pi-hole v5's `adlist.number = 0` quirk, and DNS caching

Two quick traps when setting up HaGeZi on Pi-hole v5:

- HaGeZi retired the older `domains/` directory (returning HTTP 404) in favor of `adblock/`
  ABP-style lists (`||domain^`), which Pi-hole `>= 5.16` supports natively with full subdomain
  wildcarding.
- In Pi-hole v5's SQLite schema, `SELECT address, number FROM adlist` only counts exact-host
  entries—so ABP lists display `0` in `adlist.number` even while `gravity` holds all 557,000+
  ABP rules!
- Right after `pihole -g` finished swapping `gravity.db`, `adblock.turtlecute.org` initially
  scored **80% (104/130)** because macOS (`mDNSResponder`) and Chrome had cached pre-update
  answers for Sentry, LuckyOrange, and Huawei telemetry domains. Direct `dig` checks against
  both `.200` and `.205` returned `0.0.0.0` on every single one. Flushing macOS and Chrome DNS
  caches immediately jumped the score from **80% to 97% (126/130)**—**126 out of 126 (100%)
  of every DNS check on the entire test**, leaving only the four same-origin browser cosmetic
  and script checks for **uBlock Origin Lite**.

## What's next

A few clean follow-ups remain on the list:

- **Off-cluster tertiary DNS:** Primary and secondary Pi-hole already survive single-node
  reboots and rolling NixOS drains, but both still live on the same k3s cluster. Adding a
  cheap PoE Raspberry Pi on the `Kamino` VLAN running declarative NixOS + `blocky` (or Pi-hole)
  would give the house zero-outage DNS even during a full cluster power-off—without needing to
  build a full NAS just for storage or DNS.
- **Graduating `disallow-latest-tag` and cleaning up legacy Pi-hole v5:** Upgrading the
  Pi-hole chart to v6 once `mojo2600/pihole` v3 stabilizes will drop the v5 `lighttpd`/PHP
  stack completely.

For a weekend project kicked off by a couple of robot vacuums, getting five segmented VLANs,
HA split-horizon DNS, 614k GitOps-managed blocklist rules, and 100% DNS ad/tracker blocking
across every personal device—all committed to Git—felt like a pretty good trade.
