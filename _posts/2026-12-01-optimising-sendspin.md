---
title: "Optimising a Sendspin audio player to run on 320 KiB of DRAM"
layout: post
tags: esphome, sendspin, home-assistant
date:
updated:
# excerpt:
---

Happy 1st of December! Instead of Advent of Code, it's blog post time.

## Cube Clock

A while back I repurposed an old talking clock called a Cube Clock into a Wi-Fi-connected ESPHome-based smart speaker. [Here's what it originally looked like](../assets/2026-12-01-cube-clock.png) (image credit to _Complete Care Shop_) and here's what it looks like now:

[TODO insert image here]

## Sendspin

This project originally used ESPHome's native API to expose a "media player" to my Home Assistant instance, but the Hot New Thing now is the [Sendspin protocol](https://www.sendspin-audio.com/) (an open standard for audio casting with synced playback, album art, etc, made by the people behind Home Assistant). It's supported on ESPHome through the [Sendspin Media Source](https://esphome.io/components/media_source/sendspin/) component, so upgrading my speaker should just require pasting a few lines of config from the documentation, _right_?

## The 320 KiB issue

It looks like Sendspin is a _relatively_ heavy component for a standard ESP32, which has 520 KiB of internal RAM, of which 320 KiB can be allocated for data (i.e. DRAM. the rest is IRAM, or Instruction RAM).

This led to some wonderful error messages in the logs and me wondering why Sendspin wasn't working at all:

```none
[D][esp-idf:000]: E (242) sendspin.ring_buffer: Failed to allocate 1000000 bytes for ring buffer
[D][esp-idf:000]: E (243) sendspin.sync_task: Couldn't create encoded audio ring buffer.
[D][esp-idf:000]: E (243) sendspin.player: Failed to initialize sync task
[E][sendspin.hub:055]: Failed to start Sendspin server
[E][component:284]: sendspin was marked as failed
[E][component:405]: sendspin set Error flag: unspecified
[E][sendspin.media_source:019]: Failed to get player role from hub
[E][component:284]: sendspin.media_source was marked as failed
[E][component:405]: sendspin.media_source set Error flag: unspecified
```

> Failed to allocate 1000000 bytes for ring buffer

I can imagine why it would struggle to allocate a 1 MB buffer when I have at _most_ 320 KiB available.
