# P-010 | I expanded the virtual disk. Where was the free space?

[All labs](../README.md) · Linux assignments 1, 2, 4 and 5 · November 2026

I created an Ubuntu 22.04 LTS VM using Hyper-V Quick Create and expanded its virtual disk to 40 GB. Ubuntu could see the larger disk. The root filesystem still showed only **5.4 GiB free**.

![The larger virtual disk left unallocated space after the partition. Extending the partition and then the root filesystem increased available space from 5.4 GiB to 33 GiB.](disk-expansion.svg)

In `parted`, I checked that the unallocated space was directly after `/dev/sda1`. I accepted the GPT correction and extended the partition to the end of the disk. I then grew the filesystem with `resize2fs`.

When I ran `df -h /` again, the root filesystem showed **39 GiB total and 33 GiB available**.

The next time I see a disk get bigger while `/` stays the same size, I'll compare the partition layout with `df -h /` first.

## Updating and renaming the VM

My first upgrade stopped while processing Firefox. I ran `sudo apt --fix-broken install` and retried. When the installer couldn't reach the Snap Store, I skipped that step so the other updates could continue. I checked dependencies with `sudo apt-get check` and finished the remaining updates in Software Updater.

After the release upgrade and restart, `lsb_release -ds` returned **Ubuntu 24.04.5 LTS**. I also renamed the guest from the terminal, updated the virtual disk path in Hyper-V and started the VM again. I used `hostnamectl --static` to check the name inside Ubuntu.

## Why ping only worked in one direction

I moved the VM to an internal virtual switch. The Windows host used `192.168.77.1/24` and Ubuntu used `192.168.77.2/24`. I left the gateway and DNS fields blank for this local test.

| Test | Result |
| --- | --- |
| Windows to Ubuntu by address | Four replies |
| Ubuntu to Windows by address | No replies at first |
| Same test after a Windows firewall change | Four replies |
| Both directions by name after updating each hosts file | Four replies in each direction |

The change on Windows was an inbound ICMPv4 Echo Request rule limited to the internal adapter and Ubuntu's address. I used local hosts entries for the name tests. For the internet check I returned the profile to automatic addressing with `nmcli`, reconnected the Default Switch and confirmed that the default route showed `proto dhcp`. I loaded `ubuntu.com` in Firefox.

## Managing a test account and files over SSH

I created a temporary account and checked it with `id`. I signed in separately as that user and ran `whoami` and `hostname` so I could see both the account and the machine I was working on. After the test, I removed the account and its home directory. A second `id` check returned **no such user**.

While creating the department folders, I left spaces after the commas in a brace expression. I corrected the command and used `find` to check the directory tree. Later, my terminal display became scrambled after I exited `nano`. I ran `reset` and used `cat` to check the file. Both lines I'd saved were still there.

[How I connected from Windows and tested file sharing](../P-011-SSH-Samba/README.md)
