# ADR 0001 — KVM/libvirt over VirtualBox

- **Status:** Accepted
- **Date:** 2026-12-14
- **Related:** [Day 2 study notes](../study-notes/day-02-kvm-qemu-libvirt.md) · [ADR 0002](0002-terraform-for-vm-provisioning.md) · [ADR 0003](0003-routed-vm-networking.md)

## Context

The lab needs two virtual machines, one per physical host, forming a two-node K3s cluster. Provisioning must be reproducible: a machine is destroyed and rebuilt from this repository, not hand-built once and nursed.

Two paths were considered:

**KVM/QEMU/libvirt.** Both hosts report hardware virtualisation support and `/dev/kvm` is accessible to the current user. Host A already has QEMU and libvirt installed with an active default NAT network; a Terraform provider (`dmacvicar/libvirt`) completed a read-only query against its libvirt 10.0. Host B required installing the stack (~83 packages in a Day 2 APT simulation) and has since been reinstalled with Ubuntu.

**VirtualBox with Vagrant.** A desktop virtualisation product. Lower setup friction, but a different stack and a different abstraction.

## Decision

Use **KVM/QEMU/libvirt** on both hosts, managed by **Terraform**, with **routed networking** between the VM subnets.

Vagrant and VirtualBox are not used.

## Rationale

1. **Career relevance.** KVM/QEMU/libvirt is the production Linux virtualisation stack — the foundation of OpenStack, Proxmox and most VPS platforms. `virsh`, `virt-install`, qcow2 volumes, storage pools and libvirt networks are transferable skills; a desktop hypervisor's GUI is not.
2. **It is already the environment.** Day 2 verified `/dev/kvm`, an active libvirt network, storage pools, and a working provider query against Host A. There was no reason to add a second hypervisor.
3. **Terraform gets a real job.** With libvirt, Terraform provisions actual infrastructure — domains, volumes, networks — rather than a thin policy module. That is a better demonstration of infrastructure as code: state, modules, dependency graph and drift all become meaningful.
4. **The bridging objection has an answer.** KVM cannot conventionally bridge a Wi-Fi client interface (802.11 carries three MAC addresses; an AP drops a fourth), and macvtap fails for the same reason. The answer is **routed networking** rather than bridging — see [ADR 0003](0003-routed-vm-networking.md). This removes the only technical argument against KVM.
5. **The original plan specified KVM.** The v2 project plan was built around KVM/libvirt and Terraform. This decision returns to it.

## Consequences

- Terraform's scope expands to VM lifecycle, libvirt networks and volumes; ACL and tag management remain with Terraform as well. See [ADR 0002](0002-terraform-for-vm-provisioning.md).
- Network configuration is routed, not bridged, and requires explicit host routes, forwarding and firewall rules. That is more work than a bridged adapter, and more instructional. See [ADR 0003](0003-routed-vm-networking.md).
- `terraform destroy` removes a VM and its volume; state must be protected and backed up.
- Host B must have the KVM/libvirt stack installed before it can host a VM.
- If routed networking proves intractable, the fallback is a USB Ethernet adapter enabling a true bridge — not a return to VirtualBox.

## Revisit when

Never for this project's lifetime, unless the lab moves to hardware with wired networking where a bridge is trivial. The KVM path is the destination.
