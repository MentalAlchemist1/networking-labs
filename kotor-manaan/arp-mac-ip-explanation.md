# KOTOR Manaan — ARP, MAC and IP Analysis

## Simulation Mode Observation

Using Packet Tracer's Simulation Mode, I examined an ICMP echo request traveling from REPUBLIC-PC1 (10.10.10.11) to SITH-PC1 (192.168.50.11) through MANAAN-R1.

### Layer 1 — Physical

The router received the Ethernet frame through FastEthernet0/0 and forwarded it through FastEthernet0/1.

### Layer 2 — Data Link

The router replaced the original Ethernet header with a new header containing the MAC addresses appropriate for the destination network.

| MAC Address | Inbound | Outbound |
|---|---|---|
| Source | 00D0.BCA7.71C5 | 00E0.B02D.9702 |
| Destination | 00E0.B02D.9701 | 0001.43D5.2235 |

### Layer 3 — Network

The source IP address remained 10.10.10.11, and the destination IP address remained 192.168.50.11. The router used its routing table to determine the appropriate outgoing interface.

### Role of ARP

ARP resolves known IPv4 addresses into local MAC addresses. REPUBLIC-PC1 uses its default gateway's MAC address to send traffic outside its subnet, while MANAAN-R1 uses the destination PC's MAC address to deliver the packet on the Sith network.

### Conclusion

Switches forward Ethernet frames within a local network, while routers forward IP packets between networks. The MAC addresses change across the router, but the original source and destination IP addresses remain unchanged in this lab.


## Supporting Evidence

### Layer 2 — Switch Forwarding

![Layer 2 Switching](screenshots/15-switch-layer-2-forwarding.png)

### Layer 3 — Router Forwarding

![Layer 3 Routing](screenshots/16-router-layer-3-routing.png)

