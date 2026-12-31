---
title: MLED-1 introduction
description: Meet the Apollo MLED-1, a mini WLED controller for addressable LED strips that works with Home Assistant through the WLED integration.
---
# MLED-1 introduction

![The Apollo MLED-1, a small green circuit board with an ESP32 module, resting in the palm of a hand](/assets/mled-1-hero.jpg)

The Apollo MLED-1 is a mini LED controller for addressable LED strips. It runs Apollo's build of WLED, so you get WLED's effects, palettes, and presets from the moment it's on your Wi-Fi, and Home Assistant picks it up through the WLED integration.

<!-- TODO(video): mled-1-strip-effects.mp4, an LED strip on a shelf driven by the MLED-1, changing from warm white to a slow rainbow and then a twinkle effect. -->

**Small enough to hide:** The MLED-1 fits in the palm of your hand, with one WAGO output for your LED strip. Tuck it behind a TV, under a shelf, or inside a project box.

**WLED, set up for the MLED-1:** The firmware already knows which pin drives your strip and names its own setup hotspot, **Apollo MLED-1 Hotspot**. Pick your strip's type and length, and you're lighting it up.

**Control it your way:** Use the WLED web page in any browser, the WLED app for iPhone and Android, Home Assistant, or Homey through the Apollo Automation app (version 2.5.0 and later). It all runs with local control: your home runs on your own network, and your devices keep working even if your internet goes down or Apollo goes away.

**Wi-Fi setup over USB:** Flash the firmware and put the MLED-1 on your Wi-Fi in one go from the Apollo installer in your browser. No hotspot needed.

**Everything WLED does:** Effects and palettes, segments that split one strip into parts, presets and playlists, a fade-out timer, and sync between WLED lights. [Everything your MLED-1 can do](examples/everything-mled1-can-do.md) has a short guide for each.

**Or run Luxio:** The MLED-1 is on the recommended controller list of [Luxio](https://luxio.lighting/), open source firmware for Wi-Fi LED strips that works with the Luxio apps, Homey, Home Assistant, and Matter. Flash it from your browser with Luxio Studio, and switch back to WLED with the Apollo installer anytime. See [flash Luxio on your MLED-1](luxio/flash-luxio.md).

![The Apollo MLED-1 in the palm of a hand, showing its WAGO LED output connector and USB-C port](/assets/mled-1-connector.jpg)

## Product details

| Spec | Detail |
| --- | --- |
| **Rating** | 5V, 3A, with WLED's brightness limiter set to 850 mA out of the box |
| **LED output** | One WAGO connector for an addressable LED strip, with data on GPIO 13 |
| **Microcontroller** | ESP32-PICO-MINI-02 with 8MB flash |
| **Connectivity** | Wi-Fi |
| **Setup** | Improv over USB serial from the Apollo installer, plus the open **Apollo MLED-1 Hotspot** at `4.3.2.1` |
| **Status LED** | None. The board stays dark until your strip lights up. |
| **Button** | **BOOT**, on the circuit board inside the case, next to the USB-C port. Take the cover off to reach it. Used for boot mode, and by WLED for on and off, random color, setup hotspot, and factory reset. See [the button](examples/button-and-factory-reset.md). |
| **Default strip setup** | 30 **WS281x RGB** LEDs, **GRB** color order. Change it to match your strip in [set up your LED strip](setup/led-strip.md). |
| **Home Assistant** | WLED integration. See [Home Assistant](examples/home-assistant.md). |
| **Homey** | Apollo Automation app, version 2.5.0 and later |
| **Firmware** | Apollo's firmware 16.0.2, built on WLED 16.0.1 and open source under the EUPL-1.2. Source on [GitHub](https://github.com/ApolloAutomation/MLED-1). |
| **Other firmware** | [Luxio](https://luxio.lighting/), with Data Pin 13. See [flash Luxio on your MLED-1](luxio/flash-luxio.md). |

!!! tip "Ask Apollo for help, not the WLED project"

    The MLED-1's firmware is a modified version of WLED and isn't an official WLED release. If something isn't working, reach out to us on [Discord](https://link.apolloautomation.com/discord) and we'll help you sort it out.

[Get started with your MLED-1 :material-arrow-right:](setup/getting-started.md){ .md-button .md-button--primary }
[Everything your MLED-1 can do](examples/everything-mled1-can-do.md){ .md-button }
[Read the MLED-1 FAQ](faq.md){ .md-button }
[Join our Discord if you need more help! :simple-discord:](https://link.apolloautomation.com/discord){ .md-button }
