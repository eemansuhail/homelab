# Samba File Server Setup

**Date:** 25 December, 2026  
**Status:** Successfully configured

## Objective

Setting up a file server within my Linux environment.

This will help me learn about file structure, users, permissions, user authentication, access control, network file transfers, and storage management.

## 1. Checking Available Storage

Running `df -h` to check available storage:

```bash
df -h
```

![Available storage](../Screenshots/samba-storage.png)

## 2. Installation

Installing Samba using:

```bash
sudo apt install samba
```

To verify the service is running, I used:

```bash
systemctl status smbd
```

![Samba service status](../Screenshots/samba-service-status.png)

## 3. Creating a Shared Directory

Creating a directory within the Samba file server:

```bash
sudo mkdir -p /srv/samba/homelab
```

![Creating the shared directory](../Screenshots/samba-create-directory.png)

`/srv` is the standard Linux directory for data provided by system services.

## 4. Configuring Permissions

Configuring permissions for the created directory:

```bash
sudo chmod 700 /srv/samba/homelab
```

![Configuring permissions](../Screenshots/samba-directory-permissions.png)

Verifying the permissions:

```bash
ls -ld /srv/samba/homelab
```

![Initial directory ownership and permissions](../Screenshots/samba-initial-permissions.png)

The directory initially belonged to root. During troubleshooting, I changed the ownership to my Linux user while keeping permissions at `700`.

```bash
sudo chown SAMBA_USER:SAMBA_USER /srv/samba/homelab
```

## 5. User Authentication

Samba uses its own user authentication database, which is separate from Linux authentication. The user must already exist on Linux.

```bash
sudo smbpasswd -a SAMBA_USER
```

The `-a` option adds a user to the Samba authentication database.

The correct user was registered during troubleshooting. See [Samba Authentication and Permission Troubleshooting](troubleshooting/samba-authentication-and-permissions.md) for the original error and resolution.

## 6. Configuring Samba

Backing up the original configuration just in case:

```bash
sudo cp /etc/samba/smb.conf /etc/samba/smb.conf.bak
```

Then using Nano to open the configuration file:

```bash
sudo nano /etc/samba/smb.conf
```

Navigating to the bottom of the file and adding:

```ini
[Homelab]
    path = /srv/samba/homelab
    browseable = yes
    read only = no
    guest ok = no
    valid users = SAMBA_USER
    create mask = 0600
    directory mask = 0700
```

![Samba share configuration](../Screenshots/samba-share-configuration.png)

### Setting Explanation

| Setting | Purpose |
|---|---|
| `[Homelab]` | Name of the network share |
| `path` | Actual directory on the server |
| `browseable` | Makes the share visible in share listings |
| `read only = no` | Allows writing and modifying files, subject to permissions |
| `guest ok = no` | Prevents unauthenticated guest access to this share |
| `valid users` | Restricts access to my account |
| `create mask` | Restricts permissions on newly created files |
| `directory mask` | Restricts permissions on newly created directories |

## 7. Validating the Configuration

```bash
testparm
```

![Samba configuration validation](../Screenshots/samba-config-validation.png)

This checks the Samba configuration for errors before applying it.

Since the results say `Loaded services file OK.`, the configuration passed validation and it was okay to proceed.

## 8. Restarting Samba

```bash
sudo systemctl restart smbd
```

![Restarting Samba](../Screenshots/samba-restart.png)

## 9. Testing the Connection

Using PowerShell:

```powershell
Test-NetConnection SERVER_LAN_IP -Port 445
```

![Successful SMB TCP connectivity test](../Screenshots/samba-tcp-test.png)

The IP address is that of the server laptop, and port 445 is the TCP port used by SMB for this connection.

## 10. Accessing the Share Through File Explorer

Typing the following into the address bar of Windows File Explorer:

```text
\\SERVER_LAN_IP\Homelab
```

The initial connection failed due to authentication and directory ownership issues.

**Troubleshooting:** [Samba Authentication and Permission Troubleshooting](troubleshooting/samba-authentication-and-permissions.md)

After resolving both issues, I successfully accessed the shared folder.

![Successful access to the shared folder](../Screenshots/samba-windows-access.png)

## 11. Testing File Sharing

Creating a file within File Explorer:

![Creating a test file](../Screenshots/samba-windows-test-file.png)

The file shows up within the server!

![Test file visible on the server](../Screenshots/samba-linux-test-file.png)

Checking permissions for `TestFile.txt`:

```bash
ls -l TestFile.txt
```

![Test file permissions](../Screenshots/samba-test-file-permissions.png)

## 12. Mapping the File Server as a Network Drive

Mapping the shared folder as a network drive within Windows File Explorer.

![Mapping the network drive](../Screenshots/samba-map-drive.png)

I selected `H:` for Homelab!

![Successfully mapped network drive](../Screenshots/samba-mapped-drive.png)

## 13. Tailscale for Remote Access

Checking the server's Tailscale IP:

```bash
tailscale ip -4
```

![Server Tailscale IP](../Screenshots/samba-tailscale-ip.png)

Testing connectivity through PowerShell:

```powershell
Test-NetConnection SERVER_TAILSCALE_IP -Port 445
```

![SMB connectivity over Tailscale](../Screenshots/samba-tailscale-test.png)

The share can be accessed through Tailscale using:

```text
\\SERVER_TAILSCALE_IP\Homelab
```

The TCP connectivity test was successful over Tailscale. The screenshot does not establish whether the test was performed outside my home network.

## 14. Updating the Share Name

I tried to rename the Homelab shared folder to `testFileServer` and needed to update the `smb.conf` contents.

```bash
sudo nano /etc/samba/smb.conf
```

![Updated share configuration](../Screenshots/samba-renamed-share.png)

The share name and directory path need to match the intended configuration. This screenshot records the configuration change; it does not verify that the renamed share was subsequently accessible.

## Result

Now that the file server is configured, any files I add within the shared folder will be stored on my server laptop. Its storage will be utilized. Through Tailscale, I can connect to the server outside my home network as well.

## Skills Developed

- File permissions
- Samba and the SMB network protocol
- Configuring `/etc/samba/smb.conf`
- Samba server setup and configuration
- Network connectivity testing
- Windows drive letters
- Network drive mapping
- Troubleshooting authentication and permission issues
- Configuring shared storage
