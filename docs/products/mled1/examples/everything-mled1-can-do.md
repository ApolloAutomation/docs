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
| [WLED app](wled-app.md) | Control the MLED-1 from your phone. |
| [Button and factory reset](button-and-factory-reset.md) | Learn what the button does and how to start over. |
| [Sync WLED devices](sync-wled-devices.md) | Make several MLED-1s, or any WLED lights, change together. |
| [Update or reflash](../troubleshooting/reflash.md) | Install the latest firmware over Wi-Fi or USB. |
| [Common problems](../troubleshooting/common-problems.md) | Fix wrong colors, a dim strip, or a missing hotspot. |
| [Find the IP address and hostname](../troubleshooting/find-ip-address-and-hostname.md) | Find the MLED-1 on your network. |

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
| Know why **Preset** and **Playlist** show **Unavailable** in Home Assistant | [Home Assistant](home-assistant.md#the-entities) |
| Control the strip from my phone without Home Assistant | [WLED app](wled-app.md) |
| Turn the strip on or off without a phone | [Button and factory reset](button-and-factory-reset.md) |
| Erase everything and start over | [Button and factory reset](button-and-factory-reset.md#factory-reset) |
| Make two strips match | [Sync WLED devices](sync-wled-devices.md) |
| Update the firmware | [Update or reflash](../troubleshooting/reflash.md) |

## What's on the main page

The WLED page has four tabs along the bottom (on a wide screen, they sit side by side):

| Tab | What it does |
| --- | --- |
| **Colors** | The color wheel, color slots, and palettes. |
| **Effects** | The effect list, with sliders for speed and intensity. |
| **Segments** | Parts of the strip that run their own color or effect. |
| **Presets** | Saved looks and playlists. |

Along the top, **Power** turns the strip on and off, the slider sets brightness, **Timer** fades the light out, **Sync** shares changes with other WLED lights, and **Config** opens the settings.

!!! success "Next step: set up your LED strip"

    Tell WLED about your strip so every LED lights in the right color, and set the brightness limiter for your power supply.

    [Set up your LED strip](../setup/led-strip.md){ .md-button .md-button--primary }

[Join our Discord if you need more help! :simple-discord:](https://link.apolloautomation.com/discord){ .md-button }
