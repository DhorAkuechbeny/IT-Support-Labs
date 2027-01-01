# P-002 | Which DHCP server gave Ubuntu its address?

[All labs](../README.md) · VirtualBox and pfSense CE · October 2026

I wanted Ubuntu to get its address from pfSense. VirtualBox could also hand out addresses on the host-only network, so a working internet connection alone wouldn't tell me which service had answered.

## How I connected the machines

I gave pfSense two adapters. The WAN used VirtualBox NAT. The LAN shared a host-only network with Ubuntu and the Windows host. I disabled DHCP on the VirtualBox host-only network and enabled it on pfSense. I used Windows to open the pfSense web interface and Ubuntu to test the lease.

```mermaid
flowchart TD
    NAT[VirtualBox NAT] --- FW[pfSense CE]
    FW --- SW[Host-only network]
    SW --- VM[Ubuntu client]
    SW --- PC[Windows management host]
```

I set the pfSense LAN address to `192.168.56.2/24`. The DHCP pool started at `192.168.56.100` and ended at `192.168.56.199`.

## Where I checked the lease

On Ubuntu I ran `ip -4 addr` and `ip route`. The address on `enp0s3` was `192.168.56.100/24` and the default route pointed to `192.168.56.2`. I opened **Status > DHCP Leases** on pfSense and found the same address there.

| Test from Ubuntu | Result |
| --- | --- |
| Ping the pfSense LAN interface | 4 replies out of 4 |
| Ping a public IPv4 address | 4 replies out of 4 |
| Ping `google.ca` | The name resolved and all 4 replies came back |

I also ran the hostname test from pfSense and got four replies.

## Where I had to start again

The installer screen became unreadable. I couldn't get back to a usable installer screen, so I reset the pfSense VM and repeated the installation. I kept the default LAN settings during setup and changed the address afterwards. Once I had matching lease details and working pings, I took snapshots of both VMs.

I used this same network for [my OpenVPN capture](../P-005-Wireshark/README.md).
