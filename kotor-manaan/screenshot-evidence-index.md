# KOTOR Manaan — Screenshot Evidence Index

This index covers all 16 screenshots. Screenshots 01–13 retain their assigned PNG filenames from the renamed archive; screenshots 14–16 use the updated PNG filenames. Names follow homework checkpoints; the original file mapping is below. Place this index next to the `screenshots` folder in `kotor-manaan`.

## Evidence mapping

| Renamed screenshot | Original filename | What it demonstrates |
|---|---|---|
| [01-physical-wiring-closet.png](screenshots/01-physical-wiring-closet.png) | `physical-mode-wiring-closet.png` | Physical rack: MANAAN-R1, both switches, straight-through cabling and green indicators. |
| [02-physical-pc-cabling.png](screenshots/02-physical-pc-cabling.png) | `physical-mode-pcs.png` | Physical office view: four named PCs and green connections to the wiring closet. |
| [03-checkpoint-a-republic-local-pass-remote-fail.png](screenshots/03-checkpoint-a-republic-local-pass-remote-fail.png) | `REPPC1-cross-network-ping-success-failure.png` | Republic PC1 to PC2: 0% loss; to Sith PC1: 100% loss before routing. |
| [04-checkpoint-a-sith-local-pass.png](screenshots/04-checkpoint-a-sith-local-pass.png) | `SITHPC1-cross-network-ping-success.png` | Sith PC1 to Sith PC2 (192.168.50.12): 0% loss; local, not cross-network. |
| [05-router-interface-and-routing-verification.png](screenshots/05-router-interface-and-routing-verification.png) | `verification-commands.png` | Both router interfaces up/up; both /24 connected routes shown; IOS configuration commands visible. |
| [06-checkpoint-b-republic-gateway-pass.png](screenshots/06-checkpoint-b-republic-gateway-pass.png) | `rep-pc1-gateway-ping.png` | Republic PC1 to 10.10.10.1: 0% loss; earlier Checkpoint A output also visible. |
| [07-checkpoint-b-sith-gateway-pass.png](screenshots/07-checkpoint-b-sith-gateway-pass.png) | `sith-pc1-gateway-ping.png` | Sith PC1 to 192.168.50.1: 0% loss after correcting a mistyped address. |
| [08-checkpoint-c-republic-pings-and-traceroute.png](screenshots/08-checkpoint-c-republic-pings-and-traceroute.png) | `rep-pings-traceroutes.png` | Republic PC1 reaches both Sith PCs; repeated ping to PC2 has 0% loss; traceroute reaches Sith PC1 via 10.10.10.1. |
| [09-checkpoint-c-sith-pings-and-traceroute.png](screenshots/09-checkpoint-c-sith-pings-and-traceroute.png) | `sith-pings-traceroutes.png` | Sith PC1 reaches both Republic PCs; repeated ping to PC2 has 0% loss; traceroute reaches Republic PC1 via 192.168.50.1. |
| [10-sabotage-3-router-interface-shutdown.png](screenshots/10-sabotage-3-router-interface-shutdown.png) | `manaan-pc1-failedping-sabotage.png` | MANAAN-R1 Fa0/1 administratively down/down following shutdown; Fa0/0 remains up/up. |
| [11-sabotage-1-and-3-ping-evidence.png](screenshots/11-sabotage-1-and-3-ping-evidence.png) | `rep-pc1-failedping-sabotage.png` | Earlier /29 ipconfig and successful pings (Sabotage 1); latest remote ping shows 100% loss and gateway unreachable messages (Sabotage 3). |
| [12-sabotage-3-router-interface-restored.png](screenshots/12-sabotage-3-router-interface-restored.png) | `manaan-pc1-failedping-sabotage-restored.png` | no shutdown restores Fa0/1; both router ports up/up. |
| [13-sabotage-3-cross-network-ping-restored.png](screenshots/13-sabotage-3-cross-network-ping-restored.png) | `rep-pc1-failedping-sabotage-restored.png` | Remote ping shows 100% loss during fault, then 25% loss on first retest, then 0% loss on repeat after repair. |
| [14-logical-network-topology.png](screenshots/14-logical-network-topology.png) | `Screenshot 2026-12-14 at 12.25.30 PM.webp` | Complete logical topology: one Cisco 2811 router, two 2950-24 switches, four PCs, six links and green link indicators. |
| [15-switch-layer-2-forwarding.png](screenshots/15-switch-layer-2-forwarding.png) | `Screenshot 2026-12-14 at 12.37.00 PM.webp` | CORUSCANT-SW1 forwards a frame from Fa0/1 to Fa0/2 with unchanged source and destination MAC addresses; Layer 3 is inactive for this forwarding event. |
| [16-router-layer-3-routing.png](screenshots/16-router-layer-3-routing.png) | `Screenshot 2026-12-14 at 12.47.19 PM.webp` | MANAAN-R1 forwards an ICMP echo request from 10.10.10.11 to 192.168.50.11 through Fa0/0 to Fa0/1. The IP addresses remain unchanged while the Ethernet source and destination MAC addresses change. |

## Embedded evidence

### 01-physical-wiring-closet

Physical rack: MANAAN-R1, both switches, straight-through cabling and green indicators.

![Physical rack: MANAAN-R1, both switches, straight-through cabling and green indicators.](screenshots/01-physical-wiring-closet.png)

### 02-physical-pc-cabling

Physical office view: four named PCs and green connections to the wiring closet.

![Physical office view: four named PCs and green connections to the wiring closet.](screenshots/02-physical-pc-cabling.png)

### 03-checkpoint-a-republic-local-pass-remote-fail

Republic PC1 to PC2: 0% loss; to Sith PC1: 100% loss before routing.

![Republic PC1 to PC2: 0% loss; to Sith PC1: 100% loss before routing.](screenshots/03-checkpoint-a-republic-local-pass-remote-fail.png)

### 04-checkpoint-a-sith-local-pass

Sith PC1 to Sith PC2 (192.168.50.12): 0% loss; local, not cross-network.

![Sith PC1 to Sith PC2 (192.168.50.12): 0% loss; local, not cross-network.](screenshots/04-checkpoint-a-sith-local-pass.png)

### 05-router-interface-and-routing-verification

Both router interfaces up/up; both /24 connected routes shown; IOS configuration commands visible.

![Both router interfaces up/up; both /24 connected routes shown; IOS configuration commands visible.](screenshots/05-router-interface-and-routing-verification.png)

### 06-checkpoint-b-republic-gateway-pass

Republic PC1 to 10.10.10.1: 0% loss; earlier Checkpoint A output also visible.

![Republic PC1 to 10.10.10.1: 0% loss; earlier Checkpoint A output also visible.](screenshots/06-checkpoint-b-republic-gateway-pass.png)

### 07-checkpoint-b-sith-gateway-pass

Sith PC1 to 192.168.50.1: 0% loss after correcting a mistyped address.

![Sith PC1 to 192.168.50.1: 0% loss after correcting a mistyped address.](screenshots/07-checkpoint-b-sith-gateway-pass.png)

### 08-checkpoint-c-republic-pings-and-traceroute

Republic PC1 reaches both Sith PCs; repeated ping to PC2 has 0% loss; traceroute reaches Sith PC1 via 10.10.10.1.

![Republic PC1 reaches both Sith PCs; repeated ping to PC2 has 0% loss; traceroute reaches Sith PC1 via 10.10.10.1.](screenshots/08-checkpoint-c-republic-pings-and-traceroute.png)

### 09-checkpoint-c-sith-pings-and-traceroute

Sith PC1 reaches both Republic PCs; repeated ping to PC2 has 0% loss; traceroute reaches Republic PC1 via 192.168.50.1.

![Sith PC1 reaches both Republic PCs; repeated ping to PC2 has 0% loss; traceroute reaches Republic PC1 via 192.168.50.1.](screenshots/09-checkpoint-c-sith-pings-and-traceroute.png)

### 10-sabotage-3-router-interface-shutdown

MANAAN-R1 Fa0/1 administratively down/down following shutdown; Fa0/0 remains up/up.

![MANAAN-R1 Fa0/1 administratively down/down following shutdown; Fa0/0 remains up/up.](screenshots/10-sabotage-3-router-interface-shutdown.png)

### 11-sabotage-1-and-3-ping-evidence

Earlier /29 ipconfig and successful pings (Sabotage 1); latest remote ping shows 100% loss and gateway unreachable messages (Sabotage 3).

![Earlier /29 ipconfig and successful pings (Sabotage 1); latest remote ping shows 100% loss and gateway unreachable messages (Sabotage 3).](screenshots/11-sabotage-1-and-3-ping-evidence.png)

### 12-sabotage-3-router-interface-restored

no shutdown restores Fa0/1; both router ports up/up.

![no shutdown restores Fa0/1; both router ports up/up.](screenshots/12-sabotage-3-router-interface-restored.png)

### 13-sabotage-3-cross-network-ping-restored

Remote ping shows 100% loss during fault, then 25% loss on first retest, then 0% loss on repeat after repair.

![Remote ping shows 100% loss during fault, then 25% loss on first retest, then 0% loss on repeat after repair.](screenshots/13-sabotage-3-cross-network-ping-restored.png)

### 14-logical-network-topology

Complete logical topology: one Cisco 2811 router, two 2950-24 switches, four PCs, six links and green link indicators.

![Complete logical topology: one Cisco 2811 router, two 2950-24 switches, four PCs, six links and green link indicators.](screenshots/14-logical-network-topology.png)

### 15-switch-layer-2-forwarding

CORUSCANT-SW1 forwards a frame from Fa0/1 to Fa0/2 with unchanged source and destination MAC addresses; Layer 3 is inactive for this forwarding event.

![CORUSCANT-SW1 forwards a frame from Fa0/1 to Fa0/2 with unchanged source and destination MAC addresses; Layer 3 is inactive for this forwarding event.](screenshots/15-switch-layer-2-forwarding.png)

### 16-router-layer-3-routing

MANAAN-R1 forwards an ICMP echo request from 10.10.10.11 to 192.168.50.11 through Fa0/0 to Fa0/1. The IP addresses remain unchanged while the Ethernet source and destination MAC addresses change.

![MANAAN-R1 forwards an ICMP echo request from 10.10.10.11 to 192.168.50.11 through Fa0/0 to Fa0/1. The IP addresses remain unchanged while the Ethernet source and destination MAC addresses change.](screenshots/16-router-layer-3-routing.png)


## Bonus Mission — The Treaty of Manaan

### 17 — Extended ACL Configuration

Demonstrates the creation and inbound application of
the REPUBLIC_BORDER and SITH_BORDER access control lists.

![ACL Configuration](screenshots/17-bonus-treaty-of-manaan.webp)

### 18 — Republic Security Verification

![Republic ACL Verification](screenshots/18-acl-republic-verification.png)

### 19 — Sith Security Verification

![Sith ACL Verification](screenshots/19-acl-sith-verification.png)


## Final Verification Notes

- The logical topology contains all seven required devices and six operational Ethernet connections.
- Local, gateway and cross-network connectivity were successfully verified.
- Both router interfaces were configured, enabled and verified as operational.
- Simulation Mode demonstrated Layer 2 switching, Layer 3 routing, MAC address rewriting and IP address preservation.
- ARP functionality is explained in the accompanying analysis document, although the screenshots do not directly capture an ARP exchange.
- The sabotage exercise successfully demonstrated network failure, fault diagnosis, corrective action and restored connectivity.
- All 16 screenshots are retained as supporting technical evidence.
- The optional ACL security mission is not included in this core lab submission.

**Bonus Security Mission**
- All 19 screenshots are retained as supporting evidence.
- The optional Treaty of Manaan security mission was
  successfully configured and verified.
- Extended ACLs prevent inter-network communication
  while preserving local and default gateway access.

**Core Lab Status: COMPLETE**

**Bonus Security Mission: COMPLETE**
