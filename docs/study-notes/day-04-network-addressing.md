# Day 4: Network Addressing

Study journal for LAN addressing, CIDR, gateways, DHCP, DNS, firewall baseline, and host-to-host connectivity. Hostnames and private network addresses are intentionally omitted.

## Learning goal

Map the hosts' LAN addressing and routing, understand the roles of CIDR, gateways, DHCP, DNS, and host firewalls, then test host-to-host connectivity with read-only checks before considering any configuration changes.

## Progress

### Address baseline (2026-11-20)

The learner ran `ip -brief address` on both hosts. Each active Wi-Fi interface had an IPv4 address with a `/24` prefix, so both appear to be in the same IPv4 subnet. The first host also showed virtual bridge and container-network interfaces with addresses in other private ranges; these are separate virtual networks and should not be confused with the LAN interface. The second host showed no such active virtual bridge interfaces in the supplied output.

This is an initial observation only. The `ip route` output has not yet been supplied, so default gateways are not compared. Matching subnet appearance does not prove host-to-host reachability. No network settings were changed.

Follow-up: both hosts report the same default gateway on their active Wi-Fi interface, and both have a connected route for the same `/24` LAN prefix. The default routes were marked `proto dhcp`, indicating the routes were learned through DHCP. The first host also has routes for its virtual/container networks; two are link-down. These route results strengthen the conclusion that both hosts are configured for the same LAN, but do not prove they can exchange traffic. Possible blockers include Wi-Fi client isolation, host firewall rules, VLAN/AP policy, or a peer being offline. No inventory facts were changed because the existing inventory already records SSH connectivity from Host A to Host B; this check adds configuration evidence but does not contradict that record.

### Commands

- `ip -brief address` gives concise interface state and assigned addresses/prefixes. `UP` indicates administrative/link state as reported by the kernel, not successful reachability to another host.
- `ip route` displays IPv4 routes. The `default via` entry identifies the next-hop gateway for destinations without a more specific route. Comparing it helps characterize the LAN path but does not prove the gateway or peer is reachable.

## Concepts

- **Subnet:** A defined portion of an IP network. The prefix length (CIDR notation) marks which bits identify the network and which bits identify an address within that network. Hosts in the same subnet can generally address one another directly, subject to routing and network policy.
- **Router / gateway:** A router forwards IP traffic between networks. A host's **default gateway** is the router it sends traffic to when there is no more specific route for the destination. The gateway does not learn the subnet from the `.0` address; it makes forwarding decisions using its routing information.
- **CIDR `/24` for IPv4:** A `/24` prefix means 24 of the 32 address bits are the network portion and 8 bits are available for addresses within the subnet. Its subnet mask is `255.255.255.0`, or in binary `11111111.11111111.11111111.00000000`. In dotted-decimal terms, the first three octets are fixed for that subnet and the final octet varies.
- **Address count and conventional usable range:** Eight host bits give `2^8 = 256` total addresses. In a conventional IPv4 `/24`, the address with all host bits zero identifies the subnet, and the address with all host bits one is the subnet-directed broadcast address. Excluding those two leaves `2^8 - 2 = 254` usable host addresses. A router/gateway may be assigned one of those usable addresses; it is not the subnet address itself.
- **Example:** `192.168.2.0/24` spans `192.168.2.0` through `192.168.2.255`. The subnet identifier is `192.168.2.0`, the broadcast address is `192.168.2.255`, and the conventional usable host range is `192.168.2.1` through `192.168.2.254`. The separate example `198.162.2.0` would describe a different address range; it was corrected here for consistency.

