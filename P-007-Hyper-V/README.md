# P-007 | Testing Hyper-V networking from the host and guest

[All labs](../README.md) · Windows assignments 3, 4 and 5 · November and December 2026

The number that stood out to me was **0.84 Mbps**. That was the upload speed inside my Windows VM. On the laptop running it, I recorded 199.33 Mbps.

## The setup behind those numbers

I enabled Client Hyper-V, pointed its storage folders to `V:\VMs` and created a Generation 2 Windows 11 VM with 4 GB of RAM and a 100 GB virtual disk. I left manual checkpoints available and turned off automatic checkpoints.

I connected the guest to an external switch bound to the laptop's Wi-Fi adapter. Inside Windows, `ping google.ca` returned four replies. I then ran Speedtest on both machines.

| Measurement | Windows host | Windows VM |
| --- | ---: | ---: |
| Download | 336.75 Mbps | 557.58 Mbps |
| Upload | 199.33 Mbps | 0.84 Mbps |
| Latency | 18 ms | 18 ms |

> **What I'd do differently**
>
> I used different Speedtest servers. I'd pick one server and run both tests again over Wi-Fi before trying a cable. Otherwise, if the upload improved, I'd still be guessing what made the difference.

I didn't pin down the cause of the slow upload or verify a fix.

After activation, I disconnected the guest and removed the temporary external switch. I kept the VM for later exercises.

## A separate Ethernet test on the laptop

I practised switching between static IPv4 and DHCP with PowerShell and `netsh`. With a cable between two computers, I had a physical link but saw a `169.254.x.x` address. I still needed to check where the laptop would get a lease.

In the working setup, I turned Wi-Fi off and checked `ipconfig /all`. Ethernet had a DHCP address and listed the same device as gateway, DHCP server and DNS server. I got four replies from `google.ca`. Those settings were consistent with Internet Connection Sharing. I didn't verify the sharing configuration on the other computer.

## What happened when I reset the guest adapter

In a later exercise I took a checkpoint, opened `ncpa.cpl` in the VM and disabled and re-enabled Ethernet. It came back as **Unidentified network**, the same label I saw before the reset.

Windows showed a Public profile. Network discovery, file and printer sharing, and public folder sharing were off. I left them that way. The adapter was enabled again, but that alone didn't establish internet access.

[How I tested an internal network for Remote Desktop](../P-009-Remote-Management/README.md)
