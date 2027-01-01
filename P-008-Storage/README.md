# P-008 | Could I still open my file after a disk failed?

[All labs](../README.md) · Windows assignments 6 and 7, with an open question from assignment 9 · November and December 2026

I saved a line of text in `H:\Parity_Test\Verification.txt` and disconnected one of the three virtual disks in my Windows Storage Spaces pool. Windows reported reduced resiliency. I could still open the file.

What surprised me was what happened after I added a replacement. The repair job finished, but the storage space still showed **Degraded** and **Incomplete**.

## Getting the pool healthy again

I used three blank 5 GB virtual disks for the parity pool and configured an 8 GB space. Windows showed 7.87 GB of formatted capacity. I took a Hyper-V checkpoint before simulating the failure.

| Stage | What I checked |
| --- | --- |
| One disk disconnected | The text file was still readable. Storage Spaces reported reduced resiliency. |
| New 5 GB VHDX added | The first repair finished, but the space was still degraded. |
| Missing member identified | I matched its unique ID to the disk showing **Lost Communication** and set that member to **Retired**. |
| Second repair | I ran `Repair-VirtualDisk` again. PowerShell reported **Healthy** and **OK**. |
| Final file check | I reopened the file and read the full line I had saved before the failure. |

The file was readable even while the pool was degraded. That’s why I checked the pool status separately after the repair.

## Earlier disk tests

**FAT32 to NTFS.** I created a 2 GB data disk and saved a sentence in `E:\Assignment6\Test.txt`. BitLocker was still encrypting the lab volume. I waited for decryption to finish before running `convert E: /fs:ntfs`. Disk Management showed NTFS and the original sentence was intact.

**Moving a VHDX.** I created two folders on a 20 GB virtual disk, detached it from the host and attached it to the VM. The drive letter changed from D to F. Both folders were there. When I tried to attach the disk to the host while the VM was using it, Windows reported that the file was in use.

**Spanning and striping.** I built a spanned volume across two lab disks and later used those disks for a 9.96 GB striped volume. I ran the failure test on the separate parity pool.

## File History on December 8

I clicked **Run now** and the time didn't change. File History was on, but **Files last copied** still showed 1:08 PM. In Documents, the test file showed a modification time of 2:28 PM.

I checked the backup drive directly in PowerShell.

```powershell
Get-ChildItem 'E:\FileHistory' -Recurse -File -Filter 'FileHistoryTest*' |
    Select-Object FullName, LastWriteTime
```

I got eight matches under the backup copy of my `Assignment9` folder. The paths were cut short in the output, so I couldn't read the full timestamps in my screenshot. I could see that File History had saved copies. I couldn't tell whether that click had created a new one.

**Still open - restore the second edit.** Next time I'll change one line to `edit 1`, then `edit 2`, then `edit 3`, checking for a backup after each change. I'll restore the copy from the second edit to another folder and open both files side by side. I should see `edit 2` in the restored file and `edit 3` in the original.
