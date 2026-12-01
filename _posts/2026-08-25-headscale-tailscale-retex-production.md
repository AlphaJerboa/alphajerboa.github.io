---
layout: post
title: "Headscale/Tailscale in production: lessons learned"
date: 2026-08-25 07:10:00 +0000
categories: [networking, security]
tags: [tailscale,headscale,security]
author: alphajerboa
license: "CC BY 4.0"
license_url: "https://creativecommons.org/licenses/by/4.0/"
excerpt: "Running a self-hosted Headscale control plane for a whole fleet: architecture, IaC enrollment, and the CGNAT / DNS / dual-NIC pitfalls met after months in production."
---

> **TL;DR** — Headscale as a self-hosted control plane for a Tailscale mesh covering a whole fleet: cloud servers, remote users (in a remote-first setup with no office to connect), and a classic private network (VPC) reached through a subnet router. Everything is provisioned as code (cloud-init + OpenTofu/Ansible). After several months in production the result is very positive: stable, ACLs easy to maintain, low cost of ownership. Four operational points deserve attention before rolling it out widely: CGNAT, client/server versions, internal DNS and dual-NIC instances.

---

## Why Headscale rather than a classic VPN

- **Replace a central VPN concentrator.** A classic IPsec/OpenVPN setup is a single point of failure, and its network ACLs grow linearly with the number of flows. Tailscale's mesh model moves filtering to each node, driven by one central declarative policy.
- **Keep the control plane in-house.** Headscale is an open-source implementation of the Tailscale coordination server: WireGuard key distribution, NAT traversal coordination and ACL policy — without depending on a SaaS for the control plane. Only encrypted application traffic flows between peers (or through a DERP relay as a last resort).
- **Cover the whole fleet, with no physical site.** When there is no office or private datacenter to connect, all servers and all users join the same mesh. Headscale then becomes *the* network control plane, not one component among others.
- **Reach a classic private network.** Private ranges (VPC or similar) where an agent cannot be installed on every node are exposed to the mesh through a subnet router instead of one agent per machine.
- **Better performance with WireGuard and a one-to-one mesh.** WireGuard (in-kernel, ChaCha20-Poly1305) delivers noticeably better throughput and latency than OpenVPN (user space, TLS overhead) for the same CPU. The mesh amplifies the gain: in hub-and-spoke every flow crosses the concentrator and is capped by its bandwidth, whereas in a mesh each pair of nodes talks directly, so a flow between two cloud instances can use their own bandwidth instead of a shared central link.

---

## Architecture overview

```
                           CLOUD PROVIDER
                    +-----------------------+
                    |   headscale server    |
                    |  (control plane only) |
                    +-----------+-----------+
                                |
                 (coordination only, no application traffic)
                                |
        +-----------------------+------------------------+
        |                       |                        |
+---------------+       +---------------+        +------------------+
| Instances with|       | Remote users  |        | Subnet router    |
| public IP (SG:|       | (5G / fibre)  |        | (gateway to the  |
| inout_tailscale)      |               |        | private network) |
+-------+-------+       +---------------+        +--------+---------+
        |                                                  |
   direct traffic                                  advertise-routes
   peer-to-peer                                    to the private network
   (WireGuard UDP)                                         |
                                                  +-----------+-----------+
                                                  |  private network/VPC  |
                                                  | (databases, k8s, ...) |
                                                  +-----------------------+
```

**Key points**

- No office or physical site: the whole fleet (servers and users) is attached to the same mesh; Headscale is the single network control plane.
- The Headscale server **only** sees coordination traffic; application flows are peer-to-peer over WireGuard, except when NAT traversal fails and a DERP relay is used.
- Each cloud instance has a dedicated public IP (IPv6 preferred when available) and a single security group, `inout_tailscale`, covering WireGuard UDP, outbound access to the Headscale API and a restricted inbound access (ICMP, management and external attack-surface monitoring sources).
- The subnet router is the only node advertising routes (`--advertise-routes`) to the private ranges, so no agent is needed on every machine of the classic network.

---

## Prerequisites

> **Note:** Headscale has its own release cycle, separate from Tailscale's. Check the client compatibility notes before any major upgrade — a client that is too recent may negotiate features the Headscale control plane does not understand yet.

---

## Tutorial: deploying the Headscale server

### 1. Isolate the control plane in its own security group

The Headscale server only needs HTTPS (API/registration) and, if the embedded DERP server is enabled, its STUN port. Do not mix it with the `inout_tailscale` security group of the mesh nodes: that one is meant for peer traffic, not for the coordination API.

```
# example rules for the control plane security group
ingress: tcp/443 from 0.0.0.0/0   # Headscale API (registration, auth)
ingress: udp/3478 from 0.0.0.0/0  # STUN, if the embedded DERP server is enabled
egress:  tcp/443                  # can be restricted to the DERP servers in use
```

### 2. Install and expose Headscale

Pin the version and verify the package before installing it:

```
HEADSCALE_VERSION=0.26.1   # pick the release you validated
BASE=https://github.com/juanfont/headscale/releases/download/v${HEADSCALE_VERSION}
curl -fsSLO "${BASE}/headscale_${HEADSCALE_VERSION}_linux_amd64.deb"
curl -fsSLO "${BASE}/checksums.txt"
sha256sum --ignore-missing -c checksums.txt
dpkg -i "headscale_${HEADSCALE_VERSION}_linux_amd64.deb"
systemctl enable --now headscale
```

> Note: put a TLS reverse proxy (nginx, Caddy) in front of the Headscale API rather than exposing its own TLS directly — it simplifies certificate rotation and lets you rate-limit the registration endpoint.

The registration endpoint is public, so it is scanned continuously. A fail2ban jail on the reverse proxy logs automatically bans sources that generate repeated 400/401/404 errors:

```
# /etc/fail2ban/filter.d/headscale-scan.conf
[Definition]
failregex = ^<HOST> .* "(GET|POST) .*" (400|401|404) \d+
ignoreregex =
```

```
# /etc/fail2ban/jail.d/headscale-scan.conf
[headscale-scan]
enabled  = true
port     = http,https
filter   = headscale-scan
logpath  = /var/log/nginx/headscale-access.log
maxretry = 5
findtime = 600
bantime  = 3600
```

```
systemctl enable --now fail2ban
fail2ban-client status headscale-scan
```

**Critical:** filter on the reverse proxy log, not on Headscale's own log — the reverse proxy sees the real client address, whereas Headscale would only see the proxy's IP.

### 3. Declare the ACL tags and the policy

The Headscale policy is a HuJSON file (JSON with comments). Users are referenced as `name@` in recent versions; check the policy documentation of the version you run.

```json
{
  "tagOwners": {
    "tag:cloud-instance": ["admin@"],
    "tag:subnet-router":  ["admin@"]
  },
  "acls": [
    // instances may reach the private ranges advertised by the subnet router
    { "action": "accept", "src": ["tag:cloud-instance"], "dst": ["10.20.0.0/16:*", "10.30.0.0/16:*"] }
  ]
}
```

Note that a destination such as `tag:subnet-router:*` only allows traffic to the router itself; to reach the networks behind it, the ACL must target the advertised ranges.

**Critical:** without an explicit policy, Headscale allows all traffic between registered peers — acceptable for a proof of concept, never in production. Define the policy *before* registering the first real node.

---

## Tutorial: enrolling cloud servers (IaC)

### 4. Define the `inout_tailscale` security group

> Note: the syntax below is a generic pseudo-notation describing the intent of each rule. Every provider has its own security group format; only the list of flows (protocol, port, direction, source/destination) matters.

Rule set applied to every instance of the mesh:

```
[group inout_tailscale]
OUT ACCEPT -dest headscale -p tcp -dport 443
OUT ACCEPT -dest headscaleIP6 -p tcp -dport 443
OUT ACCEPT -p udp -dport 41641
OUT ACCEPT -p udp -sport 41641
IN  ACCEPT -p udp -dport 41641
OUT ACCEPT -p udp -dport 3478 # STUN
```

- `OUT ... -dest headscale -p tcp -dport 443` (and its IPv6 variant): outbound traffic to the Headscale API through its reverse proxy.
- `OUT/IN ... -p udp -dport/-sport 41641`: Tailscale's WireGuard data port, open in both directions to allow UDP hole punching between peers.
- `OUT ... -p udp -dport 3478`: STUN, needed to discover the public mapping before a direct peer-to-peer connection is set up.

> Note: there is no generic `OUT ACCEPT` rule — outbound traffic outside the mesh is not covered by `inout_tailscale` and must be handled by a separate security group or an exit node, never added ad hoc to this group (see next step).

### 5. Handle outbound traffic outside the mesh

`inout_tailscale` deliberately covers only mesh flows (WireGuard, Headscale API, monitoring). Outbound traffic outside the mesh must be handled separately, with one of these options — chosen explicitly rather than by default:

- **Direct WAN egress**: acceptable for instances with a public IP whose outbound needs are known and limited (OS updates, package repositories) — each flow is an explicit rule of a dedicated security group, never an `ACCEPT ALL`.
- **Squid web proxy**: centralises and logs HTTP/HTTPS egress with a domain allowlist — useful for instances without a public IP, or to improve the auditability of outbound flows.
- **Mesh exit node**: a dedicated Tailscale node (`tailscale up --advertise-exit-node`) acts as a common WAN exit, with a single filtering policy applied on the exit node rather than on every instance.

A setup that works well: internal package mirrors and container registry (no WAN access needed for updates or image pulls), and a web proxy only for the few remaining flows, such as fetching CVE feeds.

**Critical:** whichever option is chosen, decide it *before* the instance goes to production — undecided egress almost always ends up as an `ACCEPT ALL` rule added in a hurry to unblock a deployment.

### 6. cloud-init for automatic enrollment

Each instance joins the mesh during provisioning, with no manual post-boot step:

```
runcmd:
  - curl -fsSL https://tailscale.com/install.sh | sh
  - >-
    tailscale up
    --login-server=${headscale_endpoint}
    --authkey=${auth_key}
    --hostname=${hostname}
    --advertise-tags=${acl_tags}
    --accept-routes
    --accept-dns
```

`${auth_key}` must be a pre-auth key generated per instance (for example with OpenTofu and a Headscale provider calling the Headscale API), never a static key shared by several machines: a leaked key must expose a single node, revocable on its own. Prefer single-use keys with a short expiry.

> Note: `--accept-routes` is required for the instance to use the routes advertised by the subnet router; `--accept-dns` delegates resolution to the internal DNS pushed by Headscale (see step 8). In production, install a pinned client version from the package repository rather than the latest one (see *Points of attention*).

### 7. Deploy the subnet router to the private network

```
tailscale up \
  --login-server=${headscale_endpoint} \
  --authkey=${auth_key} \
  --advertise-tags=tag:subnet-router \
  --advertise-routes=10.20.0.0/16,10.30.0.0/16
```

Then approve the routes on the server (they are not active until approved):

```
# Headscale >= 0.26
headscale nodes list-routes
headscale nodes approve-routes --identifier <node-id> --routes 10.20.0.0/16,10.30.0.0/16

# older versions
headscale routes enable -r <route-id>
```

**Critical:** the subnet router is a single point of failure for all traffic to the private network. Deploy a second router advertising the same ranges: Headscale fails over to it when the primary goes offline (high availability, not load balancing).

### 8. Internal DNS for the mesh

```
dns:
  magic_dns: true
  base_domain: internal.example.com
  nameservers:
    global: ["10.20.0.53"]
  extra_records:
    - name: "headscale.internal.example.com"
      type: "A"
      value: "203.0.113.10"
```

> **Important:** always add a static record (`extra_records`) pointing to the public IP of the Headscale server itself. Without it, a client that loses its internal resolution (for instance when the mesh resolver restarts) can no longer reach Headscale to restore its connection — a classic circular dependency that leaves the node stuck until someone intervenes.

---

## Tutorial: enrolling remote users

### 9. Desktop client enrollment

```
tailscale up --login-server=${headscale_endpoint} --hostname=laptop-jdoe
```

The user validates the enrollment through the returned authentication link (or OIDC if configured); the WireGuard key is generated on the device.

### 10. ISPs behind CGNAT

**Critical:** some mobile and fibre ISPs put their subscribers behind carrier-grade NAT, which can prevent direct UDP hole punching. The client then falls back to a DERP relay, with higher latency and lower throughput.

```
# diagnose: NAT type, DERP latency, direct vs relayed path
tailscale netcheck
tailscale ping <peer-hostname>
```

> Note: hosting your own DERP relay with the same cloud provider as the Headscale server reduces latency for clients stuck behind CGNAT, instead of relying on Tailscale's public DERP servers.

> Note: CGNAT is a response to IPv4 exhaustion, and most ISPs that use it also offer native IPv6 without NAT. Exposing the Headscale server (and the DERP relay) over IPv6 lets these clients establish direct peer-to-peer connections again, without waiting for any change on the ISP side.

---

## Points of attention in production

- **CGNAT on consumer ISPs.** See step 10 for the problem and the two workarounds (self-hosted DERP, IPv6).
- **Control the client/server version cycle.** Tailscale clients often update automatically through the OS package manager, faster than you validate new Headscale releases. Pinning the client version in the IaC keeps the upgrade schedule under your control.
- **Dual-NIC clients.** On a node with both a public and a private interface, tailscaled also discovers peer endpoints on the private network and may try to use them, so mesh traffic takes the wrong path. The fix that worked: forbid tailscaled's own sockets from talking to the private ranges with systemd's `IPAddressDeny=`. WireGuard traffic then always goes through the public interface; the restriction applies to the service's sockets, not to the traffic the node routes through the mesh.

  ```
  # /etc/systemd/system/tailscaled.service.d/ip-address-deny.conf
  [Service]
  IPAddressDeny=10.20.0.0/16 10.30.0.0/16
  ```

  ```
  systemctl daemon-reload && systemctl restart tailscaled
  ```

  `IPAddressDeny=` relies on cgroup v2 and eBPF, available on current distributions; deploy the drop-in from your IaC along with the client.
- **Filter direct outbound traffic.** `inout_tailscale` only covers mesh traffic (see step 5): decide between direct egress, Squid or an exit node during initial provisioning, not as a fix once the instance is in production.

---

## Security considerations

- **Per-instance, single-use pre-auth keys.** Each instance gets its own key, never shared, revocable independently if compromised; use ephemeral nodes for short-lived workloads.
- **ACLs based on tags, not IPs.** Rules use `tag:cloud-instance` / `tag:subnet-router` rather than mesh IPs that change when instances are redeployed.
- **Keys and expiry.** WireGuard session keys are rotated automatically by the protocol; the lever you control is the *node key expiry* (force periodic re-authentication of user devices) and `ephemeral_node_inactivity_timeout`, which defines how quickly offline ephemeral nodes are purged.
- **TLS on the Headscale API, plus fail2ban.** The registration endpoint must never be exposed in clear text, even internally — it is the door to enrolling a new node in the mesh. fail2ban on the reverse proxy logs (step 2) bans sources that scan it.
- **Strict isolation of `inout_tailscale`.** Only the rules the mesh needs (WireGuard UDP, outbound to the Headscale API, ICMP/monitoring, named management sources); no generic outbound rule — any additional WAN exposure goes through a dedicated security group or exit node.
- **Audit route approvals.** Every route approval must be traced (who, when, which range): it is the only door to the non-mesh legacy network.

---

## Comparison: Headscale vs Tailscale SaaS vs classic VPN (IPsec/OpenVPN)

| Criterion                    | Classic VPN (IPsec/OpenVPN) | Tailscale SaaS | Headscale (self-hosted) |
| ---------------------------- | --------------------------- | -------------- | ----------------------- |
| Control plane ownership      | Full (self-hosted)          | None (third-party SaaS) | **Full (self-hosted)** |
| Network model                | Hub-and-spoke               | Mesh           | **Mesh** |
| ACL management               | Manual, per flow            | Declarative, central | **Declarative, central** |
| Recurring cost               | Infrastructure only         | Per-user subscription | **Infrastructure only** |
| Official support             | Depends on vendor           | **Yes (SLA)**  | Community |
| Maintenance effort           | High (static firewall rules) | **Low**       | Medium (server upgrades to follow) |
| Classic private network      | Native                      | Via subnet router | **Via subnet router** |

---

## References

- [Headscale — official documentation](https://headscale.net/)
- [Headscale — GitHub repository and releases](https://github.com/juanfont/headscale)
- [Tailscale — client documentation](https://tailscale.com/kb/)
- [Tailscale — release notes](https://tailscale.com/changelog)
- [Tailscale ACL syntax reference](https://tailscale.com/kb/1018/acls)
