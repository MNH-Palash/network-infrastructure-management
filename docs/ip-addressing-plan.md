# Sample IP Addressing Plan

All ranges below are fictional RFC 1918 private IPv4 examples.

| Segment | Example subnet | Gateway | Purpose |
|---|---|---|---|
| User VLAN 10 | 10.20.10.0/24 | 10.20.10.1 | Staff endpoints |
| Server VLAN 20 | 10.20.20.0/24 | 10.20.20.1 | Internal servers |
| Guest VLAN 30 | 10.20.30.0/24 | 10.20.30.1 | Visitor access |
| Management VLAN 99 | 10.20.99.0/24 | 10.20.99.1 | Device management |

## Allocation guidelines
- Reserve low addresses for gateways and infrastructure.
- Use documented static assignments or reservations for servers and network devices.
- Use DHCP pools for managed client endpoints.
- Keep guest address space separate from internal networks.
- Record ownership and purpose in an approved IP address management system.

A hypothetical DHCP pool for User VLAN 10 could be `10.20.10.50` through `10.20.10.200`, excluding gateway and static infrastructure addresses. Configure subnet mask, gateway, DNS, and lease duration according to policy. Check for overlap with the real address plan before use.
