# KOTOR Manaan — The Treaty of Manaan

## Optional Security Mission

**Objective:** Prevent direct IP communication between the Republic and Sith networks while preserving local network communication and access to their respective default gateways.

## Security Architecture

The original Manaan network allowed unrestricted routing between two directly connected IPv4 subnets. Extended Access Control Lists (ACLs) were introduced to enforce a security boundary between them.

| Network | Subnet | Router Interface |
|---|---|---|
| Republic | 10.10.10.0/24 | FastEthernet0/0 |
| Sith | 192.168.50.0/24 | FastEthernet0/1 |

## ACL Configuration

```cisco
ip access-list extended REPUBLIC_BORDER
 deny ip 10.10.10.0 0.0.0.255 192.168.50.0 0.0.0.255
 permit ip any any

ip access-list extended SITH_BORDER
 deny ip 192.168.50.0 0.0.0.255 10.10.10.0 0.0.0.255
 permit ip any any

interface FastEthernet0/0
 ip access-group REPUBLIC_BORDER in

interface FastEthernet0/1
 ip access-group SITH_BORDER in
```

## Configuration Explanation

- **Extended ACL:** Evaluates traffic using source and destination IP addresses and protocols.
- **Deny IP:** Prevents IP communication between the specified networks.
- **Wildcard mask:** The value 0.0.0.255 matches the host portion of each /24 network.
- **Permit IP any any:** Allows other IP traffic and prevents the implicit deny from blocking unrelated communication.
- **Inbound direction:** Evaluates packets as they enter their respective router interfaces.

## Checkpoint D — Verification

| Source | Destination | Expected | Actual |
|---|---|---|---|
| Republic PC1 | Republic PC2 | PASS | Pending |
| Republic PC1 | Republic gateway | PASS | Pending |
| Republic PC1 | Sith PC1 | BLOCKED | Pending |
| Sith PC1 | Sith PC2 | PASS | Pending |
| Sith PC1 | Sith gateway | PASS | Pending |
| Sith PC1 | Republic PC1 | BLOCKED | Pending |

## Lessons Learned

Network segmentation and network security are not the same thing. Separate subnets establish network boundaries, but routers can forward traffic across those boundaries unless a security policy restricts it.

Extended ACLs provide a mechanism for controlling which traffic is allowed to cross those boundaries.

## Commercial and Industrial Application

This concept is directly applicable to IT/OT network security. Similar traffic-control principles can help restrict communication between corporate networks, building automation systems, HVAC controllers and industrial control systems.

Production OT environments require additional controls, including appropriately designed industrial firewalls, secure remote access and defense-in-depth architecture.

## Supporting Evidence

### ACL Configuration and Interface Verification

![Extended ACL Configuration](screenshots/17-bonus-treaty-of-manaan.webp)

### Republic Security Verification

![Republic ACL Verification](screenshots/18-acl-republic-verification.png)

### Sith Security Verification

![Sith ACL Verification](screenshots/19-acl-sith-verification.png)

## Packet Tracer File

[KOTOR-MANAAN-TREATY-ACL.pkt](KOTOR-MANAAN-TREATY-ACL.pkt)

The original unrestricted routing configuration is preserved separately for comparison.