---
title: Everything your MLED-1 can do
description: Find the right guide for every Apollo MLED-1 feature, from first setup and your LED strip to effects, segments, presets, Home Assistant, the WLED app, sync, and updates.
---
# Everything your MLED-1 can do

<span class="difficulty lvl-1">Difficulty: Level 1</span>

Your Apollo MLED-1 runs Apollo's build of WLED, so one small board gives your LED strip colors, effects, palettes, segments, presets, and playlists, all with local control: your home runs on your own network, and your devices keep working even if your internet goes down or Apollo goes away. This page lists every feature with a link to its own short guide.

!!! note "Before you start"

    Get your MLED-1 on your Wi-Fi first. The [getting started guide](../setup/getting-started.md) walks you through it in a few minutes.

Most of what you'll do happens on the MLED-1's own WLED page. Open it in any browser at the MLED-1's address, or in the WLED app:

![The MLED-1's WLED page with the color wheel, brightness slider, and the Colors, Effects, Segments, and Presets tabs along the bottom](/assets/mled-1-colors-tab.png){ .phone-media }

## All MLED-1 guides

| Guide | What you'll do |
| --- | --- |
| [Getting started](../setup/getting-started.md) | Join the setup hotspot or use the Apollo installer, and put the MLED-1 on your Wi-Fi. |
| [Set up your LED strip](../setup/led-strip.md) | Wire your strip, set its LED count, type, and color order, and set the brightness limiter for the MLED-1's 5V 3A rating. |
| [Colors, effects, and palettes](colors-and-effects.md) | Pick a color, run an effect, change its speed, and color it with a palette. |
| [Segments](segments.md) | Split one strip into parts that each run their own color or effect. |
| [Presets and playlists](presets-and-playlists.md) | Save a look you like, then cycle through several on a timer. |
| [Home Assistant](home-assistant.md) | Add the MLED-1 through the WLED integration, learn each entity, and build an automation. |
| [Home Assistant alerts](home-assistant-alerts.md) | Blink the strip when a door opens, or color it by a sensor reading. |
| [WLED app](wled-app.md) | Control the MLED-1 from your phone. |
| [Button and factory reset](button-and-factory-reset.md) | Learn what the button does and how to start over. |
| [Sync WLED devices](sync-wled-devices.md) | Make several MLED-1s, or any WLED lights, change together. |
| [Use without Wi-Fi](../setup/use-without-wifi.md) | Control the strip from the MLED-1's own hotspot, and put a password on it. |
| [WizMote remote](../addons/wizmote-remote.md) | Pair a WizMote for on and off, brightness, and four presets. |
| [Update or reflash](../troubleshooting/reflash.md) | Install the latest firmware over Wi-Fi or USB. |
| [Common problems](../troubleshooting/common-problems.md) | Fix wrong colors, a dim strip, or a missing hotspot. |
| [Find the IP address and hostname](../troubleshooting/find-ip-address-and-hostname.md) | Find the MLED-1 on your network. |
| [Boot mode](../troubleshooting/boot-mode.md) | Put the MLED-1 in boot mode when the installer can't connect. |
| [Teardown and reassembly](../troubleshooting/teardown.md) | Open the case to reach the circuit board, and put it back together. |
| [Flash Luxio](../luxio/flash-luxio.md) | Swap WLED for Luxio, open source firmware with its own apps, from your browser. |
| [Use Luxio](../luxio/use-luxio.md) | Control Luxio from its apps, Homey, Home Assistant, or Matter, and go back to WLED. |

## Which guide do I need?

| I want to... | Go to |
| --- | --- |
| Get a new MLED-1 on my Wi-Fi | [Getting started](../setup/getting-started.md) |
| Fix colors that look wrong, or LEDs that stay dark at the end of the strip | [Set up your LED strip](../setup/led-strip.md) |
| Make the strip brighter, or understand what 5V 3A means for my strip | [Set up your LED strip](../setup/led-strip.md#set-the-brightness-limiter) |
| Run a rainbow, fire, or twinkle effect | [Colors, effects, and palettes](colors-and-effects.md) |
| Fade the light out over a set time | [Colors, effects, and palettes](colors-and-effects.md#fade-out-with-the-timer) |
| Light half the strip one color and half another | [Segments](segments.md) |
| Save a look and bring it back with one tap | [Presets and playlists](presets-and-playlists.md) |
| Cycle through several looks on a timer | [Presets and playlists](presets-and-playlists.md#build-a-playlist) |
| Turn the strip on at sunset from Home Assistant | [Home Assistant](home-assistant.md#example-turn-the-strip-on-at-sunset) |
| Blink the strip when a door opens | [Home Assistant alerts](home-assistant-alerts.md) |
| Know why **Preset** and **Playlist** show **Unavailable** in Home Assistant | [Home Assistant](home-assistant.md#the-entities) |
| Control the strip from my phone without Home Assistant | [WLED app](wled-app.md) |
| Turn the strip on or off without a phone | [WizMote remote](../addons/wizmote-remote.md) |
| Use the strip somewhere with no Wi-Fi | [Use without Wi-Fi](../setup/use-without-wifi.md) |
| Erase everything and start over | [Button and factory reset](button-and-factory-reset.md#factory-reset) |
| Make two strips match | [Sync WLED devices](sync-wled-devices.md) |
| Update the firmware | [Update or reflash](../troubleshooting/reflash.md) |
| Try Luxio instead of WLED | [Flash Luxio](../luxio/flash-luxio.md) |
| Add the MLED-1 to Apple Home or Google Home with Matter | [Use Luxio](../luxio/use-luxio.md#matter) |
| Go back to WLED after Luxio | [Use Luxio](../luxio/use-luxio.md#go-back-to-wled) |

## What's on the main page

The WLED page has four tabs along the bottom (on a wide screen, they sit side by side):

![The MLED-1's WLED page on a computer, with Power, Timer, Sync, Peek, Info, Config, and PC Mode along the top, the brightness slider on the right, and the color wheel, Effect mode, Segments, and Presets columns side by side](/assets/mled-1-wled-ui-desktop.png)

| Tab | What it does |
| --- | --- |
| **Colors** | The color wheel, color slots, and palettes. |
| **Effects** | The effect list, with sliders for speed and intensity. |
| **Segments** | Parts of the strip that run their own color or effect. |
| **Presets** | Saved looks and playlists. |

Along the top, **Power** turns the strip on and off, the slider sets brightness, **Timer** fades the light out, **Sync** shares changes with other WLED lights, **Info** shows the firmware version and **Reboot WLED**, and **Config** opens the settings.

## Going further

The MLED-1 runs WLED 16.0.1 with Apollo's changes for this board, so the official WLED documentation applies to it too. A few places to dig deeper:

- **The <a href="https://kno.wled.ge/" target="_blank" rel="noreferrer nofollow noopener">WLED documentation</a>** explains every setting, effect, and palette in depth.
- **The <a href="https://kno.wled.ge/interfaces/json-api/" target="_blank" rel="noreferrer nofollow noopener">JSON API</a>** lets scripts and other apps control the MLED-1 over your network, with the same options as the WLED page. Open `http://<your-mled1-address>/json/state` in a browser to see the strip's state right now.
- **[Segments](segments.md)** split one strip into parts. Each segment gets its own light in Home Assistant, which makes a few LEDs at one end a handy [status light](home-assistant-alerts.md#color-the-strip-by-a-sensor-reading).
- **Power** is the limit on long strips, not LED count. [What 5V 3A means for your strip](../setup/led-strip.md#what-5v-3a-means-for-your-strip) explains how the brightness limiter keeps the MLED-1 within its rating.

!!! tip "Ask Apollo for help, not the WLED project"

    The MLED-1's firmware isn't an official WLED release. If something isn't working, reach out to us on [Discord](https://link.apolloautomation.com/discord) and we'll help you sort it out.

!!! success "Next step: set up your LED strip"

    Tell WLED about your strip so every LED lights in the right color, and set the brightness limiter for your power supply.

    [Set up your LED strip](../setup/led-strip.md){ .md-button .md-button--primary }

[Join our Discord if you need more help! :simple-discord:](https://link.apolloautomation.com/discord){ .md-button }
