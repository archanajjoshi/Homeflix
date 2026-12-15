# HomeFlix — one page

Two laptops, one KVM VM each, one K3s cluster. A media streamer for five accounts plus a read-only AI ops agent with an eval suite. Learning project — I want the infrastructure defensible, and I want to hear what's wrong with it now.

## Constraints

- Two laptops, Wi-Fi only, same LAN. 15 GB and 6.7 GB RAM. No shared storage, no third machine.
- A Wi-Fi client interface cannot be bridged (802.11 carries three MAC addresses), so VM-to-VM has to be L3.
- Two nodes, one control plane. No HA, by choice.

## System design

```
     TV · phone · laptop         phone · laptop
              │ LAN                     │ tailnet
              └────────────┬────────────┘
                           ▼
   ┌───────────────────────────────────────────────┐
   │ Host A · Ubuntu                               │
   │  tailscaled Serve · ip_forward · nft DNAT     │
   │  ┌─────────────────────────────────────────┐  │
   │  │ hf-server VM · 10.10.1.10 · K3s server  │  │
   │  │  Traefik → api → Postgres               │  │
   │  │  Prometheus · Grafana · Loki · ai-agent │  │
   │  │  /srv/media (read-only, Host A disk)    │  │
   │  └────────────────────┬────────────────────┘  │
   └───────────────────────┼───────────────────────┘
                           │  routed 10.10.1.0/24 ↔ 10.10.2.0/24
                           │  filtered by both hosts
   ┌───────────────────────┴───────────────────────┐
   │ Host B · Ubuntu                               │
   │  ┌─────────────────────────────────────────┐  │
   │  │ hf-agent VM · 10.10.2.10 · K3s agent    │  │
   │  └─────────────────────────────────────────┘  │
   │  /srv/backups (encrypted dumps)               │
   └───────────────────────────────────────────────┘
```

Paths: LAN → Host A `DNAT :443`; remote → Tailscale → Host A `Serve`; CI → ephemeral tailnet node → `:6443`; backup → encrypted `pg_dump` to Host B. Guests do **not** run Tailscale.

## Tech stack, and what each choice costs

| Layer | Stack | Why it is here | What it costs |
|---|---|---|---|
| Virtualisation | KVM · QEMU · libvirt | kernel-native, and libvirt gives Terraform a real API to drive | you own VM lifecycle; no host-level safety net |
| Provisioning | Terraform + `libvirt` provider | declarative, stateful, drift-aware — the tool the job market runs on | state file to protect; ceremony for two VMs |
| Guest config | Ansible | idempotent, agentless, over SSH | inventory to keep in sync; a second tool for the same boxes |
| Host networking | routed subnets, `ip_forward`, `nft` | a Wi-Fi client interface cannot be bridged | forward rules, MTU care; both hosts sit in the packet path |
| Cluster | K3s | one binary, CNCF-certified, fits in 6.7 GB | default flannel does **not** enforce NetworkPolicy |
| Ingress | Traefik | ships with K3s; middleware as CRDs | inherits Klipper's `0.0.0.0:80/443` default |
| Remote access | Tailscale `Serve` on Host A | WireGuard and device identity without port forwarding | host in the HTTP path; ACLs per host and port, not per service |
| Storage | `local-path` PVCs pinned to Host A | only Host A has the disk | Host A is a single point of failure |
| Data | PostgreSQL | relational, ACID, boring | a stateful workload needing its own restore drill |
| Application | FastAPI · React · FFmpeg/ffprobe | direct play first; metadata from ffprobe | browser codecs are the product ceiling |
| Observability | Prometheus · Grafana · Loki | OSS, pull model, one stack | retention on a ~40 GB disk is undefined; Grafana and Loki are AGPL |
| Agent | DeepSeek API · read-only ServiceAccount | no GPU here; the eval suite is the point | cluster state and log excerpts leave the machine |
| Delivery | GitHub Actions · Argo CD | GitOps, and no long-lived kubeconfig in secrets | ephemeral tailnet node per run; Argo CD to operate |

## Questions

1. Routed networking as above, or £15 on a USB Ethernet adapter and a real bridge?
2. Tailscale terminating at Host A — or run it inside the guests instead?
3. Postgres and media pinned to Host A: acceptable for a homelab, or fix it before building on it?
4. Calico or Cilium now for real NetworkPolicy enforcement, or document the gap?
5. What would you delete entirely?
6. Anything confidently wrong — not a preference, an error?

Deeper version: `docs/architecture/plan.md`.
