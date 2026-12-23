# Ubuntu Server - NVMe SSD Troubleshooting

**Date:** December 5, 2026  
**Category:** Linux Administration / Hardware Troubleshooting  
**Status:** Boot issue resolved

## Description

Ran into problem during Ubuntu Server installation. 
The installer displayd the following error:

> Block probing did not discover any disks.

The installer was not able to recognize the internal SSD as a
usable storage device, preventing the installation from continuing. 

## Troubleshooting Process

### 1. Checking Storage Devices

```bash
lsblk
```

The internal NVMe SSD was detected as `nvme0n1`, but its capacity
was reported as 0 bytes.

This indicated that the drive was being detected but not functioning
correctly.

### 2. Investigating Kernel Logs

I checked the kernel logs using:

```bash
dmesg | grep -i nvme
```

The logs showed repeated errors, including:

- Identify namespace failed (-5)
- Buffer I/O errors

These errors indicated communication problems between
the operating system and the NVMe SSD.

### Identifying the Possible Cause

The suspected cause was a compatibility issue involving
NVMe Autonomous Power State Transition (APST).

APST allows an SSD to automatically switch between
power states to reduce power consumption.

Disabling this feature was tested as a workaround.

## Solution

### Temporary Fix

I restarted the laptop, entered the GRUB boot menu
and pressed E to edit the boot configuration.

I added the following kernel parameter to the Linux
boot line:

```bash
nvme_core.default_ps_max_latency_us=0
```

I then pressed Ctrl + X to boot.

The Ubuntu installation was able to proceed.

### Post-Installation Issue

After installation, several system services failed
to start, including SSH and system logging.

I returned to the GRUB boot menu and applied the same
kernel parameter to the installed Ubuntu system.

Ubuntu successfully booted afterwards.

### Permanent Fix

To make the workaround persistent across reboots,
the following configuration changes are required.

Back up the GRUB configuration:

```bash
sudo cp /etc/default/grub /etc/default/grub.bak
```

Edit the configuration file:

```bash
sudo nano /etc/default/grub
```

Add the kernel parameter while preserving any
existing parameters:

```bash
GRUB_CMDLINE_LINUX="nvme_core.default_ps_max_latency_us=0"
```

Update GRUB:

```bash
sudo update-grub
```

Restart the system:

```bash
sudo reboot
```

## Verification

The following commands can be used to verify
the configuration and system status:

```bash
cat /proc/cmdline
lsblk
systemctl --failed
```

## Result

Ubuntu Server was successfully installed and booted
after applying the NVMe power management workaround.

Further SSD health checks are needed to confirm
long-term reliability and rule out hardware failure.

## Skills Developed

- Linux installation and administration
- Hardware troubleshooting
- Storage device identification
- Kernel log analysis
- GRUB bootloader configuration
- Linux kernel parameters
- System configuration management
- Technical documentation

## Reflection

This was my first major troubleshooting experience
while setting up my homelab.

I investigated the errors and tested a configuration
change that allowed Ubuntu to boot successfully.

This helped me better understand how hardware,
firmware and operating systems interact, as well as
the importance of investigating logs when troubleshooting
technical issues.

## Troubleshooting Evidence

### 1. Storage Detection Error
![SSD detection error](../../Screenshots/01-storage-detection-error.jpg)

### 2. NVMe Kernel Errors
![Kernel logs](../../Screenshots/02-kernel-logs.jpg)

### 3. Applying the Installation Workaround
![GRUB installation fix](../../Screenshots/03-grub-installation-fix.jpg)

### 4. Failed System Services
![Failed services](../../Screenshots/04-failed-system-services.jpg)

### 5. Troubleshooting the Installed System
![GRUB configuration](../../Screenshots/05-installed-grub-before-fix.jpg)

### 6. Successful Ubuntu Boot
![Ubuntu login with ACPI warnings](../../Screenshots/06-successful-boot-acpi-warnings.jpg)
