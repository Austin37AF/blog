---
date: 2026-12-19
slug: hardening-my-homelab-defense-in-depth
authors: [austin]
categories:
  - Kubernetes
  - Infrastructure
  - Nix
  - Open Source
tags:
  - homelab
  - security
  - tailscale
  - k3s
  - kyverno
  - networkpolicy
  - cert-manager
  - traefik
  - opentofu
  - nixos
  - delistd
---

# Hardening My Homelab: Tailscale ACLs, Wildcard TLS, Kyverno Enforce, and NetworkPolicies

At the end of [my previous post on running NixOS and Heimdall](nixos-homelab-heimdall.md), I
admitted that my Kyverno policies were still sitting in `Audit` mode and plenty of hardening
debt remained. Once the cluster settled into weekly rolling updates, I went back through the
stack from the tailnet edge down to individual pods and closed the gaps I'd been ignoring.
Security is my favorite part of infrastructure, and running self-hosted GitHub Actions
Docker-in-Docker (`dind`) runners on bare metal turns a homelab into a real blast-radius
problem if everything shares a flat trust zone.

!!! abstract "TL;DR"
    - **The threat model:** closing the lateral paths that actually matter in a homelab,
      starting with privileged DinD CI runners sharing a tailnet with personal workstations
      and internal service names leaking into public Certificate Transparency logs.
    - **Four layers in Git:** isolating k3s nodes onto `tag:k8s-node` in Tailscale ACLs,
      moving Traefik onto a single `*.cyborgcomputing.net` wildcard `TLSStore`, scaling
      Kyverno to two replicas and flipping baseline policies to `Deny`, and isolating
      namespaces with `kube-router` `NetworkPolicy` manifests.
    - **The payoff and the scars:** self-hosting `delistd` (with an unauthenticated headless
      Chromium sidecar) safely inside those guardrails, after debugging a Cloudflare
      `cert-manager` cleanup bug, a `nix-darwin`/`tailscaled` `os.Root` clash, and a macOS
      Network Extension listen-queue wedge.

<!-- more -->

## Why harden a homelab?

Nothing in my cluster is exposed directly to the public internet, so it's tempting to stop at
"it's behind Tailscale and a VLAN firewall" and move on. That argument falls apart the moment
you run self-hosted CI.

On `k8s-agent-2`, Actions Runner Controller (ARC) spins up privileged Docker-in-Docker pods
for builds across my repos. Even when you only run CI on your own repositories, build steps
pull third-party GitHub Actions, container base images, Go modules, and npm or Python
packages. A single compromised dependency inside a privileged DinD pod shouldn't be able to
scan my home LAN, talk to my router API, reach personal laptops over Tailscale, or pivot into
Vaultwarden or Argo CD.

The goal wasn't to turn a homelab into a compliance checklist. I wanted four concrete layers
in Git—tailnet ACLs, wildcard TLS, admission enforcement, and pod-level network isolation—so
each layer still holds if the one above it slips.

```mermaid
flowchart TB
    subgraph Workstations["Workstations (tag:homelab / autogroup:admin)"]
        DEV["Macs + NixOS desktops<br/>Workstation VLAN (192.168.20.0/24)"]
    end

    subgraph L1["Layer 1: Tailscale ACLs + OpenTofu"]
        ACL["tag:homelab -> tag:k8s (TCP 80/443)<br/>tag:homelab -> tag:k8s-node (admin)<br/>tag:k8s-node -> tag:homelab (TCP 9100 only)"]
    end

    subgraph L2["Layer 2: Edge TLS (kube-system)"]
        TLS["Traefik default TLSStore<br/>Single *.cyborgcomputing.net cert"]
    end

    subgraph L3["Layer 3: Admission Control (Kyverno x2)"]
        KYV["Deny privileged + host namespaces<br/>Audit :latest tags (app namespaces)"]
    end

    subgraph L4["Layer 4: kube-router NetworkPolicies"]
        APPS["Core apps & delistd<br/>Scoped ingress + egress"]
        ARC["arc-runners (privileged DinD)<br/>Deny ingress, block RFC1918 + CGNAT"]
    end

    DEV --> ACL
    ACL --> TLS
    TLS --> APPS
    KYV -.->|"Enforce on CREATE/UPDATE"| APPS
    ARC -.->|"arc-infrastructure only: 192.168.10.1:443"| GW["Router API"]
```

## Layer 1: Closing the Tailscale bypass around VLAN firewalls

The most interesting gap I found was hiding in plain sight.

On my UDM SE, UniFi firewall rules already blocked traffic from the cluster VLAN
(`192.168.10.0/24`) to the workstation VLAN (`192.168.20.0/24`) at L3. On paper, a compromised k3s
node couldn't touch my Macs or NixOS desktops. In practice, every k3s node and workstation
carried the same `tag:homelab` in Tailscale, and `policy.hujson` granted `tag:homelab` full
`"ip": ["*"]` access to `tag:homelab`. Any node in the cluster could route straight around
the UniFi firewall over `tailscale0` and hit SSH or VNC on my personal machines.

Closing that bypass took coordinated changes across `nix-config` and `infrastructure`:

**Advertise a dedicated node tag in NixOS.** In `nix-config` (`hosts/k8s/k8s-base.nix`),
cluster nodes now advertise `tag:k8s-node` instead of `tag:homelab`, while keeping
`my.tailscale.ssh = false` so `heimdall` and `deploy-rs` still authenticate to plain `sshd`
with keys:

```nix
  # Plain sshd with keys on the nodes: heimdall/deploy-rs over Tailscale
  # must not depend on tailnet SSH ACL rules.
  # Isolate k3s/CI nodes onto tag:k8s-node (policy.hujson restricts k8s-node -> homelab to tcp:9100 only).
  my.tailscale.ssh = false;
  my.tailscale.tags = [ "tag:k8s-node" ];
```

**Enforce device tags declaratively in OpenTofu.** Relying solely on `--advertise-tags`
only applies when a node re-authenticates. Adding `tailscale/devices.tf` in
`infrastructure` pins `tag:k8s-node` on all k3s nodes during `tofu apply` right after the
ACL policy updates, so manual Tailscale admin console edits can't drift:

```hcl
locals {
  k8s_nodes = toset([
    "k8s-server-1",
    "k8s-server-2",
    "k8s-server-3",
    "k8s-agent-1",
    "k8s-agent-2",
  ])
}

data "tailscale_device" "k8s_nodes" {
  for_each = local.k8s_nodes
  hostname = each.value
}

resource "tailscale_device_tags" "k8s_nodes" {
  for_each   = local.k8s_nodes
  device_id  = data.tailscale_device.k8s_nodes[each.key].node_id
  tags       = ["tag:k8s-node"]
  depends_on = [tailscale_acl.main]
}
```

**Cut `tag:k8s-node -> tag:homelab` down to `tcp:9100`, tighten SSH, and assert it in ACL
`tests`.** Workstations (`autogroup:admin` and `tag:homelab`) still have full admin
reachability to `tag:k8s-node` and `tag:nas`, and k3s nodes can talk to each other and the
NAS. In the reverse direction, cluster nodes can only reach workstations on TCP `9100` so
Prometheus and Blackbox Exporter can keep scraping `node_exporter` on `austin-mini`. I also
dropped `root` from tagged-host Tailscale SSH rules and switched admin `root` Tailscale SSH
to `"check"` mode so root sessions require periodic interactive re-authentication. Built-in
`"tests"` assertions cause Tailscale to reject the policy push during `tofu apply` if any
rule regresses:

```jsonc
  "grants": [
    {
      // Personal admin devices and trusted workstations can administer all homelab hosts and k3s nodes
      "src": ["autogroup:admin", "tag:homelab"],
      "dst": ["autogroup:admin", "tag:homelab", "tag:k8s-node", "tag:nas"],
      "ip": ["*"],
    },
    {
      // k3s Prometheus and blackbox-exporter can scrape austin-mini node_exporter (tcp:9100) only
      "src": ["tag:k8s-node"],
      "dst": ["tag:homelab"],
      "ip": ["tcp:9100"],
    },
  ],

  "ssh": [
    {
      // Require periodic interactive re-authentication (check mode) for root Tailscale SSH
      "action": "check",
      "src": ["autogroup:admin"],
      "dst": ["tag:homelab", "tag:k8s-node", "tag:nas", "autogroup:self"],
      "users": ["root"],
    },
    {
      // Non-root Tailscale SSH only from trusted workstations (no tagged-host root SSH)
      "action": "accept",
      "src": ["tag:homelab"],
      "dst": ["tag:homelab", "tag:k8s-node", "tag:nas"],
      "users": ["autogroup:nonroot"],
    },
  ],

  "tests": [
    {
      // Compromised k3s/CI nodes must only reach workstations on node_exporter (9100)
      "src": "tag:k8s-node",
      "accept": ["tag:homelab:9100", "tag:k8s-node:6443", "tag:nas:2049"],
      "deny": ["tag:homelab:22", "tag:homelab:443", "tag:homelab:5900", "tag:k8s:443"],
    },
  ],
```

With that in place, the overlay network finally matches the physical VLAN boundaries instead
of quietly punching a hole through them.

## Layer 2: Stopping internal hostnames from leaking into public CT logs

Even though every cluster Ingress sits behind Tailscale and resolves via a single proxy `A`
record, issuing per-host Let's Encrypt certificates has a side effect: every public CA logs
issued certificates to public Certificate Transparency (CT) logs. Checking `crt.sh` for my
domain gave anyone on the internet a neat inventory of internal services (`vault.`, `argocd.`,
`unifi.`, and so on).

I'd already migrated `cert-manager` from the Porkbun webhook to Cloudflare's native DNS-01
solver for `cyborgcomputing.net`, so switching to a single wildcard certificate was clean.
In `k8s-gitops` (`apps/traefik-tailscale/wildcard-tls.yaml`), one `Certificate` in
`kube-system` covers `*.cyborgcomputing.net` and the apex domain, and Traefik's cluster-wide
`default` `TLSStore` serves it for every HTTPS router:

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: cyborgcomputing-wildcard-tls
  namespace: kube-system
spec:
  secretName: cyborgcomputing-wildcard-tls
  issuerRef:
    name: letsencrypt-prod
    kind: ClusterIssuer
  dnsNames:
    - "*.cyborgcomputing.net"
    - "cyborgcomputing.net"
---
apiVersion: traefik.io/v1alpha1
kind: TLSStore
metadata:
  name: default
  namespace: kube-system
spec:
  defaultCertificate:
    secretName: cyborgcomputing-wildcard-tls
  certificates:
    - secretName: cyborgcomputing-wildcard-tls
```

From there, I stripped `cert-manager.io/cluster-issuer` and `spec.tls` from every Ingress
manifest and set Traefik's TLS router annotations directly:

```yaml
  annotations:
    traefik.ingress.kubernetes.io/router.entrypoints: websecure
    traefik.ingress.kubernetes.io/router.tls: "true"
```

!!! warning "Delete legacy `Certificate` objects after migrating"
    Removing `cert-manager.io/cluster-issuer` and `spec.tls` from your Ingresses stops
    `cert-manager` from creating *new* certificates, but existing per-host `Certificate`
    objects keep living in their namespaces. If you don't delete them (and their stale TLS
    `Secret`s), `cert-manager` will quietly renew them 60 days later and push your internal
    hostnames right back into CT logs.

## Layer 3: Flipping Kyverno from Audit to Enforce

Leaving Kyverno in `Audit` mode was one of the explicit pieces of debt from the last post.
Before flipping anything to `Deny`, though, I had to fix a rolling-upgrade hazard:
`admissionController.replicas` was still set to `1`.

During `heimdall cluster update`, nodes cordon and drain one at a time. With a single
admission controller pod in `Enforce` mode, draining the node running Kyverno stalls pod
creation webhooks until the pod reschedules and becomes ready. Scaling
`admissionController.replicas` to `2` in `apps/kyverno.yaml` ensures a live webhook endpoint
survives every rolling drain.

Next, I updated `apps/kyverno-policies/pod-security-baseline.yaml` using Kyverno's
`policies.kyverno.io/v1beta1` `ValidatingPolicy` format. Instead of disabling enforcement
globally because system daemons and DinD runners legitimately need elevated privileges, I
scoped `matchConstraints.namespaceSelector` with `NotIn` to exclude infrastructure and CI
namespaces (`kube-system`, `metallb-system`, `arc-runners`, `monitoring`, `tailscale`,
`openebs`, `kyverno`, `trivy-system`) and flipped `disallow-privileged-containers` and
`disallow-host-namespaces` (`hostPID`, `hostIPC`, `hostNetwork`) to `Deny`.

I also added `disallow-latest-tag`, starting it intentionally in `Audit`:

```yaml
apiVersion: policies.kyverno.io/v1beta1
kind: ValidatingPolicy
metadata:
  name: disallow-latest-tag
spec:
  validationActions:
    - Audit  # Starts in Audit to surface mutable tags before flipping to Deny
  evaluation:
    background:
      enabled: true
  matchConstraints:
    namespaceSelector:
      matchExpressions:
        - key: kubernetes.io/metadata.name
          operator: NotIn
          values:
            - kube-system
            - metallb-system
            - arc-runners
            - monitoring
            - tailscale
            - openebs
            - kyverno
            - trivy-system
    resourceRules:
      - apiGroups: [""]
        apiVersions: ["v1"]
        operations: ["CREATE", "UPDATE"]
        resources: ["pods"]
  validations:
    - expression: >-
        (!has(object.spec.containers) || object.spec.containers.all(c,
          !c.image.endsWith(':latest') &&
          (c.image.contains('@sha256:') ||
           c.image.split('/')[size(c.image.split('/')) - 1].contains(':')))) &&
        (!has(object.spec.initContainers) || object.spec.initContainers.all(c,
          !c.image.endsWith(':latest') &&
          (c.image.contains('@sha256:') ||
           c.image.split('/')[size(c.image.split('/')) - 1].contains(':'))))
      message: "Using a mutable ':latest' image tag or omitting an explicit tag/digest is not allowed."
```

Starting `disallow-latest-tag` in `Audit` is pragmatic: my internal `homelab-docs`
Deployment still tracks `:latest`, and community Helm charts routinely ship untagged init
containers. Auditing first surfaces every offender in `PolicyReport` objects without
breaking an unrelated Argo CD sync at midnight.

## Layer 4: Kubernetes `NetworkPolicy` isolation

k3s ships with `kube-router` enforcing `networking.k8s.io/v1` `NetworkPolicy` objects out of
the box, so I didn't need to swap CNIs to lock down east-west and egress traffic. All
policies live under `apps/network-policies/` and deploy through a dedicated Argo CD
`Application`.

### Boxing in privileged DinD CI runners

`arc-runners` is the highest-risk namespace in the cluster because DinD requires privileged
containers. Since Kyverno has to exempt `arc-runners`, network isolation does the heavy
lifting:

```yaml
# Default policy for all pods in arc-runners:
# - Deny all ingress
# - Allow egress only to CoreDNS (kube-system:53) and the public internet
#   (blocking RFC1918 LANs/cluster CIDRs and Tailscale CGNAT)
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: arc-runners-default
  namespace: arc-runners
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
  ingress: []
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
      ports:
        - protocol: UDP
          port: 53
        - protocol: TCP
          port: 53
    - to:
        - ipBlock:
            cidr: 0.0.0.0/0
            except:
              - 10.0.0.0/8
              - 172.16.0.0/12
              - 192.168.0.0/16
              - 100.64.0.0/10
---
# Narrow exception: only the `infrastructure` runner scale set can reach the router API
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: arc-infrastructure-unifi-egress
  namespace: arc-runners
spec:
  podSelector:
    matchLabels:
      homelab/arc-repo: infrastructure
  policyTypes:
    - Egress
  egress:
    - to:
        - ipBlock:
            cidr: 192.168.10.1/32
      ports:
        - protocol: TCP
          port: 443
```

In `apps/arc-runners.yaml`, the `ApplicationSet` stamps `homelab/arc-repo: "{{repo}}"` onto
each scale set's pod template. That way `arc-docs` and `arc-heimdall` have zero path to the
LAN, cluster pods, or Tailscale peers, while `arc-infrastructure` gets a single `/32`
exception to `192.168.10.1:443` so OpenTofu can manage the UniFi controller.

### Core apps and the k3s/MetalLB SNAT catch

I wrote matching policies for the core application namespaces:

- **`vaultwarden`:** ingress on TCP `8080` from `kube-system` (Traefik) and `homepage` only;
  egress limited to CoreDNS and public TCP `443` (for the `rclone` Google Drive backup
  sidecar), blocking all RFC1918 and `100.64.0.0/10` ranges.
- **`homelab-docs`:** ingress on TCP `8080` from Traefik and Homepage; `egress: []`. Static
  nginx serving baked MkDocs assets doesn't need outbound network access at all.
- **`home-assistant`:** ingress on TCP `8123` only; egress keeps LAN and IoT reachability
  while blocking cluster pod/service CIDRs (`10.42.0.0/16`, `10.43.0.0/16`) and Tailscale
  CGNAT (`100.64.0.0/10`).
- **`pihole`:** ingress on DNS (`53` TCP/UDP) and web UI (`80`); egress restricted to CoreDNS
  plus public `53`, `80`, and `443` for upstream resolvers and adlist updates.
- **`argocd` and `monitoring`:** ingress restricted to intra-namespace components, Traefik,
  Tailscale proxy pods, Homepage widgets, and Prometheus scrapes (plus `10250` for Prometheus
  Operator admission/conversion webhooks).

One k3s/MetalLB quirk caught my attention while writing the ingress rules for LAN-exposed
services (`pihole`, `home-assistant`, Grafana in `monitoring`). With MetalLB's default
`externalTrafficPolicy: Cluster`, traffic hitting a `LoadBalancer` VIP on a node that doesn't
host the target pod gets SNAT'd through `cni0`/`flannel.1` before arriving at the pod. The
same masquerading happens when `kube-apiserver` invokes admission or conversion webhooks on
`10250`.

If you write strict `ipBlock` ingress rules expecting the original LAN client subnet or
control-plane node IP, `kube-router` sees the masqueraded CNI source address instead and
silently drops valid traffic. For pods behind `Cluster`-mode MetalLB VIPs or `kube-apiserver`
webhooks, scoping those specific ports without an overly narrow `ipBlock` avoids breaking LAN
clients and operator webhooks while still keeping every other port closed.

## Putting the stack to work: self-hosting `delistd` safely

Right after landing those four layers, I had a great test case for them: self-hosting
[delistd](https://github.com/drumandbytes/delistd), an open-source alternative to services
like DeleteMe that automates GDPR/CCPA data-broker opt-out emails and web forms.

`delistd` is exactly the kind of useful self-hosted tool that makes me nervous on a flat
network:

- The web UI has **no built-in authentication**.
- Automated opt-out form filling (`delistd fill`) drives a headless Chromium sidecar
  (`chromedp/headless-shell`) over Chrome DevTools Protocol on port `9222`, which is also
  unauthenticated.
- Its SQLite database holds personal contact details you'd never want exposed to a
  compromised browser renderer or another pod.

With all four layers already in place, deploying `delistd` safely was mostly wiring up the
existing primitives:

```mermaid
flowchart LR
    TS["Tailscale Admin /<br/>tag:homelab"] -->|"HTTPS (wildcard cert)"| TR["Traefik<br/>(kube-system)"]
    HP["Homepage<br/>siteMonitor"] -->|"TCP 8080"| APP
    TR -->|"TCP 8080"| APP

    subgraph POD["delistd Pod (automountServiceAccountToken: false)"]
        APP["delistd (:8080)<br/>UID 65532, read-only rootfs<br/>mounts delistd-data PVC"]
        CHROME["chromedp/headless-shell (:9222)<br/>read-only rootfs, drop ALL caps<br/>NO PVC mount (tmp + shm only)"]
        APP -->|"localhost:9222"| CHROME
    end

    POD -->|"DNS (53) + Public 80/443/465/587/993"| NET["Public Internet<br/>(RFC1918 + 100.64.0.0/10 blocked)"]
    OTHER["Any other pod"] -.->|"Blocked by NetworkPolicy (:9222)"| CHROME
```

- **Edge access without CT leakage:** exposed only via Tailscale-only Traefik ingress on the
  shared `*.cyborgcomputing.net` wildcard cert, with `DELISTD_ALLOWED_HOSTS` pinned to local
  and its explicit hostname. No built-in login is acceptable only because Tailscale ACLs limit
  Traefik access to `autogroup:admin` and `tag:homelab`.
- **Container boundaries validated by Kyverno:** `automountServiceAccountToken: false` and a
  `RuntimeDefault` seccomp profile on the pod; `delistd` runs non-root (`65532`) with a
  read-only root filesystem and `capabilities.drop: [ALL]`. The Chromium sidecar runs in a
  separate container with `privileged: false`, `allowPrivilegeEscalation: false`,
  `readOnlyRootFilesystem: true`, `capabilities.drop: [ALL]`, ephemeral `/dev/shm` and `/tmp`
  mounts, and **no mount** of the `delistd-data` PVC.
- **Strict ingress and egress isolation:** `apps/network-policies/delistd.yaml` keeps `:9222`
  strictly pod-local and stops a compromised browser session from SSRF'ing the LAN, cluster,
  or tailnet:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: delistd-isolation
  namespace: delistd
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: homepage
      ports:
        - protocol: TCP
          port: 8080  # Blocks Chromium DevTools (9222) from every other pod
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
      ports:
        - protocol: UDP
          port: 53
        - protocol: TCP
          port: 53
    - to:
        - ipBlock:
            cidr: 0.0.0.0/0
            except:
              - 10.0.0.0/8
              - 172.16.0.0/12
              - 192.168.0.0/16
              - 100.64.0.0/10
      ports:
        - protocol: TCP
          port: 80
        - protocol: TCP
          port: 443
        - protocol: TCP
          port: 465
        - protocol: TCP
          port: 587
        - protocol: TCP
          port: 993
```

Having those guardrails already in Git meant deploying a sensitive app with a headless browser
sidecar took one clean PR instead of an afternoon of ad-hoc workarounds.

## What actually broke along the way

Hardening rarely goes cleanly on the first apply, and this pass turned up three sharp bugs
across three different layers of the stack.

### `cert-manager#7540`: Cloudflare DNS-01 cleanup `Error 7003`

Right after creating the `*.cyborgcomputing.net` wildcard `Certificate`, the ACME DNS-01
challenge validated and Let's Encrypt issued the cert. Then `cert-manager` (`v1.16.2`) got
stuck in a cleanup loop logging `DELETE /zones//dns_records/... Error 7003`.

Notice the empty segment between `/zones/` and `/dns_records/`. Cloudflare's API stopped
returning `zone_id` on individual DNS record objects, and older `cert-manager` releases read
`zone_id` back from the record response during TXT cleanup instead of reusing the zone ID
they had already resolved ([cert-manager#7540](https://github.com/cert-manager/cert-manager/issues/7540)).
Upgrading `cert-manager` from `v1.16.2` to `v1.21.4` in `apps/cert-manager.yaml` (along with
switching deprecated `installCRDs: true` to `crds.enabled: true` and adding
`ServerSideApply=true` on the Argo CD app) fixed cleanup immediately. I was relieved to hit
this during the wildcard rollout instead of watching certificate renewals silently jam 60 days
later.

### `nix-darwin` vs. `tailscaled >= 1.104` on `/etc/resolver/ts.net`

After a routine Nix flake update on my Macs, `tailscaled` refused to manage MagicDNS split
DNS with `openat ts.net: path escapes from parent`.

Starting in Tailscale `1.104`, `tailscaled` switched resolver writes to Go's `os.Root` to
prevent symlink traversal. On macOS, `nix-darwin`'s `services.tailscale` module manages
`/etc/resolver/ts.net` as a symlink into `/nix/store`, which `os.Root` rejects by design.
Letting `tailscaled` replace it with a regular file made the next `darwin-rebuild` abort
when it found a non-Nix file at that path. The fix in `modules/darwin/tailscale.nix` is one
line handing the resolver file back to `tailscaled`:

```nix
  config = lib.mkIf cfg.enable {
    services.tailscale.enable = true;
    # Let tailscaled (>= 1.104) manage /etc/resolver/ts.net as a regular file.
    # nix-darwin's symlink triggers tailscaled's os.Root check ("path escapes from
    # parent") and causes darwin-rebuild to abort on tailscaled's own resolver file.
    environment.etc."resolver/ts.net".enable = lib.mkForce false;
    environment.systemPackages = [ tailscaleJoin ];
  };
```

### macOS `NEFilterDataProvider` listen-queue leak (`128/128/128 *.9100`)

The weirdest bug showed up while verifying Prometheus scrapes right after locking
`tag:k8s-node -> tag:homelab` down to `tcp:9100`. Scrapes to `austin-mini:9100` kept timing
out, which looked like an ACL mistake at first.

It wasn't Tailscale. Running `netstat -Lan` on `austin-mini` showed `node_exporter`'s listen
queue completely wedged at `128/128/128` on `*.9100`. Yet `sample` and `SIGQUIT` stack dumps
showed Go's accept loop sitting peacefully inside `kevent`, completely unaware that the
backlog was full—the exact macOS symptom tracked in
[golang/go#54529](https://github.com/golang/go/issues/54529).

Digging into active system extensions turned up the culprit: an expired third-party endpoint
firewall still had an active macOS `NEFilterDataProvider` Network Extension resetting incoming
`:9100` connections mid-handshake and leaking slots in the kernel's completed-connection queue
until the backlog hit `128` and refused new accepts. Removing the stale Network Extension
cleared the queue immediately, and Prometheus scrapes went green without touching `node_exporter`
or Tailscale.

## What's still left

This pass closed the biggest gaps, not all of them:

- **Enforcing `disallow-latest-tag` and moving toward `Restricted` Pod Security:**
  `disallow-latest-tag` stays in `Audit` until I finish pinning mutable tags in internal
  manifests and upstream chart init containers. After that, I want to audit app namespaces
  against Kubernetes `Restricted` defaults (non-root, drop `ALL` capabilities,
  `RuntimeDefault` seccomp) and enforce them selectively.
- **Egress policies on `argocd` and `monitoring`:** both namespaces have ingress isolation
  today, while egress stays open so Argo CD can pull Git/Helm repos and Prometheus/Alertmanager
  can scrape nodes and notify Discord. Tightening those egress paths is doable, just higher
  maintenance.
- **Routing Kyverno and Trivy findings to Discord:** Kyverno background scans and Trivy
  Operator already surface policy violations and CVEs inside the cluster, but alerting on
  high-severity regressions in `#gjallarhorn-alerts` is still on the backlog.
- **Unfinished platform debt:** an HA Kubernetes API VIP (removing `k8s-server-1` as a single
  point of failure for `kubectl` and SSH) and replicated storage with automated PVC backups
  are still next up.

## Was it worth it?

Yes. Nobody is mounting an APT against a stack of 2014 Mac minis in a closet, and I'm not
pretending otherwise. The real payoff is that solid defaults change what you're comfortable
running and keep small mistakes from turning into big ones.

Before this pass, deploying an app like `delistd`—no built-in login, personal data in SQLite,
and an unauthenticated headless Chromium sidecar—felt reckless. Now the guardrails already
live in Git: Tailscale tags keep cluster nodes off personal workstations, a wildcard
`TLSStore` keeps internal hostnames out of CT logs, Kyverno enforces baseline pod security
without stalling rolling drains, and `kube-router` boxes DinD runners and apps into the exact
ports they actually need. Every layer also paid for itself in real debugging, from spotting
the Tailscale VLAN bypass to catching a broken Cloudflare ACME cleanup path two months
before renewals would have failed.
