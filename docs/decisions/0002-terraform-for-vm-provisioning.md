# ADR 0002 — Terraform for VM provisioning

- **Status:** Accepted
- **Date:** 2026-12-14
- **Related:** [ADR 0001](0001-kvm-libvirt-over-virtualbox.md)

## Context

With KVM/libvirt [chosen](0001-kvm-libvirt-over-virtualbox.md), something has to define and provision the VMs. The candidates are Terraform with the `dmacvicar/libvirt` provider, or imperative tooling (`virt-install`, shell scripts, Vagrant).

The project's primary objective is infrastructure engineering; Terraform is a core skill to demonstrate. A tool that appears in the repository only to satisfy a checkbox is worse than one used narrowly and correctly.

## Decision

**Terraform owns VM lifecycle**: libvirt domains, volumes, networks, and the state recording them.

Terraform also continues to manage **Tailscale policy** — ACLs, tags, auth keys.

Everything else remains with its own controller: Ansible configures guests, Kubernetes manages workloads, Argo CD delivers applications.

## Rationale

1. **Legitimate ownership.** VM lifecycle is genuinely declarative: a domain, a volume and a network with dependencies between them. Terraform's graph is real here, not decorative.
2. **Drift is meaningful.** A VM changed out-of-band shows up in `terraform plan`. That is a real check and a real learning exercise (Stage 2, Day 13 equivalent).
3. **State is a real lesson.** A Terraform state file holding VM and volume definitions must be protected and backed up — a genuine operational concern, not a toy.
4. **Modules have a purpose.** One reusable VM module instantiated twice (Host A, Host B) with different CPU, memory and subnet is a clean demonstration of parameterised infrastructure.
5. **CI integration.** `terraform fmt`, `validate` and `plan` run cheaply in GitHub Actions; `apply` requires explicit approval.

## Consequences

- Terraform's state becomes a sensitive artefact. It is backed up and, if moved to a remote backend, protected with access controls.
- The provider's limitations (which libvirt transports and resource types it supports) must be documented rather than assumed — v2 flagged this caveat and it remains valid.
- `terraform destroy` is destructive: removing a VM also removes its volume unless configured otherwise. This is deliberate and explicit.
- The `justfile` exposes `tf-plan` as the default path and keeps `tf-apply` and destroy explicit, never `-auto-approve`.

## Revisit when

Never for this project. If a remote state backend is introduced, that is an implementation detail of this decision, not a new one.
