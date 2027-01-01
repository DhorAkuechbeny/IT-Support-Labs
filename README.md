# IT support labs | Windows, Ubuntu and networking

*Dhor Akuechbeny · BCIT Technology Support Professional · Fall 2026*

These ten labs cover the problems I worked through on Windows and Ubuntu. One of them started with a successful sign-in and an unexpected error.

## Problem

Remote Desktop worked between my two Windows VMs. When I tried to read the second machine's System log from the first, Event Viewer couldn't connect.

## Diagnosis

I limited the Remote Event Log Management firewall rules to the first VM. The error changed to **Access is denied (5)**. Security event 4624 showed that the account had signed in successfully, but the Event Log Readers group was empty.

## Fix

I added the lab account to Event Log Readers on the second VM. I then opened the remote Event Viewer snap-in from an elevated console using the second VM's credentials.

## Verification

I retrieved Service Control Manager event 7040 with `wevtutil` and found the same entry in Event Viewer.

[Read the remote management case study](P-009-Remote-Management/README.md) · [See how I repaired a degraded storage pool](P-008-Storage/README.md)

## Networking and virtualization

| Project | What I checked |
| --- | --- |
| [P-001 - Windows and Ubuntu in VirtualBox](https://github.com/DhorAkuechbeny/P-001-Windows-Ubuntu-Virtualization) | DHCP, bridged networking, NAT and snapshot restores |
| [P-002 - pfSense and DHCP](P-002-pfSense/README.md) | Matching an Ubuntu lease to the pfSense lease table |
| [P-003 - Home network map](P-003-Home-Network/README.md) | Identifying the gateway from Windows, with a simplified diagram |
| [P-004 - Packet Tracer](P-004-Packet-Tracer/README.md) | Topology practice and a proposed test for local and routed traffic |
| [P-005 - Wireshark and OpenVPN](P-005-Wireshark/README.md) | Blocking ping while keeping the VPN available |

## Systems administration

| Project | Coursework | Focus |
| --- | --- | --- |
| [P-006 - Windows installation](P-006-Windows/README.md) | Windows 1, 2 | Clean installation, drivers, local accounts, kiosk removal and BitLocker |
| [P-007 - Hyper-V and networking](P-007-Hyper-V/README.md) | Windows 3, 4, 5 | Virtual switches, IPv4, DHCP and adapter settings |
| [P-008 - Storage and recovery](P-008-Storage/README.md) | Windows 6, 7, 9 | NTFS conversion, VHDX, parity repair and [File History restore still to verify](P-008-Storage/README.md#file-history-on-december-8) |
| [P-009 - Remote management](P-009-Remote-Management/README.md) | Windows 8 | RDP, MMC, Event Viewer and access permissions |
| [P-010 - Ubuntu administration](P-010-Ubuntu/README.md) | Linux 1, 2, 4, 5 | Disk expansion, upgrades, IP settings, users and files |
| [P-011 - SSH and Samba](P-011-SSH-Samba/README.md) | Linux 3, 6 | Remote access and authenticated file sharing |

I wrote these case studies from my lab reports and notes. The home network drawing omits personal identifiers. The Packet Tracer page separates the layout from the tests I'd run next.

[Networking final project - Sharing files over a VPN](https://github.com/DhorAkuechbeny/P-012-Networking-Practical-Project)
