---
title: "Optimising a Sendspin audio player to run on 320 KiB of DRAM"
layout: post
tags: esphome, sendspin, home-assistant
date: 2026-12-05T12:25:48+00:00
updated:
# excerpt:
---

Happy 5th of December! Instead of Advent of Code, it's time to dive into what I've learnt getting Sendspin to work on super-cheap ESP32 boards.

## Cube Clock

A while back I repurposed an old talking clock called a Cube Clock into a Wi-Fi-connected ESPHome-based smart speaker. [Here's what it originally looked like](../assets/2026-12-01-cube-clock.png) (image credit to _Complete Care Shop_) and here's what it looks like now:

![Photo of the front of the my Cube Clock](../assets/2026-12-05-my-cube-clock-front.png)

![Photo of the rear of my Cube Clock, with electronics exposed](../assets/2026-12-05-my-cube-clock-back.png)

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

I can imagine why it would struggle to allocate a 1 MB buffer when I have at _most_ 320 KiB available. Fortunately, ESPHome has a couple knobs that I could tune to fix this.

## Squishing buffers

From the [ESPHome Sendspin docs](https://esphome.io/components/media_source/sendspin/):

> **buffer_size** (_Optional_, positive integer): The size of the audio buffer in bytes. Must be at least `25000`. Defaults to `1000000`.

Through some trail-and-error, I found that 30,000 bytes (30 KB) was the highest I could go while keeping enough headroom to let the Sendspin component start up correctly. This was on a TZT ESP32 Lite and ESPHome 2026.11.1, so YMMV if either of those variables change.

Of course, massively shrinking the buffer makes the speaker quite a bit more sensitive to blips in the Wi-Fi/audio streaming connection, but I managed to eliminate all the stuttering I observed with some other config changes (detailed below).

## The rest of the tweaks

### Sendspin sample rate

This defaults to 48 KHz, which is excessive for the frankly terrible speaker attached to my Cube Clock. I dropped it down to 32 KHz (and could probably go even further without it becoming the sound quality "bottleneck").

Reducing this means my shrunk-down buffer can store a bit more sound, as well as reducing the data rate required to have a steady stream over Wi-Fi.

### I²S speaker buffer duration

ESPHome also has a buffer on the I²S side:

> <strong>buffer_duration</strong> (<em>Optional</em>, <a href="https://esphome.io/guides/configuration-types/#time">Time</a>): The duration of the internal ring buffer. Larger values can reduce stuttering but uses more memory. Defaults to <code dir="auto">500ms</code>.

I reduced this to 100ms to free up more memory. I reckon this is less important than the Sendspin buffer at dampening network jitter, but I can't say for sure.

### I²S speaker timeout

I noticed with the smaller buffer, if the connection was slightly wobbly the speaker would start cutting out, playing only small chunks of audio every second or so.

Increasing the `timeout` option on the I²S speaker config to 5 seconds seemed to prevent this. My hypothesis is ESPHome is being too eager to close the I²S connection if it gets starved of audio data for a few deciseconds.

### Audio codec

> <strong>codecs</strong> (<em>Optional</em>, list of strings): The audio codecs advertised to the Sendspin server, in
> order of preference. Each entry is one of <code dir="auto">flac</code>, <code dir="auto">opus</code>, or <code dir="auto">pcm</code>. The list must include <code dir="auto">flac</code> or <code dir="auto">pcm</code>. Defaults to <code dir="auto">[flac, opus, pcm]</code>, or <code dir="auto">[flac, pcm]</code> when
> <code dir="auto">sample_rate</code> is not <code dir="auto">48000</code>, since <code dir="auto">opus</code> only supports 48 kHz audio.

This didn't require any configuration, as my music server sends FLAC-encoded audio to the ESP32 by default, which is more RAM-efficient than the uncompressed alternative (PCM).

Sendspin also supports Opus, which (being lossy) is even more space-efficient, but decoding it would require more CPU power (and RAM!) than my board can offer.

### Mono audio

Finally, my Cube Clock only has one speaker, so I set the I²S speaker's `channel` to `mono`. This means that only one channel of audio gets sent over Wi-Fi, which probably further helped avoid stuttering.

## Strategic ESP32 decisions

With all that said, if you're building a Sendspin project from scratch and you want it to be rock-solid, I'd recommend spending a few extra pounds on an ESP32-S3 board with a couple megabytes of PSRAM (which is actually what the Sendspin site recommends for a DIY project) - it'll save you the trial-and-error and you'll get a more powerful processor to boot.

The cheapest option I could find was [SuperMini ESP32-S3 on AliExpress](https://www.aliexpress.com/item/1005007785809540.html), which comes with 2 MB PSRAM and is currently £5. Be sure to select the S3 variant before purchasing!

### Enable PSRAM

This doesn't apply to my tiny 520 KiB ESP32, but when configuring Sendspin on my ESP32-S3 SuperMini, [enabling PSRAM](https://next.esphome.io/components/psram/) allowed me to have the full 1 MB audio buffer:

```yaml
psram:
  ignore_not_found: false
  mode: quad # my specific board uses quad mode, check yours
```

## Final notes

I hope this might help someone else setting up a low-end Sendspin client! Sendspin is an awesome protocol, and I had a lot of fun getting it to work. Maybe I'll even contribute some code to the ecosystem at some point.

### Full ESPHome YAML file

If you want to see the implementation of these tweaks, the full YAML code for my Cube Clock device is [on my GitHub](https://github.com/MMK21Hub/esphome-nodes/blob/a8ee821e0658969ee39ed6a5f3c0cc9f7bad14ff/tzt-lite.yaml) (or: [on git.slevel.xyz](https://git.slevel.xyz/mish/esphome-nodes/src/commit/a8ee821e0658969ee39ed6a5f3c0cc9f7bad14ff/tzt-lite.yaml)).

### Testing methodology

- I used [Music Assistant](https://www.music-assistant.io/) as my Sendspin server, which picked up my ESPHome device automatically and made it super easy to stream music to it
- My ESP32 devboard was a _[inhales]_ "_TZT ESP32 Lite V1.0.0 Wifi Bluetooth Development Board ESP32 ESP-32 REV1 CH340G MicroPython 4MB Micro/TYPE-C USB For Arduino_" from AliExpress (listing now a dead link)
- I used a PCM5102A I²S DAC ([AliExpress](https://www.aliexpress.com/item/1005006104038963.html)) to drive the speaker from the ESP32
