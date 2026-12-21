# Network Troubleshooting Runbook

1. Define the symptom, affected users/devices, location, and start time.
2. Determine whether the issue affects one endpoint, VLAN, site, or multiple sites.
3. Check physical link, power, cabling, and interface status.
4. Verify endpoint IP address, subnet mask, gateway, and DNS settings.
5. Test connectivity to the local gateway and approved internal destinations.
6. Check DNS resolution separately from IP connectivity.
7. Review VLAN membership, trunk status, routing, firewall policy, and recent changes.
8. Check monitoring, logs, and interface counters.
9. Apply one approved change at a time and verify restoration.
10. Record findings, resolution, and preventive actions.

| Symptom | Areas to investigate |
|---|---|
| No IP address | Link, DHCP scope, relay, VLAN |
| IP works but names fail | DNS reachability, records, resolver settings |
| Local network works, internet fails | Default route, edge device, ISP, firewall |
| One application fails | Destination reachability, ports, proxy, service |
| Intermittent performance | Interface errors, congestion, duplex/speed, wireless interference |

On Windows endpoints, `ipconfig /all`, `ping`, `tracert`, and `nslookup` can gather basic evidence. Use only against authorized systems. Sanitize logs and packet captures before sharing.
