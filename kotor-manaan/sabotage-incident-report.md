
# KOTOR Manaan — Sabotage Incident Report

**Date:** December 14, 2026  
**Sabotage:** Administratively disabled router interface  
**Affected Device:** MANAAN-R1  
**Affected Interface:** FastEthernet0/1  
**Fault Introduction:** Self-induced for troubleshooting practice.

## Incident Report

1. **Symptom:** Cross-network communication between the Republic and Sith networks failed.

2. **Observation:** Using `show ip interface brief`, I identified that FastEthernet0/1 was administratively down, preventing communication with the Sith network.

3. **Root Cause:** The `shutdown` command had administratively disabled the router's Sith-facing interface.

4. **Corrective Action:** I entered interface configuration mode for FastEthernet0/1 and executed the `no shutdown` command to restore the interface.

5. **Final Verification:** I verified that both router interfaces returned to an up/up state and confirmed restored cross-network communication through successful ping tests.

## Lessons Learned

- An administratively down interface indicates a configuration issue rather than a physical cabling issue.
- The `no shutdown` command enables a router interface.
- The `show ip interface brief` command is valuable for identifying interface-related problems.
- Troubleshooting should follow a systematic process of identifying, diagnosing, correcting and verifying the fault.

## Additional Observation — Sabotage 1

I initially changed REPUBLIC-PC1's subnet mask from `255.255.255.0` to `255.255.255.248`. Despite the default gateway being outside the resulting /29 subnet, Packet Tracer continued to permit local, gateway and cross-network communication with 0% packet loss. This unexpected simulator behavior prompted me to select Sabotage 3 to demonstrate a reproducible network failure.


## Supporting Evidence

### Router Interface Disabled
![Interface Shutdown](screenshots/10-sabotage-3-router-interface-shutdown.png)

### Failed Cross-Network Communication
![Failed Ping](screenshots/11-sabotage-1-and-3-ping-evidence.png)

### Router Interface Restored
![Interface Restored](screenshots/12-sabotage-3-router-interface-restored.png)

### Successful Cross-Network Communication
![Successful Ping](screenshots/13-sabotage-3-cross-network-ping-restored.png)
