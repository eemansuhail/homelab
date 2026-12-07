# Troubleshooting SSH Connectivity: Wi-Fi and ARP Failure

**Date:** December 7, 2026  
**Status:** Connectivity restored during testing; underlying cause not confirmed.

## Overview

While trying to remotely access my Ubuntu Server from my ThinkPad, I encountered repeated SSH connection timeouts. SSH had worked the previous day, so I investigated whether the problem was with the SSH service, IP configuration, or network connectivity. The investigation identified an ARP resolution failure between the server and its default gateway. Resetting the wireless interface restored local network connectivity and access to the SSH authentication prompt.

## Environment

| Component | Configuration |
| --- | --- |
| Server | Acer laptop running Ubuntu Server |
| Client | ThinkPad running Windows |
| Server IPv4 | `192.168.2.77/24` |
| Client IPv4 | `192.168.2.26` |
| Default gateway | `192.168.2.1` |
| Wireless interface | `wlp2s0` |
| Wireless adapter | Qualcomm Atheros QCA9377 |
| Wireless driver | `ath10k_pci` |
| Remote access | OpenSSH, TCP port 22 |

## Investigation

### 1. Identifying the SSH connection failure

I initially attempted to connect using SSH from Windows. One attempt incorrectly included the `/24` network prefix in the destination address. After using the correct address format, the connection still timed out.

```powershell
ssh eemansuhail@192.168.2.77
```

<img src="screenshots/01-SSH-Connection-Timeout.png" width="700" alt="SSH connection timeout">

### 2. Testing client-side network connectivity

I checked my ThinkPad's IP configuration and tested whether the Ubuntu server was reachable over TCP port 22.

```powershell
ipconfig
ping 192.168.2.77
Test-NetConnection 192.168.2.77 -Port 22
```

Both ICMP and TCP tests failed. The client and server addresses were within the same IPv4 subnet, so I continued investigating on Ubuntu rather than changing SSH authentication settings.

<img src="screenshots/02-Failed-TCP-Port-Test.png" width="700" alt="Failed ping and TCP port 22 tests">

### 3. Verifying SSH, IP configuration and routing

On the Acer, I checked the SSH service and network configuration.

```bash
sudo systemctl status ssh
ip -br addr
ip route
ping -c 4 192.168.2.1
```

The SSH service was active and listening on port 22. Its logs also showed successful password authentication from my ThinkPad on December 6. The wireless interface had an IPv4 address and a default route, but pinging the router returned `Destination Host Unreachable` with 100% packet loss.

This shifted the investigation away from SSH itself and toward local network connectivity.

<img src="screenshots/03-SSH-Service-and-Gateway-Failure.jpg" width="700" alt="Running SSH service, routing configuration and failed gateway ping">

### 4. Inspecting the wireless connection

```bash
networkctl status wlp2s0
```

The interface was reported as routable and configured, with an IPv4 address acquired through DHCP. However, the logs contained earlier `Lost carrier` and DHCP lease loss events followed by reconnection. This showed that the wireless connection had previously been interrupted, despite appearing connected during the investigation.

<img src="screenshots/04-Wireless-Interface-and-DHCP.jpg" width="700" alt="Wireless interface configuration and connection history">

### 5. Identifying the ARP resolution failure

```bash
ip neigh
```

The IPv4 neighbour table showed:

```text
192.168.2.1 dev wlp2s0 FAILED
```

ARP (Address Resolution Protocol) resolves local IPv4 addresses to MAC addresses. The `FAILED` state indicated that the server could not resolve the gateway's link-layer address at that time. The ThinkPad also had a previously learned neighbour entry marked `STALE`, which did not establish current reachability.

This was direct evidence of a local network communication failure. It did not establish whether the underlying cause was the wireless driver, access point, power management, or another issue.

<img src="screenshots/05-ARP-Resolution-Failure.jpg" width="700" alt="Gateway neighbour entry showing FAILED">

## Resolution

I reset the wireless interface locally on the Acer without changing its persistent network configuration.

```bash
sudo ip link set wlp2s0 down
sudo ip link set wlp2s0 up
ping -c 4 192.168.2.1
```

After the interface came back up, the router responded to all four ICMP requests. Packet loss dropped from 100% to 0%, with an average response time of approximately 12.68 ms.

<img src="screenshots/06-Wireless-Reset-and-Gateway-Recovery.jpg" width="700" alt="Wireless interface reset and successful gateway ping">

## Verification

I repeated the TCP port test from the ThinkPad.

```powershell
Test-NetConnection 192.168.2.77 -Port 22
```

The result changed from `TcpTestSucceeded : False` to `TcpTestSucceeded : True`, confirming that port 22 was reachable again.

<img src="screenshots/07-Successful-TCP-Port-Test.jpg" width="700" alt="Successful TCP port 22 test">

I also repeated the ping and SSH connection tests. All four client-side ping packets received responses, and SSH reached the password prompt. The screenshot verifies the connection and authentication prompt, not a completed authenticated shell session. I also checked and issued the SSH start command again during the recovery, although the service had already been running earlier.

<img src="screenshots/08-SSH-Password-Prompt.jpg" width="700" alt="Successful ping and SSH password prompt">

| Test | Before | After |
| --- | --- | --- |
| Server to gateway ping | 100% packet loss | 0% packet loss |
| Windows TCP port 22 test | False | True |
| Windows to server ping | Failed | 0% packet loss |
| SSH connection | Timed out | Password prompt reached |

Client-side ping latency was still variable (47–1056 ms), so connectivity recovery did not prove long-term wireless stability.

## What I Learned

- An SSH timeout does not necessarily mean the SSH service has failed.
- An interface can report a valid IP address and route even when local communication is failing.
- `ping`, `Test-NetConnection`, `ip route`, `networkctl` and `ip neigh` help isolate failures at different network layers.
- A failed ARP neighbour entry provides evidence of a local IPv4 address resolution problem.
- Resetting a network interface can restore connectivity without reinstalling SSH or changing firewall rules.
- Restoring connectivity and determining the underlying root cause are separate tasks.

## Conclusion

The SSH connection timeout was associated with a local wireless connectivity failure, evidenced by failed gateway ARP resolution. Resetting the wireless interface restored gateway reachability and TCP port 22 connectivity. The precise reason for the wireless failure remains unconfirmed.

