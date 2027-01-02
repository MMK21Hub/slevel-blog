---
title: Megabase
layout: page
---

**Megabase** is my main Proxmox node. It is an Acer Veriton N4640G mini PC (asset ID 000-010) with an Intel i3-7100T CPU and 16 GB of RAM.

## Pages

_No subpages._

## Hardware

- CPU: 4 x Intel(R) Core(TM) i3-7100T CPU @ 3.40GHz (1 Socket)
- RAM: 16 GB DDR4 (upgraded from 4 GB, which was a _bit_ tight for Proxmox + VMs) + 4 GB swap
- Networking: Gigabit Ethernet, connected to a Gigabit switch
- WiFi (unused) and Bluetooth (used by Home Assistant)

![Graph of historical RAM usage](megabase-ram-2026.png)

### Storage

- `sda` - 128 GB SK Hynix M.2 SATA SSD, used for the Proxmox OS, and storage of some VM disks and ISOs
- `sdb` - 1 TB Crucial MX500 2.5-inch SATA SSD, used to store the VM disks for tau (`vm-where` LVM volume) and some ISOs
- `sdc` - 500 GB 2.5-inch SATA SSD, used as extra physical storage for `vm-where`
  - This is because tau has ~1TB allocated to it, and `vm-where` doesn't take up all of the MX500 disk
  - I plan to replace these two with a single 2 TB drive for better reliability and more space for Immich, but storage prices do be high right now

## Software

### OS

Tau runs **Proxmox VE**, based on Debian 13.

### Virtual machines

- [tau](../tau/index.md)
