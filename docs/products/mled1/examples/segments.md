---
title: Split your strip into segments
description: Divide one LED strip on your Apollo MLED-1 into segments that each run their own color, effect, and brightness, and keep them with a preset.
---
# Split your strip into segments

<span class="difficulty lvl-1">Difficulty: Level 1</span>

A segment is a stretch of your strip that runs its own color, effect, palette, and brightness. Light the top of a shelf warm white while the underside runs a slow rainbow, or give each side of a TV its own color, all from one Apollo MLED-1. By the end of this guide, your strip runs two segments side by side.

!!! note "Before you start"

    [Set up your LED strip](../setup/led-strip.md) so the **Length** matches your strip. Segments are counted in LEDs.

## How segments count LEDs

WLED counts LEDs from 0. A segment runs from its **Start LED** up to, but not including, its **Stop LED**. On a 60-LED strip:

| Segment | Start LED | Stop LED | LEDs it covers |
| --- | --- | --- | --- |
| First half | 0 | 30 | The first 30 LEDs (0 to 29) |
| Second half | 30 | 60 | The last 30 LEDs (30 to 59) |

## Add a segment

Your strip starts with one segment that covers every LED. Shrink it, then add a second.

1\. Open the MLED-1's WLED page and tap **Segments**.

2\. Tap the arrow on the right of the first segment to open it. Set its **Stop LED** to where you want it to end, such as `30`, and tap the checkmark to apply.

3\. Tap **Add segment**. WLED fills in the next free LED as the start. Set its **Stop LED** to the end of your strip, such as `60`, give it a name if you like, and tap the checkmark.

<video class="phone-media" src="/assets/mled-1-add-segment.mp4" autoplay loop muted playsinline aria-label="The Segments tab on the MLED-1's WLED page, with the first segment opened and its Stop LED set to 30, then Add segment tapped, the new segment's Stop LED changed from 600 to 60, and the checkmark tapped"></video>

Both segments now show in the list, and the strip shows them side by side.

![The Segments tab with two segments, Shelf top from 0 to 30 and Shelf bottom from 30 to 60, each with its own power button and brightness slider](/assets/mled-1-segments-tab.png){ .phone-media }

## Give each segment its own look

The **Colors** and **Effects** tabs change every segment that's ticked in the **Segments** tab.

1\. In **Segments**, tick only the segment you want to change.

2\. Pick its color in **Colors** and its effect in **Effects**.

3\. Go back to **Segments**, tick only the other segment, and pick its look.

<video class="phone-media" src="/assets/mled-1-segment-own-effect.mp4" autoplay loop muted playsinline aria-label="The Segments tab on the MLED-1's WLED page with only the second segment ticked, then the Effects tab with Rainbow picked, leaving the first segment's color as it was"></video>

Each segment also has its own power button and brightness slider in the list, so you can dim or turn off one part of the strip.

!!! tip "Handy segment options"

    Open a segment with its arrow for more options. **Reverse direction** runs an effect the other way, which helps when a strip folds back on itself. **Mirror effect** makes the effect run out from the center. **Grouping** lights LEDs in groups, and **Spacing** leaves dark LEDs between them.

## Keep your segments

Segments reset to a single segment when the MLED-1 restarts. To keep them, save them in a preset with **Save segment bounds** ticked, then pick that preset under **Config → LED & Hardware → Apply preset at boot**. See [presets and playlists](presets-and-playlists.md).

**Reset segments** at the bottom of the **Segments** tab puts the strip back to one segment.

## Segments in Home Assistant

When the MLED-1 has more than one segment, Home Assistant adds a light for each segment, plus a main light that turns the whole strip on and off and sets its overall brightness. Effect speed, intensity, and palette entities show up for each segment too. See [Home Assistant](home-assistant.md).

!!! success "Next step: save your look as a preset"

    You've built a look you like. Save it as a preset so you can bring it back with one tap, from Home Assistant, or at power-up.

    [Presets and playlists](presets-and-playlists.md){ .md-button .md-button--primary }

[Join our Discord if you need more help! :simple-discord:](https://link.apolloautomation.com/discord){ .md-button }
