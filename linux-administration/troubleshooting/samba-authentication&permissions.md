# Samba Authentication and Permission Troubleshooting

**Date:** 25 December, 2026  
**Status:** Resolved

**Related setup:** [Samba File Server Setup](../samba-file-server.md)

## Issue 1: Authentication Failure

### Initial Error

After configuring the Samba share, I attempted to access it through Windows File Explorer:

```text
\\SERVER_LAN_IP\Homelab
```

The connection did not work the first time, so I attempted authentication within PowerShell:

```powershell
net use \\SERVER_LAN_IP\Homelab /user:SAMBA_USER *
```

![Windows network credential prompt](../../Screenshots/samba-windows-credentials.png)

Windows reported system error 1272, indicating that unauthenticated guest access was blocked.

### Investigating the Issue

Earlier, I attempted to add my user to Samba's authentication database, but the command registered root instead. The command used a shell variable rather than the literal username.

![Initial Samba account registration attempt](../../Screenshots/samba-initial-account.png)

I investigated the issue within the server using:

```bash
sudo pdbedit -L
testparm -s --section-name=Homelab
testparm -s --parameter-name="map to guest"
sudo journalctl -u smbd -n 30 --no-pager
```

![Investigating Samba users, configuration, and service logs](../../Screenshots/samba-authentication-diagnostics.png)

My user was not showing up within Samba's database. Only root was registered. The `map to guest` setting was `Bad User`, which explains why the unknown Samba username could be treated as a guest account.

Windows blocked that unauthenticated access.

### Resolution

Registering the correct user and verifying:

```bash
sudo smbpasswd -a SAMBA_USER
sudo pdbedit -L
```

![Registering and verifying the correct Samba user](../../Screenshots/samba-account-resolution.png)

I corrected the Samba account registration instead of enabling insecure guest access in Windows. The verification screenshot still lists root; it does not confirm whether the unintended root Samba account was later removed or disabled.

## Issue 2: Shared Directory Permission Denied

### New Error

After correcting authentication, Windows displayed a new error indicating that I did not have permission to access the shared folder.

![Windows permission denied error](../../Screenshots/samba-permission-denied.png)

### Testing Access as a Linux User

```bash
sudo -u SAMBA_USER ls -la /srv/samba/homelab
```

![Testing directory access as the Linux user](../../Screenshots/samba-linux-access-denied.png)

It did not work. This was because the directory was owned directly by root rather than my user.

The directory had permissions of `700`, meaning only its owner had read, write, and execute permissions.

### Resolution

Changing the directory ownership:

```bash
sudo chown SAMBA_USER:SAMBA_USER /srv/samba/homelab
```

![Correcting directory ownership](../../Screenshots/samba-ownership-fix.png)

I fixed the permissions by changing the ownership instead. The permissions were still kept at `700`.

### Verifying the Fix

```bash
sudo -u SAMBA_USER ls -la /srv/samba/homelab
```

![Successful access as the Linux user](../../Screenshots/samba-linux-access-success.png)

Testing the access worked.

I was then able to access the shared folder through Windows File Explorer.

![Successful Windows share access](../../Screenshots/samba-windows-access.png)

## Result

Both authentication and permission issues were resolved. I verified that the shared folder was accessible from Windows and that a file created through File Explorer appeared on the Linux server.

## Lessons Learned

- Samba authentication and Linux filesystem permissions are separate.
- A running service and a successful TCP connectivity test do not guarantee access to a shared folder.
- Verifying users, configuration, ownership, and permissions can help isolate the cause of an access issue.
- Correcting ownership allowed me to retain restrictive directory permissions instead of granting broader access.

[Return to Samba File Server Setup](../samba-file-server.md)
