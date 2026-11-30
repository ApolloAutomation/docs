---
title: Read and write tags with the NFC-1
description: Start Homey flows from NFC tags with the Apollo NFC-1, write and clean tags from a flow or a button, and set up the buzzer, LED, and card emulation.
---
# Read and write tags with the NFC-1

<span class="difficulty lvl-1">Difficulty: Level 1</span>

Your Apollo NFC-1 turns every tap into a Homey flow. This guide covers the flow cards the Apollo Automation app adds for the NFC-1, how to write and clean tags, and where to find each setting.

!!! note "Before you start"

    Add your NFC-1 to Homey with version 2.5.0 or later of the Apollo Automation app. The [getting started guide](../../setup/getting-started/) walks you through it.

## Start a flow from a tag

The NFC-1 adds these **When** cards, under the NFC-1 itself:

| When card | Tokens | When it fires |
| --- | --- | --- |
| **A tag was scanned** | Tag ID, UID, Content | Every time a tag is held to the reader. |
| **Tag ... was scanned** | Tag ID, UID, Content | Only when the tag you picked is scanned. |
| **A tag was removed** | Tag ID, UID | When the last scanned tag leaves the reader. |
| **A tag write finished** | Result, Result code, Succeeded | After a write, clean, or format. |

**Tag ID** is the tag's Home Assistant tag ID when it carries one, and its UID when it doesn't. **Content** is the tag's first record, such as a URL or a line of text.

To run a flow for one tag only:

1\. Create a new flow and add the **Tag ... was scanned** card from your NFC-1.

2\. Pick one of the last eight tags the reader saw, or type a tag ID or UID. Separators and upper or lower case don't matter for a UID.

3\. Add the **Then** cards you want, such as turning on a light or starting a scene, and save the flow.

Tap the tag on the NFC-1 to try it out.

## Write a tag

The NFC-1 writes a tag in three steps: you arm the write, hold a tag on the reader, and the NFC-1 reads the tag back to check it. While a write is armed, the LED pulses blue. The NFC-1 waits for a tag for as long as **Write mode timeout** in the device's settings.

The NFC-1 adds these **Then** cards, and the same five actions are buttons on the device:

- **Write the saved URL to the next tag** writes the **Write URL** set on the NFC-1's web page.
- **Write a new tag ID to the next tag** writes a fresh tag ID.
- **Clean the next tag** removes the tag's data so you can write it again.
- **Format the next tag** works the same way. On NTAG and MIFARE Ultralight tags, format does the same as clean.
- **Cancel the tag operation** stops an armed write, clean, or format.

!!! warning "Keep the tag on the reader until it's checked"

    A write reports **Written** first, then **Write verified** once the NFC-1 has read the tag back. If you lift the tag too soon, **A tag write finished** reports **Not verified**. Hold the tag in place until you hear the three-note chime.

Use **A tag write finished** to check the result in a flow. Its **Succeeded** token is a yes or no, and **Result code** holds the firmware's event type, such as `write_verified`.

### Set the Write URL

Homey can't set the NFC-1's text settings, so set the URL on the NFC-1's own web page:

1\. Open the NFC-1's IP address in a browser. Your router's list of connected devices shows it.

2\. Type the URL into **Write URL**. It can be up to 120 characters, which fits on an NTAG213 tag.

**Emulation URL**, **Card Emulation**, **HA App Record**, and **Mode** live on the same web page.

## Card emulation

With card emulation on, the NFC-1 acts as a tag. A phone tapped on it opens the link you set, with no app needed, which makes it handy for a guest page or a menu.

1\. On the NFC-1's web page, type the link into **Emulation URL**. It can be up to 120 characters.

2\. Turn on **Card Emulation**.

3\. Tap a phone on the NFC-1. The LED flashes cyan and the buzzer beeps twice.

## Settings in Homey

Open the NFC-1's device settings in Homey to change these:

| Group | Settings |
| --- | --- |
| **NFC-1 settings** | Buzzer, LED feedback, LED feedback brightness, Write mode timeout |
| **Buzzer** | Buzzer volume |
| **Bluetooth and firmware channel** | Bluetooth proxy, Firmware channel |

## What the LED and buzzer mean

| LED | Buzzer | What happened |
| --- | --- | --- |
| One green flash | One beep | A tag was scanned. |
| One cyan flash | Two beeps | A phone read the emulated tag. |
| Pulsing blue | Two rising notes | A write is armed and waiting for a tag. |
| Pulsing orange | Two rising notes | A clean is armed and waiting for a tag. |
| Pulsing magenta | Two rising notes | A format is armed and waiting for a tag. |
| Two green flashes | Three rising notes | The write, clean, or format ran. Keep the tag on the reader while it's checked. |
| Three red flashes | Two falling notes | The task failed or the check didn't match. |
| Two orange flashes | Two beeps | The armed task timed out. |
| Pulse stops | Two falling notes | The armed task was cancelled. |

Turn the sounds off with **Buzzer** or lower them with **Buzzer volume**. Turn the flashes off with **LED feedback** or dim them with **LED feedback brightness**.

[Join our Discord if you need more help! :simple-discord:](https://link.apolloautomation.com/discord){ .md-button }
