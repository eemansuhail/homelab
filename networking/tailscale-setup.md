# Tailscale - Secure Remote Server Access

**Date:** 24 December, 2026
**Category:** Networking
**Status:** Successfully configured

## Objective

Setting up Tailscale so my server is accessible from anywhere outside of my local network.

**The objective was to establish private remote access without exposing SSH or Cockpit directly to the public internet.**

## 1. Installation

### Commands Used for Installation

![Tailscale installation](../../Screenshots/Pasted%20image%2020261224042819.png)

This shows the script running in order to download Tailscale.

This is useful as a cybersecurity student because it allows us to investigate what exactly we're downloading.

```bash
less tailscale-install.sh
```

**Reviewing installation scripts before executing them is a useful security practice when installing third-party software.**

## 2. Authentication

![Tailscale authentication](../../Screenshots/Pasted%20image%2020261224043803.png)

**Tailscale IPv4:** `SERVER_TAILSCALE_IP`

## 3. Connectivity Testing

### Pinging to Test Connectivity

![Tailscale connectivity test](../../Screenshots/Pasted%20image%2020261224044717.png)

### Successful Remote Login

![Successful remote login](../../Screenshots/Pasted%20image%2020261224045012.png)

## 4. Testing Cockpit Using Tailscale

```text
https://SERVER_TAILSCALE_IP:9090/system
```

![Cockpit access through Tailscale](../../Screenshots/Pasted%20image%2020261224045152.png)

Login is successful.

## Result

I finished adding my host laptop and phone as trusted devices connected to Tailscale.

**I can now remotely access my Ubuntu server and its Cockpit management interface through my Tailscale network.**

## Skills Developed

- Private remote network access
- VPN configuration
- Device authentication
- Remote Linux administration
- Network connectivity testing
- Remote web service access
