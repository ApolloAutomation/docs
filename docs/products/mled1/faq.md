---
title: MLED-1 FAQ
description: Answers to common questions about the Apollo MLED-1 mini LED controller, from power and strip types to setup, updates, factory reset, and Homey.
---
# MLED-1 FAQ

Quick answers to the questions that come up most about the Apollo MLED-1. If yours isn't here, ask us on [Discord](https://link.apolloautomation.com/discord).

## What power and strips does the MLED-1 support?

The MLED-1 is rated for 5V and 3A, with one WAGO output for a 5V addressable LED strip with a single data line, such as WS2812B, 5V WS2811, or SK6812. 12V and 24V strips, and strips with a separate clock wire, need a different controller. See [set up your LED strip](setup/led-strip.md) for the connections and settings.

## Which pin drives my strip?

GPIO 13. The firmware already has it set, so leave **GPIO** at 13 under **Config → LED & Hardware**.

## My LEDs are the wrong color or only part of the strip lights up. How do I fix it?

WLED starts out set for a 30-LED **WS281x RGB** strip. Open **Config → LED & Hardware** and set the LED type, **Color Order**, and **Length** to match your strip. The full steps, including a table for swapped colors, are in [set up your LED strip](setup/led-strip.md#set-the-led-count-type-and-color-order).

## My strip looks dimmer than I expected. Why?

WLED's automatic brightness limiter starts at 850 mA. Under **Config → LED & Hardware**, set **Maximum PSU Current** to what your power supply delivers, up to the MLED-1's 3A rating (3000 mA). See [set the brightness limiter](setup/led-strip.md#set-the-brightness-limiter).

## How many LEDs can I connect?

As many as your strip has, up to WLED's recommended 800 per output. The 3A rating is about current, not LED count: at full white, a WS2812B LED draws up to about 55 mA, so 3A covers about 50 LEDs at full white brightness. The brightness limiter dims a longer strip only as much as it needs to stay within the rating, and most colors and effects draw far less than full white. See [what 5V 3A means for your strip](setup/led-strip.md#what-5v-3a-means-for-your-strip).

## Why doesn't the MLED-1 light up when I plug it in?

The MLED-1 has no status LED, so the board itself stays dark. Check that it's working by joining its hotspot or opening its WLED page.

## What's the setup hotspot's password?

There isn't one. Until the MLED-1 is on your Wi-Fi, it broadcasts the open network **Apollo MLED-1 Hotspot**. Join it and open <a href="http://4.3.2.1/" target="_blank" rel="noopener">http://4.3.2.1/</a>.

Every MLED-1 that isn't on Wi-Fi yet uses the same hotspot name, so set up one at a time if you have several.

## Can I use the MLED-1 without Home Assistant or Wi-Fi?

Yes. Control it from the WLED page in any browser or the WLED app, with or without Home Assistant. Until it joins a Wi-Fi network, connect to **Apollo MLED-1 Hotspot** and open <a href="http://4.3.2.1/" target="_blank" rel="noopener">http://4.3.2.1/</a> to control it directly. See [use the MLED-1 without Wi-Fi](setup/use-without-wifi.md), which also covers putting a password on the hotspot.

## Can I use a remote?

Yes, a <a href="https://www.amazon.com/dp/B091TGDS6F" target="_blank" rel="noreferrer nofollow noopener">WizMote</a>. It talks to the MLED-1 over ESP-NOW, so it works without Home Assistant or a phone: on and off, brightness, night mode, and four buttons that run presets 1 to 4. See [add a WizMote remote](addons/wizmote-remote.md).

## Can the MLED-1 react to music?

Not on its own. WLED's sound-reactive effects, marked with ♪ or ♫ in the effect list, need sound data, and the MLED-1 has no microphone built in. Those effects sit still or barely move, so pick one without the music notes instead. In Home Assistant, leave the **Audio reactive** switch off.

## Does the MLED-1 work with Homey?

Yes, with version 2.5.0 and later of the Apollo Automation app for Homey. The MLED-1 shows up as a light with on and off, brightness, and color, plus flow cards to set an effect, set a palette, or activate a preset saved on the MLED-1. Earlier versions of the app don't list the MLED-1, so update the app on your Homey first.

## Why do Preset and Playlist show Unavailable in Home Assistant?

They stay **Unavailable** until you save a preset (or playlist) on the MLED-1. Save one from the **Presets** tab on the WLED page and they come alive. See [presets and playlists](examples/presets-and-playlists.md).

## What does the button do?

The button is tiny and sits inside the case, so you take the cover off to reach it. A short press turns the strip on or off. Holding it for 5 to 10 seconds and letting go opens the setup hotspot, and holding it for more than 10 seconds factory resets the MLED-1. See [the button and factory reset](examples/button-and-factory-reset.md).

## How do I find the MLED-1 on my network?

Its hostname is `wled-` followed by the last six characters of its MAC address, unless you set your own during setup. See [find the IP address and hostname](troubleshooting/find-ip-address-and-hostname.md) for every way to find it.

## How do I update the firmware?

Use the [Apollo installer](https://install.apolloautomation.com/#/mled-1) over USB, or upload Apollo's update file from the MLED-1's WLED page over Wi-Fi. Both keep your settings, and so does the **Firmware** update in Home Assistant. From firmware 16.0.2, the **Auto update** button on WLED's update page works too. See [update or reflash the MLED-1](troubleshooting/reflash.md).

## The installer can't find my MLED-1. What do I do?

Try a different USB cable first, since many cables only carry power, and close any other browser tab or app that's connected to the MLED-1. If no serial port shows up, put the MLED-1 in [boot mode](troubleshooting/boot-mode.md) and try again.

## Can I put stock WLED on the MLED-1?

The MLED-1 runs Apollo's firmware 16.0.2, built on WLED 16.0.1, with the data pin and setup hotspot already set for this board. Its update page only accepts files built for the MLED-1, so a stock WLED file is turned away unless you tick **Ignore firmware validation**. We support Apollo's build, so stick with it unless you know what you're doing.

## Can I use Luxio instead of WLED?

Yes. The MLED-1 is on the recommended controller list of [Luxio](https://luxio.lighting/), open source firmware for Wi-Fi LED strips with its own apps for iPhone and Android, an app for Homey, an integration for Home Assistant, and Matter support. You flash it from your browser with Luxio Studio and set **Data Pin** to 13 during setup. Luxio replaces WLED, so your WLED settings and presets don't carry over, and the Apollo installer puts WLED back whenever you like. See [flash Luxio on your MLED-1](luxio/flash-luxio.md) and [use Luxio](luxio/use-luxio.md).

Luxio is a third-party project, so help with Luxio comes from the [Luxio project on GitHub](https://github.com/luxio-lighting). We support the MLED-1 hardware and its WLED firmware.

## How do I factory reset the MLED-1?

You have three options:

- **From the WLED page:** open **Config → Security & Updates**, tick **Factory reset**, and save.
- **Over USB:** reflash it with **Erase device** ticked, following [update or reflash the MLED-1](troubleshooting/reflash.md). This also installs fresh firmware.
- **With the button:** take the cover off to reach it, hold it for more than 10 seconds, then let go.

Each one erases all settings and presets, and the MLED-1 brings back **Apollo MLED-1 Hotspot** so you can set it up again. See [the button and factory reset](examples/button-and-factory-reset.md#factory-reset).

!!! tip "Back up your presets first"

    Under **Config → Security & Updates**, **Backup & Restore** saves your presets and configuration to files you can restore later.

## Where's the firmware source code?

The MLED-1 firmware is a modified version of WLED, open source under the EUPL-1.2. The source and every release are on [GitHub](https://github.com/ApolloAutomation/MLED-1).

## Who do I ask for help?

Ask Apollo, not the WLED project. The MLED-1's firmware isn't an official WLED release, so reach out on [Discord](https://link.apolloautomation.com/discord) or at support@apolloautomation.com.

[Get started with your MLED-1 :material-arrow-right:](setup/getting-started.md){ .md-button .md-button--primary }
[Everything your MLED-1 can do](examples/everything-mled1-can-do.md){ .md-button }
