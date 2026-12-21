# Network Design Overview

## Demonstration scenario
A fictional small-office network illustrates common infrastructure components; it is not a record of a real deployment.

## Logical components
- Internet edge router connecting to an ISP.
- Firewall enforcing approved inbound and outbound policy.
- Managed core switch providing VLAN connectivity.
- User network for employee endpoints.
- Server network for internal services.
- Isolated guest network with internet-only access.
- Restricted management network for administration and monitoring.

## Segmentation principles
Separate user, server, guest, and management traffic using VLANs and firewall rules. Permit only required flows between segments. Deny unsolicited inbound traffic by default and document exceptions.

## Resilience and operations
Consider redundant links and power where justified. Maintain secure configuration backups, monitoring, firmware lifecycle records, asset inventory, and tested recovery procedures.

## Design review
1. Are trust boundaries and VLAN purposes documented?
2. Are IP ranges non-overlapping and DHCP scopes aligned?
3. Are DNS forwarders and internal records documented?
4. Are firewall rules tied to a business need and owner?
5. Are management interfaces restricted?
6. Are monitoring and escalation paths defined?
