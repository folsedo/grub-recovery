# grub-recovery
vm-deployment-from-template-lab/

├── README.md
├── commands/
│   └── setup_and_validation.sh
├── notes/
│   └── troubleshooting.md
└── screenshots/
    └── vm-console-grub.png

==================== README.md ====================

# VM Deployment from Template & Root Recovery Lab

## Overview

This project demonstrates deploying a virtual machine from a VMware vSphere template, configuring hardware, troubleshooting boot access, and recovering root access using GRUB.

## Objective

Deploy a VM using a template, gain administrative access, configure system identity and networking, and validate system functionality.

## Technologies Used

- VMware vSphere
- Linux (CentOS/RHEL)
- GRUB Bootloader
- Networking (Static IP)
- System Administration Tools

## Setup Process

Deploy Virtual Machine:

- Select template: YT-DEV-WEBSERVER-TEMPLATE
- Choose cluster (resource-managed deployment)
- Select datastore
- Customize hardware (CPU, RAM, disk if required)

Power On & Access Console:

- Launch VM console
- Observe boot process
- Identify pre-installed OS from template

Root Access Recovery:

- Reboot VM
- Press `e` on kernel
- Append:
  rd.break

- Boot with:
  Ctrl + X

Reset Root Password:

mount -o remount,rw /sysroot
chroot /sysroot
passwd

Fix SELinux and reboot:

touch /.autorelabel
exit
exit

## System Configuration

Set hostname:

hostnamectl set-hostname dev-performance-<initials>.procore.prod1

Configure static IP:

nmcli con mod <connection> ipv4.addresses <IP/CIDR>
nmcli con mod <connection> ipv4.gateway <GATEWAY>
nmcli con mod <connection> ipv4.dns <DNS>
nmcli con mod <connection> ipv4.method manual
nmcli con up <connection>

## Verification

Check system identity:
hostnamectl

Check IP:
ip a

Test connectivity:
ping -c 4 8.8.8.8

Check routes:
ip route

Check services:
systemctl status

Check disk:
df -h

## Outcome

Successfully deployed a VM from template, recovered root access, configured system identity and networking, and validated system functionality.

## Troubleshooting

- VM failed to power on due to cluster resource issues
- Network adapter initially disconnected
- Unknown root credentials from template
- Boot interruption required for password reset

## Author

Farrell L. Shelton

==================== commands/setup_and_validation.sh ====================

#!/bin/bash

# Check hostname
hostnamectl

# Check IP configuration
ip a

# Check routing table
ip route

# Test internet connectivity
ping -c 4 8.8.8.8

# Check memory usage
free -h

# Check CPU info
lscpu

# Monitor system
top

# Check running processes
ps aux | head

# Check disk usage
df -h

# Check services
systemctl status

==================== notes/troubleshooting.md ====================

# Troubleshooting Notes

## Issue: VM would not power on

Cause:
- Cluster resource allocation or host availability issue

Fix:
- Waited for DRS to assign host
- Verified cluster health

## Issue: Network adapter disconnected

Cause:
- Adapter not connected at boot

Fix:
- Enabled:
  Connect at power on
- Verified active connection

## Issue: No root access

Cause:
- Template pre-configured OS with unknown credentials

Fix:
- Used GRUB:
  rd.break
- Reset password using chroot method

## Issue: Boot stuck in GRUB edit mode

Cause:
- Accidental key press (e)

Fix:
- Pressed ESC and rebooted normally

## Issue: No connectivity after boot

Cause:
- No static IP configured

Fix:
- Configured using nmcli
- Verified with ping

==================== GIT COMMANDS ====================

git init
git add .
git commit -m "VM Deployment from Template with Root Recovery and System Configuration"
git branch -M main
git remote add origin <your-repo-link>
git push -u origin main
