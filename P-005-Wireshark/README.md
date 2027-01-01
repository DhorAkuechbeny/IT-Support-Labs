# P-005 | The ping failed and the VPN still connected

[All labs](../README.md) · Ubuntu, OpenVPN, pfSense and Wireshark · October 2026

On the network I built in [P-002](../P-002-pfSense/README.md), I could ping the pfSense LAN interface from Ubuntu. For the next exercise I wanted to stop those replies and still connect to the VPN.

I placed a rule blocking IPv4 Echo Requests to the pfSense LAN address above the general LAN allow rule. I kept UDP 1194 open for OpenVPN.

![Four pings to the pfSense LAN address went unanswered. OpenVPN connected over UDP 1194 and assigned 10.8.8.2/24 to tun0.](ping-and-vpn.svg)

With the VPN disconnected, I sent four pings to the LAN address and got nothing back. That was the result I wanted. I hadn't tested the tunnel address.

Then I started OpenVPN. Once I saw `Initialization Sequence Completed`, I checked `tun0` on Ubuntu. Its address was `10.8.8.2/24`. I found the same tunnel address on the pfSense VPN status page, with traffic going both ways.

## Why I chose the Ethernet interface

I wanted to see the traffic carrying the VPN across the host-only network. I selected `enp0s3` in Wireshark and applied the display filter `udp.port == 1194`. I could see control packets and OpenVPN data packets between the Ubuntu client and pfSense. When I stopped the client, the log showed the tunnel address being removed.

On an earlier attempt I got `AUTH_FAILED`. I'd typed a full stop instead of a hyphen in my username. I corrected it and signed in with the same VPN profile.

In December I ran a different test. This time I put Windows on the WAN side and checked whether it could actually read and edit a file over the VPN.

[See the Windows capture and file test](https://github.com/DhorAkuechbeny/P-012-Networking-Practical-Project/blob/main/TESTS.md)
