# P-011 | Opening an Ubuntu file from Windows

[All labs](../README.md) · Linux assignments 3 and 6 · November 2026

I could open `test.txt` from the Samba share inside Ubuntu. On Windows, the guest login was blocked. I wanted to read the same file in Notepad without changing the Windows security policy.

## Managing Ubuntu from PowerShell

In the earlier SSH exercise, I installed OpenSSH Server on the Ubuntu VM. I enabled the service and checked its status.

```bash
sudo systemctl enable --now ssh
sudo systemctl status ssh --no-pager
```

The service was running and listening on port 22. I connected from Windows PowerShell using the address Ubuntu had received through DHCP. From the remote prompt I ran `ls -l` and checked the home directory listing.

## Getting back onto the right network

For the file server exercise I switched to a separate NetworkManager profile for the internal network. My first ping to Windows failed. I checked Hyper-V and found that Ubuntu was still attached to the **Default Switch**. I moved the adapter to **Ubuntu-Lab-Internal** and got all four replies.

I used SSH to manage the server. Samba was already installed, so I checked that `smbd` was active, backed up `smb.conf` and created a read-only share named `Public` for the lab subnet. I checked the configuration with `testparm` and restarted the service.

## Testing the actual file

| Where I checked | What happened |
| --- | --- |
| Ubuntu, through the SMB share | I opened `test.txt` and read **Samba Lab Test**. |
| Windows, as a guest | Windows rejected the guest connection. |
| Windows, with a Samba account | I connected to the share from PowerShell and opened the same file in Notepad. |

I added my existing Ubuntu user to Samba's account database and signed in from Windows. I left the Windows registry and guest access policy alone. The lab share still allowed guest access on the server side.

In [the final project](https://github.com/DhorAkuechbeny/P-012-NetworkPlus-Practical-Project), I changed the design. I disabled guest access on the new share, tested an anonymous connection and verified that an authenticated Windows user could save a change over OpenVPN.
