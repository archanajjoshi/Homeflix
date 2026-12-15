# Homeflix

A private media streaming service, and a two-laptop infrastructure lab built to demonstrate one idea:

> **Every layer declares a policy, and every layer has a test that proves it holds.**

This repository is the canonical record: the plan, the decisions, the infrastructure as code, the security model, benchmark evidence, and an AI operations agent with an evaluation suite.

The full plan is in **[docs/architecture/plan.md](docs/architecture/plan.md)**.

---

## Status

**Stage 1 of 8 — hosts and virtualisation foundations.**

Both hosts are inventoried and running Ubuntu. The Linux, virtualisation and network baselines are documented. No virtual machine has been provisioned yet; the next deliverable is the first Terraform-managed VM.

Nothing here is presented as finished that is not finished. See [PROGRESS.md](PROGRESS.md) for the running log.

---

## Purpose

Homeflix builds working competence in the areas an infrastructure and security role actually exercises:

- Linux administration and host hardening
- Networking: addressing, routing, NAT, firewall rules, and reachability as a security boundary
- Virtualisation with KVM/QEMU/libvirt
- Infrastructure as code with Terraform, including state, modules and drift
- Configuration management with Ansible, and drift detection
- Kubernetes operations: RBAC, secrets, Pod Security, network policy, failure modes
- Private access with Tailscale: identity, ACLs, MagicDNS
- Observability, performance testing, and honest measurement
- Operating an AI agent against live systems, and evaluating whether it can be trusted
- Security engineering throughout: threat modelling, negative tests, and proving boundaries hold

The application is deliberately small. The system around it is the point.

---

## The idea

Every layer declares a policy, and every layer has a test that proves the policy holds:

| Layer | The policy (declared) | The proof (tested) |
|---|---|---|
| Virtual machine | Terraform: this VM has 2 vCPU and 4 GB | `terraform destroy` and `apply` reproduces it |
| Network reachability | only listed ports route between VM subnets | `nft` rules plus a connectivity test that must fail |
| Tailnet access | ACL: the phone may reach one service | Tailscale ACL `tests` assertions |
| Configuration | Ansible baseline: key-only SSH, no root login | a second run reports zero changes |
| Authorisation | RBAC: this ServiceAccount may only read pods | `kubectl auth can-i` assertions |
| Isolation | NetworkPolicy: the agent cannot reach Postgres | a connection attempt that must fail |
| Application | passwords hashed, sessions HttpOnly | application test suite |
| Runtime | alert when authentication failures spike | a load test that trips the alert |
| AI agent | the agent refuses write operations | evaluation suite with a refusal scorer |

---

## Architecture

```
        phone · laptop · TV
               │
               │  Tailscale — identity, MagicDNS, ACLs
               ▼
   ┌────────────────────── home LAN ─────────────────────┐
   │                                                     │
   │   Host A (Ubuntu)              Host B (Ubuntu)      │
   │   tailscaled  tag:host         tailscaled tag:host  │
   │   ip_forward · nft forward     ip_forward · nft ... │
   │   ┌──────────────────┐         ┌──────────────────┐ │
   │   │ hf-server        │         │ hf-agent         │ │
   │   │ 10.10.1.10       │         │ 10.10.2.10       │ │
   │   │ tailscaled:svc   │         │ tailscaled:svc   │ │
   │   │ K3s server       │         │ K3s agent        │ │
   │   └──────────────────┘         └──────────────────┘ │
   │   10.10.1.0/24                 10.10.2.0/24         │
   └─────────────────────────────────────────────────────┘
```

VM-to-VM traffic is routed and filtered by the hosts. There is no shared L2 segment, and no direct VM-to-VM link. The authoritative diagram, component table and flows are in **[the plan](docs/architecture/plan.md#4-architecture)**.

- **Virtualisation:** KVM/QEMU/libvirt on both hosts — [ADR 0001](docs/decisions/0001-kvm-libvirt-over-virtualbox.md)
- **Provisioning:** Terraform with the libvirt provider — [ADR 0002](docs/decisions/0002-terraform-for-vm-provisioning.md)
- **Networking:** routed subnets over Wi-Fi, not bridged — [ADR 0003](docs/decisions/0003-routed-vm-networking.md)
- **Configuration:** Ansible, run from Host A against both guests
- **Access:** Tailscale only; nothing is published to the LAN or the internet
- **Cluster:** K3s, one server and one agent; two nodes provide no high availability

### Following one request

```
phone
 └─ Tailscale              identity: which device, which tag?
     └─ routed network     reachability: is the port open at all?
         └─ Traefik        TLS, routing
             └─ Service    which pods are eligible?
                 └─ Pod    Pod Security, which ServiceAccount?
                     └─ API    application auth: valid session, valid account?
                         └─ /srv/media (read-only)  can it escape the directory?
                             └─ HTTP Range → bytes
```

At every hop there is a "who is allowed to do this" question and a "what happens if they are not" answer. That chain is the security model.

---

## Stages

No dates. Each stage is an ordering of work and a stopping point; a stage is complete when the concept is understood, the deliverable works, and the security deliverable is tested.

| # | Stage | Exit criterion |
|---|---|---|
| 1 | Hosts and virtualisation foundations | Two Terraform-managed VMs, rebuildable; hardening baseline applied |
| 2 | Terraform depth, state and Tailscale foundation | VMs recreate from a module; ACL assertions pass |
| 3 | Networking, Ansible and storage | One command configures a rebuilt VM; second run reports zero changes; VM-to-VM works and unwanted traffic does not |
| 4 | Kubernetes and K3s | Two nodes Ready; isolation proven by a connection that must fail |
| 5 | HomeFlix MVP and GitOps | Two accounts watch on two devices with separate progress; security tests pass |
| 6 | Performance and observability | Measured 1–5 streams with an honest bottleneck; an alert that fired because you made it fire |
| 7 | AI agent and evaluation | Suite reports pass rate, safety, latency, cost; injection cases pass |
| 8 | CI/CD, security review and portfolio | Someone else could rebuild HomeFlix from the README |

**Non-goals:** high availability · cloud deployment · multi-tenancy · compliance certification · SIEM/IDS/WAF · commercial-scale media. The full list and the backlog are in the plan.

---

## Decisions

- [ADR 0001 — KVM/libvirt over VirtualBox](docs/decisions/0001-kvm-libvirt-over-virtualbox.md)
- [ADR 0002 — Terraform for VM provisioning](docs/decisions/0002-terraform-for-vm-provisioning.md)
- [ADR 0003 — Routed VM networking](docs/decisions/0003-routed-vm-networking.md)

---

## Repository map

```text
.
├── README.md                     this document
├── PROGRESS.md                   running work log
└── docs/
    ├── architecture/
    │   └── plan.md               the full plan — start here
    ├── decisions/                architecture decision records
    ├── inventory/                measured host baseline
    └── study-notes/              learning trail, one entry per session
```

Directories for infrastructure, cluster manifests, application code and the evaluation suite are added when their stage begins. Empty scaffolding is not committed.

---

## Public hygiene

This repository is public. It must not contain private network addresses, hostnames or usernames that identify a real machine; SSH keys, API keys, tokens or kubeconfig files; or media and generated data. Real values live in files ignored by git, with a committed `*.example` counterpart. Host labels are generalised (`Host A`, `Host B`, `hf-server`). A `gitleaks` pre-commit hook enforces the secret rule mechanically.

## License

No license is granted. This is a personal learning project.
