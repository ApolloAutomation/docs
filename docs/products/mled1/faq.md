---
title: MLED-1 FAQ
description: Answers to common questions about the Apollo MLED-1 mini LED controller, from power and strip types to setup, updates, factory reset, and Homey.
---
# MLED-1 FAQ

Quick answers to the questions that come up most about the Apollo MLED-1. If yours isn't here, ask us on [Discord](https://link.apolloautomation.com/discord).

## What power and strips does the MLED-1 support?

The MLED-1 is rated for 5V and 3A, with one WAGO output for an addressable LED strip. Use a 5V strip, and see [wire up your LED strip](../setup/getting-started/#wire-up-your-led-strip) for the connections.

## Which pin drives my strip?

GPIO 13. The firmware already has it set, so leave **GPIO** at 13 under **Config → LED & Hardware**.

## My LEDs are the wrong color or only part of the strip lights up. How do I fix it?

WLED starts out set for a 30-LED **WS281x RGB** strip. Open **Config → LED & Hardware** and set the LED type, **Color Order**, and **Length** to match your strip. The full steps are in [set it up for your strip](../setup/getting-started/#set-it-up-for-your-strip).

## My strip looks dimmer than I expected. Why?

WLED's automatic brightness limiter starts at 850 mA. Under **Config → LED & Hardware**, set **Maximum PSU Current** to what your power supply delivers, up to the MLED-1's 3A rating.

## Why doesn't the MLED-1 light up when I plug it in?

The MLED-1 has no status LED, so the board itself stays dark. Check that it's working by joining its hotspot or opening its WLED page.

## What's the setup hotspot's password?

There isn't one. Until the MLED-1 is on your Wi-Fi, it broadcasts the open network **Apollo MLED-1 Hotspot**. Join it and open <a href="http://4.3.2.1/" target="_blank" rel="noopener">http://4.3.2.1/</a>.

Every MLED-1 that isn't on Wi-Fi yet uses the same hotspot name, so set up one at a time if you have several.

## Can I use the MLED-1 without Home Assistant or Wi-Fi?

Yes. Control it from the WLED page in any browser or the WLED app, with or without Home Assistant. Until it joins a Wi-Fi network, connect to **Apollo MLED-1 Hotspot** and open <a href="http://4.3.2.1/" target="_blank" rel="noopener">http://4.3.2.1/</a> to control it directly.

## Does the MLED-1 work with Homey?

Yes, with version 2.5.0 and later of the Apollo Automation app for Homey. The MLED-1 shows up as a light with on and off, brightness, and color, plus flow cards to set an effect, set a palette, or activate a preset saved on the MLED-1. Earlier versions of the app don't list the MLED-1, so update the app on your Homey first.

## How do I find the MLED-1 on my network?

Its hostname is `wled-` followed by the last six characters of its MAC address, unless you set your own during setup. See [find the IP address and hostname](../troubleshooting/find-ip-address-and-hostname/) for every way to find it.

## How do I update the firmware?

Use the [Apollo installer](https://install.apolloautomation.com/#/mled-1) over USB, or upload Apollo's update file from the MLED-1's WLED page over Wi-Fi. Both keep your settings. The **Auto update** button on WLED's update page can't fetch MLED-1 builds yet. See [update or reflash the MLED-1](../troubleshooting/reflash/).

## Can I put stock WLED on the MLED-1?

The MLED-1 runs Apollo's build of WLED 16.0.1, with the data pin and setup hotspot already set for this board. Its update page only accepts files built for the MLED-1, so a stock WLED file is turned away unless you tick **Ignore firmware validation**. We support Apollo's build, so stick with it unless you know what you're doing.

## How do I factory reset the MLED-1?

You have two options:

- **From the WLED page:** open **Config → Security & Updates**, tick **Factory reset**, and save. This erases all settings and presets, and the MLED-1 brings back **Apollo MLED-1 Hotspot** so you can set it up again.
- **Over USB:** reflash it with **Erase device** ticked, following [update or reflash the MLED-1](../troubleshooting/reflash/).

!!! tip "Back up your presets first"

    Under **Config → Security & Updates**, **Backup & Restore** saves your presets and configuration to files you can restore later.

## Where's the firmware source code?

The MLED-1 firmware is a modified version of WLED, open source under the EUPL-1.2. The source and every release are on [GitHub](https://github.com/ApolloAutomation/MLED-1).

## Who do I ask for help?

Ask Apollo, not the WLED project. The MLED-1's firmware isn't an official WLED release, so reach out on [Discord](https://link.apolloautomation.com/discord) or at support@apolloautomation.com.

[Get started with your MLED-1 :material-arrow-right:](../setup/getting-started/){ .md-button .md-button--primary }
