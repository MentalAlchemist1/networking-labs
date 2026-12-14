
# KOTOR — Manaan Two Networks
## Pre-Lab Addressing Plan

### Network Design

Republic: 10.10.10.0/24
Sith: 192.168.50.0/24

Both networks use 255.255.255.0.
Each network supports 254 usable host addresses.

### Address Assignments

| Device | Interface | IP Address | Default Gateway |
|---|---|---|---|
| MANAAN-R1 | Fa0/0 | 10.10.10.1 | N/A |
| MANAAN-R1 | Fa0/1 | 192.168.50.1 | N/A |
| REPUBLIC-PC1 | Fa0 | 10.10.10.11 | 10.10.10.1 |
| REPUBLIC-PC2 | Fa0 | 10.10.10.12 | 10.10.10.1 |
| SITH-PC1 | Fa0 | 192.168.50.11 | 192.168.50.1 |
| SITH-PC2 | Fa0 | 192.168.50.12 | 192.168.50.1 |

### Subnet Calculations

Republic:
- Network: 10.10.10.0
- First host: 10.10.10.1
- Last host: 10.10.10.254
- Broadcast: 10.10.10.255

Sith:
- Network: 192.168.50.0
- First host: 192.168.50.1
- Last host: 192.168.50.254
- Broadcast: 192.168.50.255

### Design Reasoning

The two router interfaces belong to different subnets
because each interface connects a different network.

The .1 address is assigned to each router interface
as the default gateway by design convention.

The switches provide local Layer 2 communication.
The router provides Layer 3 communication between
the two networks.

### Pre-Lab Predictions

Before router configuration:
- Local PC-to-PC communication: SUCCESS
- Cross-network communication: FAILURE

After router configuration:
- Local PC-to-PC communication: SUCCESS
- Gateway communication: SUCCESS
- Cross-network communication: SUCCESS

After optional ACL configuration:
- Local PC-to-PC communication: SUCCESS
- Own gateway communication: SUCCESS
- Cross-network communication: BLOCKED
