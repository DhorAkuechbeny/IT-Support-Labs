# P-005 | The ping failed and the VPN still connected

[All labs](../README.md) · Ubuntu, OpenVPN, pfSense and Wireshark · October 2026

On the network I built in [P-002](../P-002-pfSense/README.md), I could ping the pfSense LAN interface from Ubuntu. For the next exercise I wanted to stop those replies and still connect to the VPN.

I placed a rule blocking IPv4 Echo Requests to the pfSense LAN address above the general LAN allow rule. I kept UDP 1194 open for OpenVPN.

## Two tests against the same address

| What I tried | What happened |
| --- | --- |
| With the VPN disconnected, ping the pfSense LAN address four times | 4 sent, 0 received |
| Connect the Ubuntu VPN client | The client reported `Initialization Sequence Completed` and `tun0` received `10.8.8.2/24` |
| Open the VPN status page on pfSense | The tunnel address matched and traffic counters showed activity in both directions |

The ping was to the router's LAN address. I didn't test echo requests to its tunnel address.

## Why I chose the Ethernet interface

I wanted to see the traffic carrying the VPN across the host-only network. I selected `enp0s3` in Wireshark and applied the display filter `udp.port == 1194`. I could see control packets and OpenVPN data packets between the Ubuntu client and pfSense. When I stopped the client, the log showed the tunnel address being removed.

One of my earlier attempts ended in `AUTH_FAILED`. I had typed a full stop where the username had a hyphen. Correcting the username let me sign in with the same profile.

In December I ran a different test. This time I put Windows on the WAN side and checked whether it could actually read and edit a file over the VPN.

[See the Windows capture and file test](https://github.com/DhorAkuechbeny/P-012-NetworkPlus-Practical-Project/blob/main/TESTS.md)
