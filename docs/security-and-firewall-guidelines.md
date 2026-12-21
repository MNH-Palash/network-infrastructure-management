# Network Security and Firewall Guidelines

## Design principles
- Apply least privilege between defined sources and destinations.
- Deny unsolicited inbound connections by default.
- Separate user, server, guest, and management networks.
- Restrict management interfaces to approved administration paths.
- Use secure management protocols and strong authentication.
- Log security-relevant events and protect log access.
- Review rules periodically and remove expired exceptions through change control.

Each rule should document business purpose, source, destination, service/port, direction, owner, approver, creation date, and review/expiry date.

## Review questions
1. Is the rule still required?
2. Are source and destination scopes as narrow as practical?
3. Is the service/port correct and documented?
4. Is logging appropriate?
5. Is there an owner and expiry/review date?
6. Has the change been tested and approved?

The sample matrix in `configs/sample-firewall-policy.csv` is illustrative only, not a recommendation to open these flows in a real network.
