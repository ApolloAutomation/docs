---
title: Colors, effects, and palettes
description: Pick colors, run WLED effects, adjust speed and intensity, color effects with palettes, and fade out with the timer on your Apollo MLED-1.
---
# Colors, effects, and palettes

<span class="difficulty lvl-1">Difficulty: Level 1</span>

This is where your strip comes alive. Your Apollo MLED-1 runs Apollo's build of WLED 16.0.1, with well over a hundred effects and 72 palettes built in. By the end of this guide, you'll know how to set a solid color, run an effect, tune it, and change its colors with a palette.

!!! note "Before you start"

    [Set up your LED strip](../setup/led-strip.md) first, so the colors you pick are the colors you see.

Open the MLED-1's WLED page in a browser at its IP address or mDNS address, or open it in the [WLED app](wled-app.md). If you don't know the address, [find the IP address and hostname](../troubleshooting/find-ip-address-and-hostname.md).

## Set a solid color

1\. Tap **Colors**.

2\. Drag around the color wheel to pick a color, and use the slider under it to set how bright that color is.

3\. Tap the **Power** button at the top if the strip is off, and drag the top slider to set the overall brightness.

![The Colors tab on the MLED-1's WLED page, with the color wheel, the three numbered color slots, and quick color buttons](/assets/mled-1-colors-tab.png){ .phone-media }

The strip changes as you drag. The quick color buttons under the wheel set common colors in one tap.

!!! tip "Three color slots"

    The **1**, **2**, and **3** buttons under the wheel are color slots. Slot **1** is the main color. Many effects use slots **2** and **3** too, for example as the background color or a second color that chases the first. Tap a slot, then pick its color.

## Run an effect

1\. Tap **Effects**.

2\. Tap an effect in the list, such as **Rainbow**, **Fire 2012**, or **Twinkle**. Type in **Search** at the top of the list to find one by name.

3\. Drag the sliders above the list to tune it. Most effects have a speed slider and an intensity slider. Some effects add more sliders or options, and each one is labeled.

<video class="phone-media" src="/assets/mled-1-pick-effect.mp4" autoplay loop muted playsinline aria-label="The Effects tab on the MLED-1's WLED page, with Rainbow picked from the list and the speed slider dragged to make it run faster"></video>

**Solid** at the top of the list takes you back to a plain color.

!!! tip "Effects that need sound or a matrix"

    Effects marked with a music note react to sound, and need a sound source the MLED-1 doesn't have built in. Effects marked as 2D are made for LED panels, not strips. Tick the **1D** filter (three dots) at the top of the list to list only strip effects. Effects with a music note still show, but they stay still without sound.

## Color an effect with a palette

A palette is a set of colors an effect draws from. **Default** lets each effect use its own colors. Pick another palette to recolor the effect.

1\. Tap **Colors** and scroll down to **Color palette**.

2\. Tap a palette, such as **Ocean**, **Lava**, or **Sunset**.

Palettes that start with an asterisk, such as **\* Color 1** and **\* Colors 1&2**, use the colors in your color slots, so you can make a palette from your own colors.

## Fade out with the timer

The **Timer** button at the top fades the strip out gradually, which is handy at bedtime. By default, it fades to off over 60 minutes.

- Tap **Timer** to start it. Tap it again to cancel.
- To change the time or what it does, open **Config → LED & Hardware** and look under **Timed light**. Set **Default duration** in minutes, **Default target brightness** (0 is off), and **Mode** (**Fade** dims gradually; **Wait and set** waits, then changes in one step). Click **Save**.

In Home Assistant, the **Nightlight** switch starts the same timer. See [Home Assistant](home-assistant.md).

## Change how fast things change

When you switch colors or effects, WLED blends from one to the next. Set how long that takes under **Config → LED & Hardware → Default transition time** (in milliseconds). Set it to 0 for instant changes.

!!! success "Next step: split your strip into segments"

    Want one end of the strip to glow warm white while the other runs a rainbow? Segments let each part of the strip do its own thing.

    [Segments](segments.md){ .md-button .md-button--primary }

[Join our Discord if you need more help! :simple-discord:](https://link.apolloautomation.com/discord){ .md-button }
