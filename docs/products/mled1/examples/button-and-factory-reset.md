---
title: The button and factory reset
description: Learn what each press of the Apollo MLED-1's button does, bring back the setup hotspot, give the button your own presets, and factory reset the MLED-1.
---
# The button and factory reset

<span class="difficulty lvl-1">Difficulty: Level 1</span>

Your Apollo MLED-1 has one small button on the circuit board inside its case. WLED uses it to turn your strip on and off, open the setup hotspot, and factory reset. This guide covers how to reach it, what each press does, how to give it your own presets, and how to start over with a factory reset.

## Reach the button

The button is tiny, and the case covers it. It's marked **BOOT** and sits on the circuit board next to the USB-C port. For everyday control, use the WLED page, the WLED app, or Home Assistant instead.

![The MLED-1 circuit board out of its case, with an arrow pointing to the BOOT button below the USB-C port](/assets/mled-1-boot-button.jpg)

1\. Unplug the MLED-1 and take the cover off. See [teardown and reassembly](../troubleshooting/teardown.md).

2\. Plug the MLED-1 back in without touching the button, and give it a few seconds to start.

3\. Press the button with the tip of a small screwdriver. The board has power, so don't touch anything else on it.

4\. When you're done, unplug the MLED-1 and put the cover back on.

## What each press does

| Press | What happens |
| --- | --- |
| Short press | Turns the strip on or off. |
| Hold for about a second | Sets a random color. |
| Hold for 5 to 10 seconds, then let go | Opens the **Apollo MLED-1 Hotspot** so you can reach the MLED-1 without your Wi-Fi. |
| Hold for more than 10 seconds, then let go | Factory resets the MLED-1. Everything is erased. |

The hotspot and factory reset only happen when you let go, so count while you hold. The strip also changes to a random color after the first second, which is normal.

The button is also the MLED-1's boot button. Holding it while you plug in USB starts the MLED-1 in boot mode for the installer, which you only need if the installer can't connect. See [putting the MLED-1 in boot mode](../troubleshooting/boot-mode.md).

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

If you change your Wi-Fi name or password, the MLED-1 can't rejoin your network, and its hotspot opens on its own the next time it starts up. The simplest way to open it is to unplug the MLED-1 and plug it back in. To open the hotspot without restarting, [reach the button](#reach-the-button), hold it for 5 to 10 seconds, and let go.

Then join **Apollo MLED-1 Hotspot** on your phone or computer and open <a href="http://4.3.2.1/" target="_blank" rel="noopener">http://4.3.2.1/</a> to enter your new Wi-Fi details. The steps are the same as in [getting started](../setup/getting-started.md#connect-to-your-network).

## Factory reset

A factory reset erases your Wi-Fi details, LED settings, segments, and presets, and brings back **Apollo MLED-1 Hotspot** so you can set the MLED-1 up again. The firmware itself stays installed. To put fresh firmware on the MLED-1 as well, use the **USB** option below.

!!! warning "Back up your presets first"

    Under **Config → Security & Updates → Backup & Restore**, click **Backup presets** and **Backup configuration** to save copies you can restore later.

Choose whichever way suits you:

=== "WLED page"

    1\. Open **Config → Security & Updates**.

    2\. Tick **Factory reset**.

    3\. Click **Save**. The MLED-1 erases its settings and restarts.

=== "USB"

    Reflash the MLED-1 with **Erase device** ticked. Follow [update or reflash the MLED-1](../troubleshooting/reflash.md#update-or-reflash-over-usb).

=== "Button"

    1\. Take the cover off and power the MLED-1 back up. See [reach the button](#reach-the-button).

    2\. Press and hold the button for more than 10 seconds.

    3\. Let go. The MLED-1 erases its settings and restarts.

After the reset, the strip is set back to 30 LEDs and the brightness limiter to 850 mA. Join **Apollo MLED-1 Hotspot** and follow [getting started](../setup/getting-started.md#connect-to-your-network) to set it up again. If you added it to Home Assistant, it reconnects once it's back on your Wi-Fi.

!!! success "Next step: sync your WLED lights"

    Got more than one MLED-1, or other WLED lights? Make them change together.

    [Sync WLED devices](sync-wled-devices.md){ .md-button .md-button--primary }

[Join our Discord if you need more help! :simple-discord:](https://link.apolloautomation.com/discord){ .md-button }
