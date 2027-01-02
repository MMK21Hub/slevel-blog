---
title: Tau
layout: page
---

**Tau** is an Ubuntu Server VM that hosts some services using Docker Compose, similarly to my [RPi](../rpi). I've been deploying some new services to Tau, as the Pi's 4 GB of RAM is beginning to get a bit overwhelmed!

## Pages

- [Deployment guide](./deployment-guide) (steps for deploying all the software onto a fresh machine)

## History

`tau` used to be called `pi5`, because its software ran on a Raspberry Pi 5. In April 2026, I upgraded it to running on a mini PC (within a Proxmox VM) for better performance (and to pass my Pi on to my friend). I named the new VM `tau`, because 2π is of course the successor to π.

## Services

### Internal

- Alloy - for forwarding Docker container logs to my central Loki instance
- Caddy - reverse proxy
  - serves as a hot backup for Caddy running on rpi
- Beszel - lightweight system monitoring. I much prefer Netdata but I wanted to try it out.

### Homelab services

<!-- - VictoriaMetrics - Redundant VM coming soon -->

- Blackbox Exporter - provides black-box "is this website up?" monitoring for my Grafana stack
  - There is a matching one on rpi (having two monitors helps me tell if a site is _really_ down)

### Personal/LAN services

- Librespeed - simple tool for speed tests on the local network
- ArchiveBox - for my personal internet archival needs
- Home Assistant - it's Home Assistant!
- Homebox - asset tracking for my mini PCs and PC components
- Immich - photo library
- Navidrome
- Music Assistant
- Scanopy - network diagram mapper
- slskd - Soulseek music downloads away from home
- T3 Code - a container and interface for running AI agents
- Terraria server - Terraria for my friends
- Wireguard - remote access to my network for devices that can't use Tailscale

### Public

- Forgejo - git forge ([git.slevel.xyz](https://git.slevel.xyz))

## Hardware

Tau exists in my Proxmox cluster, on the `megabase` node. It has allocated to it:

- 4 virtual CPU cores (lots of cores is helpful for Immich's ML features)
- 4 GiB RAM (again, so that Immich can run its ML models)

### Storage

Tau has a 931 GiB virtual disk, on the `vm-where` LVM-Thin storage, backed by a Crucial MX500 1TB SATA SSD.

Note that due to storage constraints, the `vm-where` pool is currently also using a second SSD for some extra capacity. I plan to replace this setup with a single 2 TB SSD in the near future.

![Graph of storage, showing "used size" steadily climbing up and "total size" occasionally jumping up when I resize the volume to make space](vm-where-usage-2026.png)

## Software

### OS

Tau runs **Ubuntu Server 26.04**.

### Docker containers

Tau's Docker Compose configs are public and available on [my Forgejo](https://git.slevel.xyz/mish/tau-docker) or [GitHub](https://github.com/MMK21Hub/tau-docker).
