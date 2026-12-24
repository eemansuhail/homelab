# Cockpit Installation and Configuration

**Date:** 24 December, 2026  
**Category:** Linux Administration  
**Status:** Successfully configured

## Objective

Installing Cockpit for system monitoring and as a part of my initial setup to get started with homelabbing.

## 1. SSH Connection

I started by connecting to my system using SSH.

## 2. System Information

```bash
hostnamectl
```

This is to check the system information. As an IT professional, it is important to identify the system information and details of the system you're managing.

![System information](../Screenshots/cockpit-system-information.png)

## 3. Checking System Resources

Before installing anything, as an IT professional, we need to understand the available system resources.

### Commands Used

| Command | Purpose |
|---|---|
| `lscpu` | Checks CPU details |
| `free -h` | Checks memory information |
| `df -h` | Checks filesystem storage information |

The `-h` option makes the result human-readable.

## 4. Installing Cockpit

I started by updating the system.

Installation command:

```bash
sudo apt install cockpit
```

To enable Cockpit:

```bash
sudo systemctl enable --now cockpit.socket
```

Systemd is a system and service manager within Linux that controls background processes.

**The command enables the Cockpit socket at startup and starts it immediately.**

## 5. Cockpit Verification

```bash
systemctl status cockpit.socket
```

![Cockpit socket status](../Screenshots/cockpit-socket-status.png)

This is called **socket activation**.

**Cockpit is started on demand when a connection is received through its listening socket.**

Port 9090 is the default port used by Cockpit.

## 6. Connecting Through the Browser

I entered the following address into the browser:

```text
https://SERVER_LAN_IP:9090
```

After accessing the address, I logged in with my account credentials.

### Connection Failure

![Cockpit connection failure](../Screenshots/cockpit-connection-failure.png)

## 7. Troubleshooting

![Failed system services](../Screenshots/cockpit-failed-services.png)

![TLS handshake errors](../Screenshots/cockpit-tls-errors.png)

**A possible cause was the browser rejecting Cockpit's self-signed TLS certificate.**

### Testing the HTTPS Endpoint

```bash
curl -k https://SERVER_LAN_IP:9090/ping
```

**This tests whether Cockpit's HTTPS endpoint responds. The `-k` option temporarily bypasses certificate verification for troubleshooting purposes.**

Using a new PowerShell tab, I tested the remote TCP connectivity with Cockpit using:

```powershell
Test-NetConnection SERVER_LAN_IP -Port 9090
```

### Testing an Alternative Browser

I tried using Microsoft Edge instead of Chrome, and it worked.

![Successful Cockpit connection in Edge](../Screenshots/cockpit-edge-connection.png)

This suggests that the problem was most likely within Chrome rather than the Cockpit service itself.

**The exact cause was not conclusively confirmed.**

## Result

![Cockpit dashboard](../Screenshots/cockpit-dashboard.png)

My Acer laptop now has a graphical server administration interface that I can manage locally.

**The dashboard was accessible, but the browser still showed a certificate trust warning and the system reported a failed service.**

## Skills Developed

- Linux system administration
- System resource monitoring
- Systemd service and socket management
- TCP connectivity testing
- TLS troubleshooting
- Remote server administration

## Reflection

Not all connection issues are caused by the service being installed or the network itself. Sometimes, the issue is within the host browser.
