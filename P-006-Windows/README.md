# P-006 | Installing Windows 11 and checking the result

[All labs](../README.md) · Windows assignments 1 and 2 · November 2026

I worked with a classmate on two Windows 11 Pro installations. We used the Media Creation Tool for the first USB and prepared the second one from the command line. Later, I used a separate Windows 11 Enterprise Evaluation VM for account management, kiosk mode and BitLocker.

## The laptop couldn't see Wi-Fi

On the Dell Pro 14, we first had trouble making the installation USB. The Media Creation Tool couldn't find a drive that had previously been used as a Linux installer. We checked the drive sizes in DiskPart to distinguish the 58 GB USB stick from the internal SSD. After clearing the old layout on the USB, we could create the installation media.

We allocated 200 GB for Windows. At first sign-in, the only network option shown was Ethernet. There was no wired connection available in the classroom, so we finished setup offline with a local account. Device Manager showed the network controller among the devices missing drivers. We used a wired connection later for updates.

I used the remaining space on the SSD for an NTFS volume called `VMs` on `V:`. That was where I stored the virtual machines for the [Hyper-V lab](../P-007-Hyper-V/README.md).

## Preparing a second USB by hand

For our second installation we mounted the Windows ISO, prepared the USB with DiskPart and used DISM to identify Windows 11 Pro at index 6 in that particular image.

We ended up with a 200 GB Windows volume again, but this time we got there by shrinking C in Disk Management **after** setup. We formatted the remaining 752.75 GB as an NTFS data volume on V. I could see both volumes in Disk Management. Windows Update showed “You’re up to date” and I saw no warning icons in the Device Manager category view.

## A kiosk account stayed on the sign-in screen

In the VM, I created standard and administrator accounts using Settings, Computer Management and Command Prompt. I also set up a single-app kiosk.

After I removed the kiosk, it still appeared at sign-in. I couldn't find the account under **Other users** in Settings. I opened **Local Users and Groups** in Computer Management, found the remaining kiosk account and removed it. I checked the local user list again to confirm it was gone.

## BitLocker detected bootable media

I had left the installation ISO attached to the VM. I set the virtual DVD drive to **None** in Hyper-V Manager and restarted. BitLocker then let me continue. I backed up the recovery key and used `manage-bde -status C:` to check the result at both stages.

| Stage | Encryption | Protection |
| --- | --- | --- |
| After encryption completed | 100% | On |
| After reversing the change for the lab | 0%, fully decrypted | Off |

I kept the recovery key out of the report. The final state above applies only to the test VM.
