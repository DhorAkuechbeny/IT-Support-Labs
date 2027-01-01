# P-004 | When does a packet need the router?

[All labs](../README.md) · Cisco Packet Tracer · Topology practice

My September exercise was to sketch a network with two PCs, one switch and one router. I used the layout to trace two different paths from PC A. This redraw shows the design. I don't have a saved Packet Tracer run or packet results for this exercise.

```mermaid
flowchart TD
    R[Router - default gateway] --- S[Switch]
    S --- A[PC A]
    S --- B[PC B]
```

## How I would test the drawing

These are example addresses for a repeat of the exercise.

| Interface | IPv4 address | Default gateway |
| --- | --- | --- |
| Router LAN | `192.0.2.1/24` | Local interface |
| PC A | `192.0.2.10/24` | `192.0.2.1` |
| PC B | `192.0.2.11/24` | `192.0.2.1` |

**Local traffic.** I'd ping PC B from PC A in Simulation mode and watch the ARP exchange followed by ICMP. With both PCs on the same subnet and VLAN, the switch can forward their frames directly. I'd repeat the ping with the router link disconnected to check that prediction.

**Routed traffic.** I'd reconnect the router and add a loopback interface on it at `198.51.100.1/32`. A ping from PC A to that address would require the gateway. I'd check the destination MAC address on the first frame leaving PC A, then compare it with the frame sent to PC B.

I later tested real traffic between two virtual LANs in [my networking project](https://github.com/DhorAkuechbeny/P-012-Networking-Practical-Project).
