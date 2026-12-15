# Progress log

One entry per work session. Facts only: what was done, what broke, what was decided. Design rationale belongs in [docs/decisions](docs/decisions/).

---

## 2026-12-14 — Plan revision and scope reset

Returned to plan v2 as the canonical scope and revised it. Recorded in [docs/architecture/plan.md](docs/architecture/plan.md).

Decisions taken:

- **KVM/QEMU/libvirt** on both hosts, with Terraform provisioning the VMs. VirtualBox and Vagrant are not used. Recorded in [ADR 0001](docs/decisions/0001-kvm-libvirt-over-virtualbox.md).
- **Terraform owns VM lifecycle** (libvirt domains, volumes, networks) and Tailscale policy. Recorded in [ADR 0002](docs/decisions/0002-terraform-for-vm-provisioning.md).
- **Routed VM networking**, not bridged, because a Wi-Fi client interface cannot be bridged. Recorded in [ADR 0003](docs/decisions/0003-routed-vm-networking.md).
- **No calendar.** Dates and week numbers removed from the plan; work is ordered by stage and a stage is complete when the concept is understood and tested, not when a week ends.
- **Security promoted to a thread.** Every stage now has a named security deliverable, and the plan carries a control matrix mapping each control to the test that proves it.

Host B was reinstalled from Omarchy (Arch) to Ubuntu, so both hosts now run the same distribution and Ansible has a single package-management path.

Housekeeping: README rewritten around the policy-and-proof thesis, three decision records added, progress log kept, secret scanning added as a pre-commit hook.

No virtual machine created. Stage 1 remains open. Next: Terraform with the libvirt provider, first VM on Host A.

---

## 2026-11-20 — Day 4: network addressing

Mapped LAN addressing and routing on both hosts.

- Both active Wi-Fi interfaces hold a `/24` address in the same subnet.
- Both hosts report the same default gateway, and both have a connected route for the same prefix.
- Default routes are marked `proto dhcp`, so addresses are DHCP-assigned.
- Host A additionally carries routes for virtual bridge and container networks; two are link-down.
- No configuration was changed.

Conclusion: both hosts are configured for the same LAN. This does not prove they can exchange traffic — Wi-Fi client isolation, host firewall rules, or AP policy could still block it.

Notes: [day-04-network-addressing.md](docs/study-notes/day-04-network-addressing.md)

---

## 2026-11-19 — Day 3: Terraform fundamentals

Terraform basics: providers, resources, state, plan versus apply, and drift. Read-only.

Notes: [day-03-terraform-fundamentals.md](docs/study-notes/day-03-terraform-fundamentals.md)

---

## 2026-11-18 — Day 2: virtualisation

Inspected KVM, QEMU and libvirt on both hosts.

- Host A: QEMU and libvirt packages present except the `qemu-kvm` metapackage; `libvirtd` inactive at check time, but the libvirt sockets were listening and read-only queries succeeded.
- Host B: none of the queried packages, no `virsh`, no matching services or sockets. An APT simulation resolved to 83 new packages; nothing was installed.
- Host A's `default` NAT network is active, persistent and set to autostart.
- Host A has directory storage pools `boot`, `default` and `Downloads`.
- `/dev/kvm` exists and is accessible to the current user on both hosts.

Notes: [day-02-kvm-qemu-libvirt.md](docs/study-notes/day-02-kvm-qemu-libvirt.md)

---

## 2026-11-16 — Day 1: host inventory

Established the physical baseline.

- Both hosts inventoried: CPU, memory, storage, kernel, network.
- Hardware virtualisation present on both: Intel VT-x on Host A, AMD-V on Host B.
- SSH from Host A to Host B verified with public-key authentication.
- Capacity is asymmetric — Host A has 15 GiB RAM and 8 logical CPUs; Host B has 6.7 GiB RAM and 4 CPU cores, with substantially more disk.
- Public inventory redacts addresses, usernames and key material.

Deliverable: [docs/inventory/hosts.md](docs/inventory/hosts.md)
