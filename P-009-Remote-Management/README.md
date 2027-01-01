# P-009 | I could sign in, but I couldn't read the System log

[All labs](../README.md) · Windows assignment 8 · November 2026

I had a working Remote Desktop session between two Windows VMs. When I tried to read the second VM's System log remotely, I got **Access is denied (5)**. On that same machine I found Security event **4624**, showing a successful network logon from the first VM.

That gave me a reason to check what the account could read after signing in.

## Checking the network first

I used an internal Hyper-V switch with a Windows host and two guests on one /24 subnet. The first guest could ping the second guest. Pings to the host timed out even though `arp -a` showed the host adapter's MAC address.

I replaced a broad inbound rule with an ICMPv4 Echo Request rule limited to the internal adapter, its local address and the lab subnet. The host then returned four replies by IP address and four by hostname.

I opened Remote Desktop from VM 1 to VM 2 and ran `hostname` inside the session. I also added both guests to Devolutions Remote Desktop Manager on the host and checked the computer name in each tab.

## Following the error through Event Viewer

| What I saw | What I did next |
| --- | --- |
| The remote Event Viewer connection failed. | I enabled the Remote Event Log Management rules on VM 2 for its active profile and limited the source to VM 1. |
| The error changed to **Access is denied (5)**. | I checked VM 2's Security log and found event 4624, logon type 3, for the expected account and source. |
| The System log allowed Event Log Readers, but the group was empty. | I added the lab account to that group on VM 2 and queried the remote log from VM 1 with `wevtutil`. |
| MMC also gave me launch error 740. | I started it from an elevated prompt using `runas /netonly` with the remote credentials. |

I opened **Windows Logs > System** in the remote snap-in. Both the command-line query and Event Viewer showed Service Control Manager event **7040** from VM 2.

I used two event IDs for different reasons. The first told me that Windows had accepted the logon. The second was an entry I could actually read from the other computer.
