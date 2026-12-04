---
title: Add a WizMote remote to the MLED-1
description: Pair a WizMote remote with your Apollo MLED-1 over ESP-NOW for on and off, brightness, and four presets at the press of a button, without a phone or Home Assistant.
---
# Add a WizMote remote to the MLED-1

<span class="difficulty lvl-1">Difficulty: Level 1</span>

Your Apollo MLED-1 can take a <a href="https://www.amazon.com/dp/B091TGDS6F" target="_blank" rel="noreferrer nofollow noopener">WizMote</a> remote over ESP-NOW. The remote talks straight to the MLED-1, so it keeps working when Home Assistant is down, and it's the quickest way to hand someone control of your strip without handing them a phone. By the end of this guide, your WizMote turns the strip on and off and runs four of your presets.

!!! note "Before you start"

    - Put the MLED-1 on your Wi-Fi. The [getting started guide](../setup/getting-started.md) walks you through it.
    - Save the looks you want on the remote as presets 1 to 4. See [presets and playlists](../examples/presets-and-playlists.md).

## Turn on ESP-NOW

ESP-NOW is how the WizMote talks to the MLED-1. It's off out of the box.

1\. Open the MLED-1's WLED page and click **Config**, then **WiFi & Network**.

2\. Scroll to **ESP-NOW Wireless** and tick **Enable ESP-NOW**. **Last device seen** and **Linked MACs** appear below it.

![The ESP-NOW Wireless section on the MLED-1, with Enable ESP-NOW ticked, Last device seen showing None with a plus button, and an empty Linked MACs list](/assets/mled-1-espnow-settings.png)

3\. Click **Save & Connect**. The MLED-1 reconnects to your Wi-Fi with ESP-NOW on.

## Pair the remote

The MLED-1 only listens to remotes on its **Linked MACs** list, so add yours there.

1\. Open **Config → WiFi & Network** again.

2\. Press any button on the WizMote, then reload the page. **Last device seen** now shows the remote's address. If it still shows **None**, press a couple more buttons and reload again.

3\. Click the **+** next to **Last device seen** to add the remote to **Linked MACs**. You can link up to 10 remotes.

4\. Click **Save & Connect**.

<!-- TODO(video): mled-1-wizmote-pair.mp4, pressing a WizMote button, reloading WiFi & Network, clicking + next to Last device seen, and clicking Save & Connect. Needs a physical WizMote and Save on a unit that can be changed; blank any MAC address shown. -->

Press the remote's on and off buttons to check it. Your strip responds right away.

## What each button does

| Button | What it does |
| --- | --- |
| **On** and **Off** | Turn the strip on and off. |
| **1** to **4** | Run presets 1 to 4. If a preset isn't saved yet, the button runs a built-in effect instead: **Solid**, **Breathe**, **Fire Flicker**, or **Colorloop**. |
| Brightness up and down | Step the brightness up or down. |
| Moon | Night mode: dims the strip right down. Press **On** or a numbered button to bring the brightness back. |

Whatever you save as preset 1 is what button 1 does, so save your four favorite looks first, and each one is a single press away. (1)
{ .annotate }

1.  You can remap the buttons with a custom `remote.json` file on the MLED-1. The <a href="https://kno.wled.ge/interfaces/espnow/" target="_blank" rel="noreferrer nofollow noopener">WLED ESP-NOW documentation</a> covers the button codes and the file format.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| **Last device seen** stays at **None** | Put a fresh battery in the WizMote and check that **Enable ESP-NOW** is still ticked after you saved. Then restart the MLED-1 from **Info → Reboot WLED**, press a button on the remote, and reload the page. |
| The remote shows up but nothing happens | Check that its address is in **Linked MACs** and that you clicked **Save & Connect** after adding it. |
| A numbered button runs the wrong look | Check what's saved as presets 1 to 4. The numbered buttons run those presets. |
| The button on the MLED-1 stopped opening the hotspot | That's not the remote. Check **Button Action Presets** under **Config → Time & Macros**. See [the button](../examples/button-and-factory-reset.md#give-the-button-your-own-presets). |

!!! tip "ESP-NOW uses a little more power"

    WLED's own note on this setting says to keep ESP-NOW off if you don't use a remote or ESP-NOW sync. If you stop using the WizMote, untick **Enable ESP-NOW** and click **Save & Connect**.

[Join our Discord if you need more help! :simple-discord:](https://link.apolloautomation.com/discord){ .md-button }
