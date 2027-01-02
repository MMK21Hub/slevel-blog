---
title: Prodesk
layout: page
---

**Prodesk** is my second Proxmox node. It is a HP ProDesk 400 G4 Mini PC.

## Pages

_No subpages._

## Hardware

- CPU: Intel(R) Core(TM) i5-8500T CPU @ 2.10GHz
- RAM: 8 GB Samsung 2666 MT/s DDR4
- Networking: Gigabit Ethernet, connected to a Gigabit switch

### Storage

- `nvme0n1` - 256 GB Toshiba PCIe Gen3 x2 NVMe SSD, used for the OS, ISO storage, and VM disk storage
- `sda` - 275 GB Crucial 2.5-inch SATA SSD, currently unused

## Software

### OS

Tau runs **Proxmox VE**, based on Debian 13.

### Virtual machines

- `nixy`, which runs `files.slevel.xyz` (which is currently down)
