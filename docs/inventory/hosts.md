# Homeflix host inventory

Snapshot of the physical hosts from the Day 1–2 baseline. Host labels and private network addresses are generalised. Memory and filesystem figures are observations at the time of capture, not capacity guarantees.

> **Host B was reinstalled from Omarchy (Arch) to Ubuntu after the Day 2 checks.** Any Host B package, service or libvirt finding from that session is historical and must not be quoted as current. See the open checks below.

## Decided architecture

Two physical Ubuntu hosts, each running one VM under KVM/QEMU/libvirt, provisioned by Terraform. The guests form a two-node K3s cluster over **routed** subnets — `10.10.1.0/24` on Host A and `10.10.2.0/24` on Host B — not bridged, because a Wi-Fi client interface cannot be bridged. Tailscale provides private access at two layers: on the hosts for administration, and inside the guests for service access.

The full design is in [the plan](../architecture/plan.md). The rulings are [ADR 0001](../decisions/0001-kvm-libvirt-over-virtualbox.md), [ADR 0002](../decisions/0002-terraform-for-vm-provisioning.md) and [ADR 0003](../decisions/0003-routed-vm-networking.md).

No VM and no cluster exists yet.

## Physical hosts

| Host | Hardware and OS | CPU and virtualisation | Memory at capture | Storage at capture | Network |
|---|---|---|---|---|---|
| Host A | HP ProBook 640 G5; Ubuntu 24.04.5 LTS; x86-64; kernel `7.0.0-42-generic` | Intel Core i5-8365U; 4 cores / 8 logical CPUs; VT-x reported | 15 GiB total; 7.7 GiB available; 4 GiB swap, 3.5 GiB used | 238.5 GB disk; 155 GB available on ext4 root filesystem | Wi-Fi active; same home LAN subnet as Host B |
| Host B | Dell Inspiron 5765; Ubuntu 26.04.1 LTS; x86-64; kernel `7.0.0-43-generic` | AMD A12-9700P; 4 cores / 4 logical CPUs; AMD-V reported | 6.7 GiB total; 3.7 GiB available; 4 GiB swap, unused | 931.5 GB disk; 854 GB available on ext4 root filesystem | Wi-Fi active; same home LAN subnet as Host A |

## Network observations

Both hosts use Wi-Fi on the same home subnet and report the same default gateway. This supports direct host-to-host communication, subject to Wi-Fi client isolation and firewall settings. SSH from Host A to Host B works using an SSH config alias.

The Host A inventory also showed a `virbr0` interface and Docker bridge/veth interfaces. Day 2 confirmed `virbr0` is the active default libvirt NAT network. That network is not used by this design: the cluster uses a routed network instead, so VM-to-VM reachability remains untested and will be established in Stage 3.

## Planning implications and open checks

- **Capacity is asymmetric.** Host B has less RAM and fewer logical CPUs; Host A has more of both. Host B has substantially more disk. Size the cluster for the tighter compute host and reserve resources for each host OS. Host B at 6.7 GiB total is the binding constraint for a 3–4 GB guest.
- **Both hosts now run Ubuntu**, but different releases (24.04.5 and 26.04.1). Decide whether to match releases before automating configuration, and record the choice as a decision.
- Both CPUs report hardware virtualisation support. `/dev/kvm` exists on both, and each user's read/write permission check succeeded. These establish CPU capability and current-user device access; they do not prove a QEMU guest can launch.
- **Host A, Day 2 (valid):** QEMU and libvirt packages installed except the `qemu-kvm` metapackage. `libvirtd` was inactive at check time while the libvirt sockets were listening and read-only queries succeeded. The Terraform provider (v0.9.9) completed a read-only query against libvirt 10.0.
- **Host B, current state: unmeasured.** The Day 2 finding — no QEMU/libvirt packages, no `virsh`, no services, an APT simulation resolving to 83 new packages, and a quoted libvirt 12.0 — was captured before the reinstall. Re-capture package, service and libvirt versions before provisioning a VM there, then repeat the read-only provider plan.
- **Firewall and forwarding are not yet configured.** Routed networking requires `ip_forward`, a static route to the peer's VM subnet, restricted forwarding rules and masquerade on both hosts. None of this is measured or applied yet; see Appendix A of the plan.
- Host A's `default` NAT network is active, persistent and set to autostart. Its private subnet details are intentionally omitted.
- Host A has active directory storage pools `boot`, `default` and `Downloads`, set to autostart. Pool persistence and usable capacity are not confirmed.
- Validate actual host load, usable memory, network stability and VM resource requirements before fixing CPU, RAM and disk allocations.
- A two-node K3s design is the target; this inventory alone does not establish high availability, shared storage or storage resilience.
