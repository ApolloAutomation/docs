---
title: The button and factory reset
description: Learn what each press of the Apollo MLED-1's button does, bring back the setup hotspot, give the button your own presets, and factory reset the MLED-1.
---
# The button and factory reset

<span class="difficulty lvl-1">Difficulty: Level 1</span>

The small button on your Apollo MLED-1 turns your strip on and off without a phone, and it's also your way back in if the MLED-1 ever loses its Wi-Fi. This guide covers what each press does, how to give it your own presets, and how to start over with a factory reset.

<!-- TODO(image): mled-1-button.png, the MLED-1 next to its USB-C port, with the button circled. -->

## What each press does

| Press | What happens |
| --- | --- |
| Short press | Turns the strip on or off. |
| Hold for about a second | Sets a random color. |
| Hold for 5 to 10 seconds, then let go | Opens the **Apollo MLED-1 Hotspot** so you can reach the MLED-1 without your Wi-Fi. |
| Hold for more than 10 seconds, then let go | Factory resets the MLED-1. Everything is erased. |

The hotspot and factory reset only happen when you let go, so count while you hold. The strip also changes to a random color after the first second, which is normal.

The button is also the MLED-1's boot button. Holding it while you plug in USB starts the MLED-1 in boot mode for the installer, which you only need if the installer can't connect. See [update or reflash the MLED-1](../troubleshooting/reflash.md#if-the-installer-cant-connect).

## Give the button your own presets

Make the button start your favorite looks instead.

1\. Save the presets you want. See [presets and playlists](presets-and-playlists.md).

2\. Open the WLED page and click **Config → Time & Macros**.

3\. Under **Button Action Presets**, pick a preset for **Short press**, **Long press**, and **Double press**. Leave one empty to keep its default action.

!!! warning "Don't set the same preset for all three"

    If **Short press**, **Long press**, and **Double press** all use the same preset, the button can't open the hotspot or factory reset the MLED-1 anymore.

4\. Click **Save**.

Double press does nothing until you give it a preset.

## Get back in with the hotspot

If you change your Wi-Fi name or password, the MLED-1 can't rejoin your network, and its hotspot opens on its own the next time it starts up. To open the hotspot without restarting, hold the button for 5 to 10 seconds and let go.

Then join **Apollo MLED-1 Hotspot** on your phone or computer and open <a href="http://4.3.2.1/" target="_blank" rel="noopener">http://4.3.2.1/</a> to enter your new Wi-Fi details. The steps are the same as in [getting started](../setup/getting-started.md#connect-to-your-network).

## Factory reset

A factory reset erases your Wi-Fi details, LED settings, segments, and presets, and brings back **Apollo MLED-1 Hotspot** so you can set the MLED-1 up again. The firmware itself stays installed.

!!! warning "Back up your presets first"

    Under **Config → Security & Updates → Backup & Restore**, click **Backup presets** and **Backup configuration** to save copies you can restore later.

Choose whichever way suits you:

=== "Button"

    1\. Press and hold the button for more than 10 seconds.

    2\. Let go. The MLED-1 erases its settings and restarts.

=== "WLED page"

    1\. Open **Config → Security & Updates**.

    2\. Tick **Factory reset**.

    3\. Click **Save**. The MLED-1 erases its settings and restarts.

=== "USB"

    Reflash the MLED-1 with **Erase device** ticked. Follow [update or reflash the MLED-1](../troubleshooting/reflash.md#update-or-reflash-over-usb).

After the reset, the strip is set back to 30 LEDs and the brightness limiter to 850 mA. Join **Apollo MLED-1 Hotspot** and follow [getting started](../setup/getting-started.md#connect-to-your-network) to set it up again. If you added it to Home Assistant, it reconnects once it's back on your Wi-Fi.

!!! success "Next step: sync your WLED lights"

    Got more than one MLED-1, or other WLED lights? Make them change together.

    [Sync WLED devices](sync-wled-devices.md){ .md-button .md-button--primary }

[Join our Discord if you need more help! :simple-discord:](https://link.apolloautomation.com/discord){ .md-button }
