---
title: Presets and playlists
description: Save looks on your Apollo MLED-1 as presets, bring them back with one tap, cycle through them with a playlist, and run them on a schedule or at power-up.
---
# Presets and playlists

<span class="difficulty lvl-1">Difficulty: Level 1</span>

A preset saves a whole look: colors, effect, palette, brightness, and segments. A playlist steps through several presets on a timer. Once you've saved a few, you can bring any of them back with one tap on the WLED page, from Home Assistant, or every time the MLED-1 powers up. By the end of this guide, you'll have a preset and a playlist saved on your Apollo MLED-1.

!!! note "Before you start"

    Set up a look you like first. The [colors, effects, and palettes guide](colors-and-effects.md) and the [segments guide](segments.md) show you how.

## Save a preset

1\. Set the strip up the way you want it.

2\. Open the WLED page, tap **Presets**, then tap **+ Preset**.

3\. Type a name, such as `Movie night`.

4\. Leave **Use current state** ticked, so the preset saves what the strip shows right now. Leave **Include brightness** and **Save segment bounds** ticked to save the brightness and the segments too. **Apply at boot** is ticked when no power-up preset is set yet, as on your first preset. Untick it unless you want this look every time the MLED-1 powers up.

5\. Tap **Save**.

![The new preset form on the MLED-1's WLED page, named Movie night, with Use current state, Include brightness, Save segment bounds, and Apply at boot ticked, and Save to ID set to 1](/assets/mled-1-preset-editor.png){ .phone-media }

Your preset now shows in the **Presets** list. Tap it any time to bring the look back.

!!! tip "Quick load buttons"

    Type one or two characters, or an emoji, in **Quick load label** and the preset gets its own button at the top of the **Presets** tab.

To change a preset, set up the new look, tap the arrow on the preset, tick **Overwrite with state**, and tap **Save**.

## Build a playlist

A playlist plays your presets one after another, each for as long as you choose. You need at least two presets saved first.

1\. Tap **Presets**, then **+ Playlist**.

2\. Type a name, such as `Party`.

3\. Pick a preset in the first entry, and set its **Duration** (how long it plays, in seconds) and **Transition** (how long it blends into the next one).

4\. Tap the **+** button on the entry to add another, and pick the next preset. Repeat for each preset you want.

5\. Choose how it plays:

- Leave **Repeat indefinitely** ticked to loop forever, or untick it to set a number of repeats and an **End preset** to finish on.
- Tick **Shuffle** to play the presets in random order.

6\. Tap **Save**. Tap **Test** first if you want to watch it before saving.

![The new playlist form on the MLED-1's WLED page, named Party, with two entries, Warm white and Rainbow, each set to a 10 second Duration and 0.7 second Transition, and Repeat indefinitely ticked](/assets/mled-1-playlist-editor.png){ .phone-media }

Tap the playlist in the **Presets** list to start it. Pick any other preset or effect to stop it.

## Start a preset at power-up

1\. Open **Config → LED & Hardware**.

2\. Under **Power up**, enter the preset's number in **Apply preset** (0 means none). The number is the **Save to ID** you saw when you saved it.

![The Power up section of the MLED-1's LED & Hardware settings, with Turn LEDs on after power up/reset ticked and Apply preset 0 at boot](/assets/mled-1-power-up-preset.png)

3\. Click **Save**.

You can also tick **Apply at boot** when you save or edit a preset.

## Run presets on a schedule

The MLED-1 can switch presets at set times on its own, with no Home Assistant needed. It needs the time first.

1\. Open **Config → Time & Macros**.

2\. Tick **Get time from NTP server** and pick your **Time zone**.

3\. Under **Time-Controlled Presets**, click **Add Timer**, pick the hours, minutes, days, and preset, and click **Save**.

If you use Home Assistant, an automation is usually the easier place to schedule your lights. See [Home Assistant](home-assistant.md).

## Put a preset on the button

Under **Config → Time & Macros → Button Action Presets**, pick a preset for **Short press**, **Long press**, or **Double press** of the MLED-1's button, and click **Save**. The button sits inside the case, so you take the cover off to press it. Don't give all three the same preset, or the button can't open the hotspot or factory reset anymore. See [the button and factory reset](button-and-factory-reset.md).

## Back up your presets

Presets live on the MLED-1. Save a copy before you factory reset or reflash with **Erase device** ticked:

1\. Open **Config → Security & Updates**.

2\. Under **Backup & Restore**, click **Backup presets** and **Backup configuration**.

To bring them back, use **Restore presets** and **Restore configuration** on the same page.

!!! success "Next step: use your presets in Home Assistant"

    Your presets are saved. Now pick them from Home Assistant dashboards and automations.

    [Home Assistant](home-assistant.md){ .md-button .md-button--primary }

[Join our Discord if you need more help! :simple-discord:](https://link.apolloautomation.com/discord){ .md-button }
