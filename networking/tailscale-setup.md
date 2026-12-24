# Tailscale - Secure Remote Server Access

**Date:** 24 December, 2026  
**Status:** Successfully configured

## Objective

Setting up Tailscale so my server is accessible from anywhere outside of my local network.
The objective was to establish private remote access without exposing SSH or Cockpit directly to the public internet.

## 1. Installation

### Commands Used for Installation

![Tailscale installation](../Screenshots/tailscale-installation.png)

This shows the script running in order to download Tailscale.

This is useful as a cybersecurity student because it allows us to investigate what exactly we're downloading.

```bash
less tailscale-install.sh
```

**Reviewing installation scripts before executing them is a useful security practice when installing third-party software.**

## 2. Authentication

```bash
sudo tailscale up
```

![Tailscale authentication](../Screenshots/tailscale-authentication.png)

**Tailscale IPv4:** `SERVER_TAILSCALE_IP`

## 3. Connectivity Testing

### Pinging to Test Connectivity

```powershell
tailscale ping SERVER_TAILSCALE_IP
```

![Tailscale connectivity test](../Screenshots/tailscale-connectivity-test.png)

### Successful Remote Login

```powershell
ssh USER@SERVER_TAILSCALE_IP
```

![Successful remote SSH login](../Screenshots/tailscale-ssh-login.png)

## 4. Testing Cockpit Using Tailscale

```text
https://SERVER_TAILSCALE_IP:9090/system
```

![Cockpit access through Tailscale](../Screenshots/tailscale-cockpit-access.png)

Login is successful.

## Result

I finished adding my host laptop and phone as trusted devices connected to Tailscale.

**I successfully accessed my Ubuntu server and its Cockpit management interface using the Tailscale network.** The screenshots verify connectivity over Tailscale.

## Skills Developed

- Private remote network access
- VPN configuration
- Device authentication
- Remote Linux administration
- Network connectivity testing
- Remote web service access
