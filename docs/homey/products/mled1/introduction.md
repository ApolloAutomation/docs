---
title: MLED-1 introduction
description: Meet the Apollo MLED-1, a mini WLED controller for addressable LED strips that works with Homey through the Apollo Automation app.
---
# MLED-1 introduction

![The Apollo MLED-1, a small green circuit board with an ESP32 module, resting in the palm of a hand](/assets/mled-1-hero.jpg)

The Apollo MLED-1 is a mini LED controller for addressable LED strips. It runs Apollo's build of WLED, so you get WLED's effects, palettes, and presets from the moment it's on your Wi-Fi, and Homey adds it as a light through the Apollo Automation app.

!!! note "Needs version 2.5.0 of the Apollo Automation app"

    Homey support for the MLED-1 arrives in version 2.5.0 of the Apollo Automation app. Update the app on your Homey before you add your MLED-1.

**Small enough to hide:** The MLED-1 fits in the palm of your hand, with one WAGO output for your LED strip. Tuck it behind a TV, under a shelf, or inside a project box.

**WLED, set up for the MLED-1:** The firmware already knows which pin drives your strip and names its own setup hotspot, **Apollo MLED-1 Hotspot**. Pick your strip's type and length, and you're lighting it up.

**A light in Homey:** Switch it on and off, and change its brightness and color from the light tile. Flow cards set an effect, set a palette, or activate a preset saved on the MLED-1.

**Control it your way:** Use Homey, the WLED web page in any browser, or the WLED app for iPhone and Android. It all runs with local control: your home runs on your own network, and your devices keep working even if your internet goes down or Apollo goes away.

**Or run Luxio:** The MLED-1 is on the recommended controller list of [Luxio](https://luxio.lighting/), open source firmware for Wi-Fi LED strips by Emile Nijssen, who also founded Homey, with its own Luxio app for Homey. Flash it from your browser with Luxio Studio, and switch back to WLED with the Apollo installer anytime. See [flash Luxio on your MLED-1](../luxio/flash-luxio/).

![The Apollo MLED-1 in the palm of a hand, showing its WAGO LED output connector and USB-C port](/assets/mled-1-connector.jpg)

## Product details

| Spec | Detail |
| --- | --- |
| **Rating** | 5V, 3A |
| **LED output** | One WAGO connector for an addressable LED strip, with data on GPIO 13 |
| **Microcontroller** | ESP32-PICO-MINI-02 with 8MB flash |
| **Connectivity** | Wi-Fi |
| **Setup** | Improv over USB serial from the Apollo installer, plus the open **Apollo MLED-1 Hotspot** at `4.3.2.1` |
| **Status LED** | None. The board stays dark until your strip lights up. |
| **Button** | **BOOT**, on the circuit board inside the case, next to the USB-C port. Take the cover off to reach it. Hold it while you plug in to put the MLED-1 in [boot mode](../troubleshooting/boot-mode/). |
| **Homey** | Apollo Automation app, version 2.5.0 and later |
| **Firmware** | Apollo's build of WLED, open source under the EUPL-1.2. Source on [GitHub](https://github.com/ApolloAutomation/MLED-1). |
| **Other firmware** | [Luxio](https://luxio.lighting/), with Data Pin 13. See [flash Luxio on your MLED-1](../luxio/flash-luxio/). |

!!! tip "Ask Apollo for help, not the WLED project"

    The MLED-1's firmware is a modified version of WLED and isn't an official WLED release. If something isn't working, reach out to us on [Discord](https://link.apolloautomation.com/discord) and we'll help you sort it out.

[Get started with your MLED-1 :material-arrow-right:](../setup/getting-started/){ .md-button .md-button--primary }
[Join our Discord if you need more help! :simple-discord:](https://link.apolloautomation.com/discord){ .md-button }
