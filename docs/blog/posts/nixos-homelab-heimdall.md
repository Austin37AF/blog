---
date: 2026-12-09
slug: nixos-homelab-heimdall
authors: [austin]
categories:
  - Nix
  - Kubernetes
  - Infrastructure
tags:
  - nixos
  - homelab
  - heimdall
  - k3s
  - gitops
  - deploy-rs
  - sops
  - opentofu
---

# Running NixOS in My Homelab: Building a Personal Cloud with Heimdall

Over the past few months, I moved my homelab Kubernetes cluster and most of my machines over
to [NixOS](https://nixos.org/), wrapped them in GitOps and OpenTofu, and built a custom Go
CLI called `heimdall` to handle ongoing cluster operations. Getting here meant plenty of
trials and tribulations, from locking myself out with my own firewall to chasing race
conditions during rolling reboots, and there's still plenty of work left to do. Even with
the rough edges, I genuinely love running my lab this way. Pairing declarative NixOS, rolling
`deploy-rs` updates, Argo CD, SOPS secrets, and `heimdall` on old Mac minis feels as close as
you can get to running a cluster in a cloud provider.

!!! abstract "TL;DR"
    - **The stack:** a bare-metal NixOS k3s cluster, NixOS workstations, and Apple Silicon
      Macs managed across a handful of Git repos using per-host Nix flakes, Argo CD,
      OpenTofu, and SOPS.
    - **Why it feels like a cloud provider:** repeatable USB provisioning (`disko` +
      `sops-nix`), managed-node-pool-style rolling updates (`heimdall cluster update` +
      `deploy-rs`), private `*.cyborgcomputing.net` HTTPS without opening router ports, and
      self-hosted CI with automatic `ubuntu-latest` fallback.
    - **The reality check:** PCI NIC names, stateful `iptables-nft` reloads, overlay infinite
      recursion, stale Kubernetes `Ready` states, and Helm quirks all bit me along the way.
      Every fix now lives in Git, and plenty of roadmap work remains.

<!-- more -->

## The fleet and the repo layout

The lab spans three platforms:

- **Bare-metal NixOS k3s cluster:** four Late 2014 Mac minis (`k8s-server-1` through
  `k8s-server-3` running embedded etcd HA, plus `k8s-agent-1` as a general worker; 16 GB RAM
  each) and an ASUS desktop (`k8s-agent-2`, 32 GB RAM) tainted with
  `homelab/workload=ci:NoSchedule` so heavier CI builds stay off the control plane.
- **NixOS workstations:** a gaming desktop (`gaming-pc`), a laptop (`razer-blade`), and
  NixOS-WSL (`wsl`).
- **Apple Silicon Macs:** a personal Mac mini (`austin-mini`) that doubles as a control
  workstation and self-hosted Darwin CI runner, plus a MacBook (`austin-m5-pro`), both
  managed with [nix-darwin](https://github.com/nix-darwin/nix-darwin) and
  [Home Manager](https://github.com/nix-community/home-manager).

Everything is split across six Git repositories by concern:

- `nix-config` owns every OS config, package set, kernel sysctl, firewall rule, k3s setup,
  and installer ISO, structured as standalone per-host flakes backed by opt-in shelf modules
  wired through `lib/mkHost.nix`.
- `heimdall` is my Go operational CLI built with [Cobra](https://cobra.dev/),
  [Bubble Tea](https://github.com/charmbracelet/bubbletea), and
  [Lipgloss](https://github.com/charmbracelet/lipgloss), packaged as a Nix flake and shipped
  automatically to my workstations.
- `k8s-gitops` holds an [Argo CD](https://argo-cd.readthedocs.io/) App-of-Apps tree ordered
  with sync waves (`-2` through `+2`) alongside encrypted `SopsSecret` manifests.
- `infrastructure` uses [OpenTofu](https://opentofu.org/) and
  [Digger](https://github.com/diggerhq/digger) to manage Porkbun DNS records, Tailscale
  policy/MagicDNS settings, and UniFi Network (VLANs, WLANs, firewall rules, and switch
  config on my UDM SE).
- `docs` builds an internal Tailscale-only MkDocs portal from architecture notes and synced
  READMEs, pushing images via self-hosted CI and bumping the image tag in `k8s-gitops`.
- `blog` is this public GitHub Pages site, the only piece meant to face the open internet.

```mermaid
flowchart TB
    subgraph Control["Workstations (macOS + NixOS + WSL)"]
        CLI["heimdall CLI & rebuild"]
    end

    subgraph Repos["Git Control Plane"]
        NIX["nix-config<br/>Per-host flakes + shelf modules"]
        GITOPS["k8s-gitops<br/>Argo CD App-of-Apps + SopsSecrets"]
        INFRA["infrastructure<br/>OpenTofu + Digger (DNS, Tailscale, UniFi)"]
        DOCS["docs & blog<br/>Private portal + GitHub Pages"]
    end

    subgraph Cluster["Bare-Metal NixOS k3s Cluster"]
        CP["k8s-server-1..3<br/>2014 Mac minis (etcd HA)"]
        W1["k8s-agent-1<br/>2014 Mac mini (workloads)"]
        W2["k8s-agent-2<br/>ASUS desktop (ARC + NixOS CI)"]
        TRAEFIK["Traefik + cert-manager<br/>Porkbun DNS-01 TLS"]
    end

    subgraph Edge["Private Edge (Tailscale + DNS)"]
        TS["Tailscale L4 Service<br/>TCP 80/443 passthrough"]
        DNS["Porkbun DNS + Tailscale ACL"]
    end

    CLI -->|"deploy-rs / SSH"| CP
    CLI -->|"deploy-rs / SSH"| W1
    CLI -->|"deploy-rs / SSH"| W2
    NIX -->|"OS + k3s closures"| Cluster
    GITOPS -->|"Argo CD waves -2..+2"| Cluster
    INFRA -->|"Encrypted Git state"| DNS
    TS -->|"Raw TCP 80/443"| TRAEFIK
    DNS -.->|"CNAME + DNS-01"| TS
    DOCS -->|"ARC build -> GitOps tag"| Cluster
```

Nothing gets SSHed into, tweaked by hand, and forgotten. If a firewall rule, DNS record,
Kubernetes manifest, or shell alias matters, it lives in Git.

## Why it feels like a cloud provider

When I say this feels like running a cluster in a cloud provider, I mean the underlying
*operational abstractions* map pretty directly:

| Cloud provider primitive | Homelab equivalent |
|---|---|
| Managed node groups (EKS / GKE) | `hosts/k8s/cluster-config.nix` + `hosts/k8s/flake.nix` generating all cluster nodes from one attrset |
| Rolling node pool upgrades | `heimdall cluster update` + `deploy-rs` (`autoRollback` / `magicRollback`) + weekly flake-lock PRs |
| Blast-radius isolation | Independent per-host `flake.lock` files + opt-in shelf modules |
| AMI + launch template + instance profile | CI-built NixOS installer ISO + `disko` + pre-generated SSH host keys + `sops-nix` first-boot join |
| Private ALB + ACM + Route 53 | Tailscale L4 Service to Traefik + `cert-manager` Porkbun DNS-01 + OpenTofu/Digger encrypted Git state |
| Secrets Manager + rotation | Cross-repo SOPS key hierarchy + `sops-secrets-operator` + Stakater Reloader + `rotate-password` |
| CloudWatch + alert routing | Prometheus + Loki + Grafana Alloy + Alertmanager routing alerts to Discord (`#gjallarhorn-alerts`) |
| Self-hosted CI with cloud burst | ARC `dind` pods + warm-store NixOS runners + Apple Silicon Darwin runner with `ubuntu-latest` fallback |

### Repeatable bare-metal provisioning

Cloud compute works well because nodes are replaceable. On bare metal, rebuilding a box
usually turns into an afternoon of clicking through installers, copying SSH keys, and setting
static IPs by hand.

With NixOS and [disko](https://github.com/nix-community/disko), CI builds a custom installer
ISO with my SSH keys baked in and publishes it to a rolling release. I boot a Mac mini off
USB, run an interactive `install-host` script that discovers every `disko` host in
`nix-config`, and pick the node. `disko` partitions the disk declaratively, an install hook
seeds the pre-generated SSH host key into `/mnt/etc/ssh/`, and NixOS installs the closure.
Because that host key's `age` recipient is already in `.sops.yaml`,
[sops-nix](https://github.com/Mic92/sops-nix) decrypts the k3s cluster token and Tailscale
auth key on first boot. The node comes up, takes its static IP, joins Tailscale, and joins
k3s automatically.

The entire cluster topology lives in one attrset in `hosts/k8s/cluster-config.nix`:

```nix
  nodes = {
    k8s-server-1 = {
      ip = "10.14.14.100";
      role = "server";
      clusterInit = true;  # First node initializes the cluster
    };
    # ... k8s-server-2, k8s-server-3, k8s-agent-1 ...

    # Tainted worker for CI and heavy jobs
    k8s-agent-2 = {
      ip = "10.14.14.104";
      role = "agent";
      clusterInit = false;
      driver = "e1000e";  # ASUS desktop onboard NIC (eno1), not the minis' tg3
      nodeLabels = [ "homelab/workload=ci" ];
      nodeTaints = [ "homelab/workload=ci:NoSchedule" ];
      githubRunner = true;
    };
  };
```

### Per-host flakes and offline fleet validation

Splitting `nix-config` into independent per-host flakes (one for the k8s cluster, one per
workstation) backed by opt-in shelf modules via `lib/mkHost.nix` gives me clean blast-radius
isolation. Machines still share common baseline modules, including opt-in SOPS-backed
password hashes (`users.mutableUsers = false` on enrolled NixOS desktops like `gaming-pc`)
with a cross-platform `rotate-password` helper, while weekly `hosts/k8s/flake.lock` bumps
never risk breaking `gaming-pc` or my Macs.

A fleet wrapper (`rebuild --check --all`) also lets me evaluate every Linux and Darwin host
offline from an Apple Silicon Mac, even when a target is powered off, and push remote builds
over SSH (`rebuild --host gaming-pc`) when it's online.

### Private HTTPS without open router ports, and encrypted Git state

I wanted real, browser-trusted `https://*.cyborgcomputing.net` certificates for internal apps
without forwarding any inbound ports on my router:

1. Expose k3s's built-in Traefik to the tailnet via a single Tailscale L4 Service forwarding
   raw TCP 80 and 443 with TLS passthrough.
2. Run [cert-manager](https://cert-manager.io/) with the Porkbun DNS-01 webhook so Let's
   Encrypt issues real certs out of band.
3. Point internal Porkbun DNS records at the Tailscale proxy.

Here's the L4 proxy manifest in `k8s-gitops`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: traefik-tailscale
  namespace: kube-system
  annotations:
    tailscale.com/expose: "true"
    tailscale.com/hostname: "traefik"
spec:
  type: ClusterIP
  selector:
    app.kubernetes.io/instance: traefik-kube-system
    app.kubernetes.io/name: traefik
  ports:
    - name: web
      port: 80
      targetPort: web
      protocol: TCP
    - name: websecure
      port: 443
      targetPort: websecure
      protocol: TCP
```

For DNS and Tailscale ACLs, `infrastructure` runs OpenTofu with backendless Digger in GitHub
Actions. Rather than maintaining an S3 state bucket for a small homelab DNS and tailnet
config, I use OpenTofu's native client-side encryption (`pbkdf2` + `aes_gcm`) and commit
encrypted state right to Git:

```hcl
  encryption {
    key_provider "pbkdf2" "state" {
      passphrase = var.state_passphrase
    }
    method "aes_gcm" "state" {
      keys = key_provider.pbkdf2.state
    }
    state {
      method   = method.aes_gcm.state
      enforced = true
    }
    plan {
      method   = method.aes_gcm.state
      enforced = true
    }
  }
```

Between Argo CD's sync waves (from [MetalLB](https://metallb.io/) and `sops-secrets-operator`
in Wave `-2`, through platform services and apps in Wave `0`, up to `ClusterIssuer` resources
in Wave `+2`) and OpenTofu/Digger, publishing a new private HTTPS app is two small PRs.

### Observability and Discord alerting

Metrics, logs, and alerts stay declarative too: Prometheus scrapes the cluster, Grafana Alloy
ships pod logs into Loki, and Alertmanager routes `warning` and `critical` alerts to a
Discord channel (`#gjallarhorn-alerts` on my `Himinbjörg` server) using a webhook URL mounted
from a SOPS-managed secret. `Watchdog` and `InfoInhibitor` go straight to `'null'`,
`critical` alerts inhibit matching `warning` or `info` noise, and resolved notifications keep
the channel tidy once an issue clears.

### Self-hosted CI with automatic cloud fallback

To avoid burning GitHub Actions minutes on Nix evaluations and container builds, I run three
self-hosted runner tiers:

- **ARC `dind` pods** on tainted `k8s-agent-2` for Go checks, container builds, and docs.
- **Ephemeral NixOS systemd runners** on `k8s-agent-2` sharing a warm local `/nix/store`,
  which keeps Nix flake checks fast across runs.
- **A native `launchd` Apple Silicon runner** on `austin-mini` for Darwin builds.

In `nix-config`, `scripts/ci-select-flakes.py` inspects the Nix import graph so a PR only
checks the flakes affected by changed files.

!!! tip "Always build a fallback into self-hosted CI"
    Homelabs reboot and lose power. Every self-hosted workflow runs a pre-flight check using
    `RUNNER_CHECK_TOKEN` against the GitHub runner API first. If my runner is offline, the
    job automatically falls back to `ubuntu-latest` instead of hanging a PR.

## Heimdall: the control plane CLI

Declarative NixOS, [deploy-rs](https://github.com/serokell/deploy-rs), Argo CD, and SOPS
handle the state, but routine cluster operations still meant memorizing a dozen `nix run`,
`kubectl drain`, `sops`, and `kubectl run --overrides` invocations.

So I wrote **Heimdall**, a Go CLI using Cobra, Bubble Tea, and Lipgloss. Packaging it as a
Nix flake (`buildGoModule`, stamping the commit into `heimdall version` via `ldflags`) lets
`lib/mkHost.nix` install it automatically across my workstations. Update the `heimdall` input
in each host's lock (via `./scripts/update.sh`), and every Mac, NixOS box, and WSL shell
builds the same pinned revision for its platform.

### Rolling node upgrades with `heimdall cluster update`

`heimdall cluster update` is the command I rely on most, turning bare-metal NixOS nodes into
something that behaves like an EKS or GKE managed node pool.

Every Monday at 09:00 UTC, GitHub Actions bumps `hosts/k8s/flake.lock`, runs `nix flake
check`, and logs the evaluated k3s version. In `modules/server/k8s-node.nix`, I pin the k3s
minor (`package = pkgs.k3s_1_36;`) instead of tracking unpinned `pkgs.k3s`, because
Kubernetes only supports upgrading one minor at a time. Weekly PRs pick up OS updates and k3s
patches safely; minor Kubernetes upgrades stay intentional.

After merging that PR, I roll the cluster from my Apple Silicon Mac:

```bash
heimdall cluster update --dry-run   # pre-build and dry-activate all nodes first
heimdall cluster update             # servers-first rolling update loop
heimdall cluster update k8s-agent-1 # target a single node if needed
heimdall cluster reboot-needed      # compare /run/booted-system vs /run/current-system
```

Under the hood, `hosts/k8s/flake.nix` wires up `deploy-rs` with remote builds and automatic
rollback:

```nix
    deploy = {
      sshUser = "k8sadmin";
      user = "root";
      sshOpts = [ "-o" "StrictHostKeyChecking=no" ];
      fastConnection = true;
      remoteBuild = true;  # Build on the x86_64 nodes; the Mac can't build x86_64-linux
      autoRollback = true;
      magicRollback = true;

      nodes = nixpkgs.lib.genAttrs nodeNames (name: {
        hostname = clusterCfg.nodes.${name}.ip;
        profiles.system.path = deployPkgs.deploy-rs.lib.activate.nixos self.nixosConfigurations.${name};
      });
    };
```

With `remoteBuild = true` (plus `nix.settings.trusted-users = [ "root" "k8sadmin" ]`), my
Apple Silicon Mac evaluates the flake and offloads `x86_64-linux` builds to the cluster
nodes. If an activation breaks SSH or networking, `autoRollback` and `magicRollback` revert
the NixOS generation automatically. Heimdall wraps that in a servers-first rolling loop:

```mermaid
flowchart TD
    START["heimdall cluster update"] --> PREFLIGHT["Pre-flight health check<br/>All nodes Ready + /readyz"]
    PREFLIGHT --> PREBUILD["Pre-build gate<br/>--dry-activate all target nodes"]
    PREBUILD --> NEXT["Pick next node<br/>(k8s-server-1..3 first, then agents)"]
    NEXT --> DRAIN["Cross-server cordon & drain<br/>via a different control-plane server"]
    DRAIN --> DEPLOY["deploy-rs activate<br/>(autoRollback + magicRollback)"]
    DEPLOY -->|"Activation failed"| ROLLBACK["deploy-rs rolls back<br/>Heimdall uncordons & halts"]
    DEPLOY -->|"Success"| DIFF{"Kernel, initrd, or<br/>modules changed?"}
    DIFF -->|"Yes"| REBOOT["sudo systemctl reboot<br/>wait 20s + poll SSH up to 10m"]
    DIFF -->|"No"| VERIFY
    REBOOT --> VERIFY["Verify local k3s active + local /readyz (servers)<br/>+ cross-server Ready + clusterHealthy"]
    VERIFY -->|"Timeout"| HALT["Leave node cordoned & halt"]
    VERIFY -->|"Healthy"| UNCORDON["Uncordon node"]
    UNCORDON --> MORE{"More nodes?"}
    MORE -->|"Yes"| NEXT
    MORE -->|"No"| DONE["Cluster updated"]
```

Three subtleties make this loop reliable in practice: the `--dry-activate` pre-build gate
catches build breaks before draining any workload; draining runs `sudo k3s kubectl` on a
*different* control-plane server so a server never drains itself; and reboot detection
compares `readlink -f` on `kernel`, `initrd`, and `kernel-modules` between
`/run/booted-system` and `/run/current-system` so nodes only reboot when they actually need to.

### Routine cluster operations and self-hosted CI

Outside of updates, Heimdall handles everyday cluster work from one binary:

```bash
heimdall status -w                         # live dashboard: nodes, Argo CD apps, pods, top
heimdall bifrost pihole                    # drop a nicolaka/netshoot bastion into a namespace
heimdall secrets edit porkbun-cert-manager # SOPS-edit an in-cluster SopsSecret
heimdall sync                              # Bubble Tea picker to trigger Argo CD sync
heimdall logs -f                           # Bubble Tea picker to tail pod logs
heimdall upgrade                           # check Helm-based Argo CD apps for newer charts
heimdall ai up                             # load local Qwen3.6-27B (64K ctx) in LM Studio for Zed
```

`status -w` draws a compact dashboard using a standalone `~/.kube/config-homelab`. `bifrost`
uses a fuzzy-filterable Bubble Tea picker to launch an ephemeral `nicolaka/netshoot` pod
(`bifrost-<user>`) inside any namespace and deletes it on exit (`kubectl run --rm`) unless
`--keep` is passed. `secrets` handles `SopsSecret` CRUD and updates
`apps/sopssecrets/kustomization.yaml` so `sops-secrets-operator` decrypts changes in-cluster
and Stakater Reloader rolls affected pods. Even `heimdall ai` wraps the LM Studio CLI (`lms`)
to load a local Qwen3.6-27B model at 64K context for Zed.

Heimdall's own CI (`gofmt`, `go vet`, `go build`, `go test`) also runs on an `arc-heimdall`
runner scale set inside the cluster it manages, falling back to `ubuntu-latest` if the lab is
offline.

## Trials and tribulations: what actually broke

Almost every battle scar came from declarative ideals running straight into real hardware,
stateful Linux quirks, and distributed-systems edge cases.

### Hardware, networking, and firewall battles

**PCI NIC naming left `k8s-server-1` offline.** On the Late 2014 Mac minis, the Broadcom
BCM57766 chip came up as `enp3s0f0`, not the `enp1s0f0` in my first config, leaving a fresh
install with no IP. I updated `modules/server/static-ip.nix` to match by kernel driver
(`Driver = cfg.driver`) instead: `tg3` by default for the minis, overridden to `e1000e` on
the ASUS desktop (`k8s-agent-2`).

**Locking myself out with SSH rate-limiting.** Security is my favorite part of
infrastructure, so I enabled an `iptables -m recent` rule dropping more than four new SSH
connections in 60 seconds. Immediately, `heimdall` and `deploy-rs` (which open rapid SSH
sessions per node) locked my own control workstations out of the cluster.

Even after adding a LAN exemption (`10.17.17.0/24`), rules appended directly to `INPUT`
survive NixOS firewall reloads, so the new rule stacked *behind* the old un-exempted rule.
Worse, `iptables-nft` can't `-D` delete `recent`-match rules by spec. The permanent fix in
`modules/server/hardening.nix` uses a dedicated flushed `ssh-ratelimit` chain and purges
legacy `recent:` rules from `INPUT` by reverse line number:

```nix
    extraCommands = ''
      # Drop legacy rate-limit rules appended directly to INPUT by older configs
      # (by line number: iptables-nft can't -D rules with a `recent` match by spec)
      iptables -L INPUT --line-numbers -n | grep 'recent:' | cut -d' ' -f1 | sort -rn | xargs -r -n1 iptables -D INPUT
      iptables -N ssh-ratelimit 2>/dev/null || iptables -F ssh-ratelimit
      iptables -A ssh-ratelimit -s 10.17.17.0/24 -j RETURN
      iptables -A ssh-ratelimit -s 10.14.14.0/24 -j RETURN
      iptables -A ssh-ratelimit -i tailscale0 -j RETURN
      iptables -A ssh-ratelimit -m recent --set
      iptables -A ssh-ratelimit -m recent --update --seconds 60 --hitcount 4 -j DROP
      iptables -C INPUT -p tcp --dport 22 -m conntrack --ctstate NEW -j ssh-ratelimit 2>/dev/null \
        || iptables -A INPUT -p tcp --dport 22 -m conntrack --ctstate NEW -j ssh-ratelimit
    '';
```

I also exempted `tailscale0` and set `my.tailscale.ssh = false` on k3s nodes so `heimdall`
and `deploy-rs` talk straight to `sshd` with keys without tripping over tailnet SSH ACLs.

**`fwupd` activation races and `servicelb`.** Having `services.fwupd.enable = true` on 2014
Mac minis (which never get LVFS updates) let `fwupd-refresh.timer` fire mid-switch during a
`fwupd` bump and fail `deploy-rs`, so I dropped it from cluster nodes. I also had to pass
`--disable=servicelb` on k3s servers and open port `7946` (TCP/UDP) so MetalLB wouldn't fight
Klipper ServiceLB over `LoadBalancer` VIPs.

### Nix, flakes, and CI sharp edges

**Splitting the monolithic flake into per-host flakes and shelf modules.** First I split a
monolithic root `flake.nix` into per-host flakes, then did a follow-up refactor to introduce
`lib/mkHost.nix` and retire `shared/` into opt-in shelf modules. It was a heavy stretch of
plumbing, and worth every bit of it once each host stopped stepping on the others.

**Compiling `deploy-rs` from source.** Having `deploy-rs` follow my local `nixpkgs` broke
binary cache hits and forced Rust compiles from scratch until I added a small overlay swapping
in `nixosPkgs.deploy-rs`.

**Infinite recursion in a security overlay.** Shipping an urgent Tailscale security bump
ahead of `nixpkgs-unstable` with `lib.optionalAttrs (lib.versionOlder prev.tailscale.version
...) { tailscale = ...; }` triggered Nix infinite recursion because attribute keys depended on
evaluating `prev`. Keeping the `tailscale =` key static and branching inside the value fixed
it immediately.

**The private `git+ssh` flake input tax.** Keeping `heimdall` private meant every privilege
boundary needed SSH agent plumbing: `Defaults env_keep += "SSH_AUTH_SOCK"` plus priming the
agent before `sudo darwin-rebuild`, building as user with `--sudo` on NixOS, pre-fetching
with `nix flake archive` during fresh Mac bootstraps, and writing a deploy key to
`$RUNNER_TEMP` with an `EXIT` trap (plus a pinned GitHub Ed25519 host key, since
`ssh-keyscan` flaked in CI).

**SOPS footguns, CI `jq` traps, and macOS antivirus.** Human workstation `ssh-ed25519` keys
stay raw in `.sops.yaml` (piping them through `ssh-to-age` silently broke decryption; only
machine host keys get converted), macOS SOPS defaults to `~/Library/Application
Support/sops/age/`, and `sops rotate` must run *before* `sops updatekeys`. In CI, an expired
`RUNNER_CHECK_TOKEN` made `jq` crash on GitHub's error object until guarded with
`(.runners // [])`. On macOS, real-time endpoint antivirus scanning stalled `/nix/store`
execution until `/nix` was excluded.

### Heimdall, Kubernetes, and GitOps gotchas

**Stale `Ready` states during rolling reboots.** Right after rewriting `heimdall cluster
update` into its rolling loop, I hit two subtle bugs: cluster health wasn't rechecked before
each subsequent node, and right after a server reboots, `kubectl wait --for=condition=Ready`
on another server can still see a *stale pre-reboot* `Ready` status while `/readyz` answers
from a different control-plane node. The fix in `internal/cmd/cluster_update.go` verifies the
rebooted node itself first:

```go
	ready := func() bool {
		// Check on the node itself first: right after a reboot the Node object can
		// still show the stale pre-reboot Ready, and /readyz may come from another server.
		if _, err := sshRun(addr, 5, "systemctl is-active --quiet k3s"); err != nil {
			return false
		}
		if n.Role == "server" {
			if _, err := sshRun(addr, 5, "sudo k3s kubectl get --raw=/readyz"); err != nil {
				return false
			}
		}
		return kubectlQuiet(n.Name, fmt.Sprintf("wait --for=condition=Ready node/%s --timeout=10s", n.Name)) == nil &&
			clusterHealthy() == nil
	}
```

**k3s cert SANs, `tailscale status --json`, and the local registry detour.** Early versions
of Heimdall blindly probed Tailscale hostnames over SSH and waited for timeouts; parsing
`tailscale status --json` once via `sync.Once` and only using `Online: true` peers made
lookups instant. Because Tailscale hostnames aren't in k3s TLS cert SANs, `heimdall cluster
connect` pins the server URL to `https://10.14.14.100:6443` inside a standalone
`~/.kube/config-homelab` (`0600`) so it never touches `~/.kube/config`. And while fighting
Docker Desktop `kind` registry mirrors during `bifrost` testing, I built a whole `heimdall
registry` command, then realized setting `imagePullPolicy` to `Always` and pulling straight
from GHCR was simpler and deleted it the same day.

**Ingress pivot, mobile DNS, and Helm/Argo CD surprises.** Ingress evolved from Cloudflare +
`external-dns` templates to Tailscale L7 (`*.ts.net` certs only) before landing on Tailscale
L4 to Traefik + Porkbun DNS-01. Public CNAMEs pointing directly at `*.ts.net` also returned
`NXDOMAIN` on mobile resolvers even with Tailscale connected, so I swapped them to point at
a single `traefik.cyborgcomputing.net` `A` record holding Traefik's private Tailscale IP.
Along the way, `tailscale-operator` silently ignored `oauth.existingSecret` until switched
to `oauthSecretVolume.secret.secretName` with `ServerSideApply=true`; ARC
(`gha-runner-scale-set`) couldn't auto-discover its controller service account under Argo
CD's `helm template` until `controllerServiceAccount` was set explicitly; and `loki-stack
2.10.2` choked on custom `schema: v13` + `tsdb`, forcing a revert to `v11` before I upgraded
to Loki 3.6.20 SingleBinary.

### Quick detour: NixOS on the gaming desk

Running NixOS on my workstations brought its own hardware stories:

- **All-core Nix builds as a thermal test:** sustained builds during a reinstall triggered
  thermal shutdowns on `gaming-pc`, exposing dried AIO thermal paste and a dusty radiator.
- **Keeping Pascal alive:** my GTX 1060 6 GB needed NVIDIA's `legacy_580` branch (newer
  branches dropped Pascal, and open modules require Turing+), and suspend is disabled because
  resuming corrupted KWin (`Xid 13`).
- **Bambu Studio on NVIDIA EGL:** wrapping unfree Bambu Studio with `symlinkJoin` and
  `wrapProgram` to run OpenGL through Mesa Zink over NVIDIA Vulkan fixed a blank 3D viewport
  with zero source recompilation.
- **RuneLite under Proton:** pointing `JAVA_TOOL_OPTIONS` at a nonexistent socket directory
  (`-Djdk.net.unixdomain.tmpdir=C:\nonexistent-afunix`) forced a fallback to TCP loopback and
  worked around Wine's AF_UNIX socket crash.

!!! note "Why the pain is still worth it"
    Every one of those issues cost an evening to debug. With NixOS and GitOps, once you fix a
    weird `iptables-nft` quirk, a Broadcom NIC driver match, or a Mesa Zink wrapper once, you
    commit it to Git and never have to remember it again.

## What's still left to do

I don't want to make this sound finished. There's real engineering debt left across the
stack:

- **Heimdall tests and hardcoded inventory.** `go test ./...` currently prints `[no test
  files]`, leaving pure helpers untested. The cluster nodes are also hardcoded in
  `cluster.go` (duplicating `cluster-config.nix`), and `--config` is declared but unused.
- **Removing `k8s-server-1` as a single point of failure.** `heimdall cluster update` fails
  over across control-plane servers during drains, but everything else still pins
  `k8s-server-1`: `cluster connect`, `status` (via `~/.kube/config-homelab`), and
  `cluster-config.nix`'s `serverAddr` hardcode `10.14.14.100:6443`, while `bifrost`, `sync`,
  `logs`, and `cluster status` hardcode `k8s-server-1` over SSH. Adding an HA API VIP (like
  `kube-vip`) and SSH failover is high on the list.
- **Known CLI bugs and the `heimdall` vs. `rebuild` split.** `heimdall upgrade` assumes HTTP
  `index.yaml` repos and `kind: Application`, missing OCI charts (`arc-controller`) and
  `ApplicationSet`s (`arc-runners`). Two bugs also need fixing: `secrets create` writes a
  `.yaml.decrypted` temp file that misses `.sops.yaml`'s `\.yaml$` regex, and `bifrost`'s
  retry path falls back to local `kubectl` even in SSH mode. I also want to decide whether
  `heimdall` and the Bash `rebuild` CLI should eventually merge.
- **Replicated storage, backups, policy enforcement, and legacy cleanup.** PVCs run on
  non-replicated `openebs-hostpath` (`reclaimPolicy: Delete`) with no automated cluster
  backup pipeline yet, my [Kyverno](https://kyverno.io/) policies
  (`disallow-privileged-containers`, `disallow-host-namespaces`, `require-labels`) are still
  in `Audit` mode rather than `Enforce`, and superseded `bootstrap/` manifests in
  `k8s-gitops` (`metallb`, `sops-secrets-operator`) still need cleanup.
- **Finishing `razer-blade` enrollment.** Its `hardware-configuration.nix` is still a
  placeholder waiting to be generated on hardware, and the host isn't enrolled in
  `.sops.yaml` yet.

## Is it worth it?

For me, yes, completely.

If you just want a couple of containers running Plex and Home Assistant with minimal
friction, NixOS plus k3s plus OpenTofu plus a custom Go CLI is massive overkill. The upfront
learning curve is very real, and you *will* spend evenings untangling Nix overlays,
`iptables-nft` rules, and Kubernetes upgrade mechanics.

If you enjoy infrastructure engineering, though, and want a homelab that teaches real
platform skills while staying rock-solid once dialed in, I haven't found anything better.
Wiping a twelve-year-old Mac mini, booting a USB stick, watching it join Tailscale and k3s by
itself, and rolling weekly OS and Kubernetes updates across the fleet with `heimdall cluster
update` is hard to beat. There's still plenty left on the roadmap, and that's half the fun.
