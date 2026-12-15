# ADR 0003 — Routed VM networking

- **Status:** Accepted
- **Date:** 2026-12-14
- **Related:** [ADR 0001](0001-kvm-libvirt-over-virtualbox.md) · [Appendix A of the plan](../architecture/plan.md#appendix-a--routed-vm-networking)

## Context

Two hosts, each with a VM, must run one K3s cluster. That requires IP connectivity between the two guests.

Both laptops connect over Wi-Fi. The obvious design — give each VM a bridged adapter on the LAN — does not work conventionally:

- 802.11 carries three MAC addresses. A frame from a guest with a fourth (its own) is dropped by the access point.
- macvtap fails for the same reason, and in bridge mode also blocks guest-to-guest traffic on the same host.
- A USB Ethernet adapter would allow a genuine bridge, but requires hardware.

Two default libvirt NAT networks on separate hosts also do not provide VM-to-VM connectivity, as the v2 plan explicitly noted.

## Decision

Use **routed networking**: each host owns a VM subnet and routes between them. No L2 bridging.

| Host | VM subnet | Gateway |
|---|---|---|
| Host A | 10.10.1.0/24 | 10.10.1.1 |
| Host B | 10.10.2.0/24 | 10.10.2.1 |

- libvirt networks use `<forward mode='route'/>`.
- Each host carries a static route to the other host's VM subnet via its LAN address.
- `net.ipv4.ip_forward=1` on both hosts.
- Forwarding between the subnets is restricted to the ports K3s requires (TCP 6443, TCP 10250, UDP 8472) and everything else is dropped and counted.
- Egress is masqueraded.
- Tailscale remains the **access layer**, not the cluster fabric.

## Rationale

1. **It works over Wi-Fi.** Routing is L3. The access point sees only the hosts' own MAC addresses; nothing unusual crosses the air.
2. **It is the security boundary.** Rather than one flat bridged segment where any guest can reach any port, traffic between subnets is explicitly allowed per port and explicitly dropped otherwise. The firewall rules are a policy in the sense of §6 of the plan — and negative tests prove them.
3. **It teaches the right things.** Static routes, `ip_forward`, `nft` forwarding and masquerading, MTU and VXLAN overhead — these are core infrastructure concepts that a bridged adapter would hide.
4. **It avoids hardware.** No USB Ethernet adapter is required.

## Consequences

- More configuration than a bridge: two routes, forwarding, firewall rules, masquerade. Documented in Appendix A of the plan.
- MTU matters. Flannel VXLAN costs 50 bytes; over a 1500-byte path that is 1450. Wi-Fi may be lower. Verified with `ping -M do -s`, not assumed.
- libvirt's `route` mode adds host routes and firewall rules automatically. On hosts using the nftables backend this can conflict with hand-written rules; one source of truth for firewall state is required and must be checked after every network change.
- If routing proves intractable, the fallback is a USB Ethernet adapter and a true bridge — not VirtualBox.

## Revisit when

A wired connection or USB Ethernet adapter is available and a bridge becomes the simpler choice. The routed design remains valid and is not wasted knowledge.
