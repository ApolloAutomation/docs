---
title: Everything your NFC-1 can do
description: Find the right guide for every Apollo NFC-1 feature, from scanning and writing tags to card emulation, phones, automations, and the LED and buzzer.
---
# Everything your NFC-1 can do

<span class="difficulty lvl-1">Difficulty: Level 1</span>

Your Apollo NFC-1 reads tags, writes them, wipes them for reuse, and can act as a tag itself so a phone opens a link. This page lists every feature with a link to its own step-by-step guide, plus quick references for the **Last Operation** results, **NFC Event** types, LED colors, and sounds.

!!! note "Before you start"

    Add your NFC-1 to Home Assistant first. The [getting started guide](../../setup/getting-started/) walks you through it.

Most of what you'll use lives in the **Controls** card on the NFC-1's device page:

![NFC-1 Controls card in Home Assistant with Cancel Tag Operation, Clean Tag, Format Tag, Mode set to Read, an empty New Tag ID box showing (empty value), RGB Light, Write New HA Tag, Write URL holding https://apolloautomation.com, and Write URL Tag](/assets/nfc-1-controls-card.png)

## All NFC-1 guides

| Guide | What you'll do |
| --- | --- |
| [Scan tags](../scan-tags/) | Scan a tag and run a Home Assistant automation every time it's tapped. |
| [Write tags](../write-tags/) | Put a Home Assistant tag ID, a website link, or text on a blank tag. Give a Home Assistant tag a readable ID like `front-door` with **New Tag ID** (firmware 26.12.4.1 or newer). |
| [Clean and format tags](../clean-and-format-tags/) | Wipe an old tag so you can write it again. |
| [Card emulation](../card-emulation/) | Turn the NFC-1 into a tag that opens a link on any phone that taps it. |
| [Phones and the NFC-1](../phones/) | Learn what happens when a phone taps the reader, and use the **Phone Present** sensor. |
| [Automations and actions](../automations-and-actions/) | Write tags, set the emulated link, and play tunes from automations and scripts. |
| [LED and buzzer](../led-and-buzzer/) | Learn what each color and sound means, and adjust or turn them off. |
| [Supported tags](../../additional-info/supported-tags/) | Pick tags that the NFC-1 can read and write. |
| [Sensor definitions](../../setup/sensor-definitions/) | Look up every control, sensor, and setting on the device page. |

## Which guide do I need?

| I want to... | Go to |
| --- | --- |
| Run an automation when I tap a tag | [Scan tags](../scan-tags/) |
| Make a new tag for a Home Assistant automation | [Write tags](../write-tags/) |
| Give a new Home Assistant tag a readable ID like `front-door` instead of a random one | [Write tags](../write-tags/#give-a-tag-a-readable-id) |
| Put a website link or some text on a tag | [Write tags](../write-tags/) |
| Reuse a tag that already has something on it | [Clean and format tags](../clean-and-format-tags/) |
| Let guests tap their phone to open a link, with no tag needed | [Card emulation](../card-emulation/) |
| Know why my phone doesn't show up under **Settings → Tags** | [Phones and the NFC-1](../phones/) |
| Write tags or change the emulated link from an automation | [Automations and actions](../automations-and-actions/) |
| Know what a flash or beep means, or make it quieter | [LED and buzzer](../led-and-buzzer/) |
| Buy tags that work | [Supported tags](../../additional-info/supported-tags/) |
| Find out what a setting on the device page does | [Sensor definitions](../../setup/sensor-definitions/) |
| Understand a **Last Operation** message | [Check the result](#check-the-result) |

## Check the result

**Last Operation** on the NFC-1's device page (**Settings → Devices & services → ESPHome**, then select your NFC-1) tells you how the last write, clean, format, or card emulation change went.

When you start a write, clean, or format, the NFC-1 is armed: it waits for the next tag you hold on the reader, for up to **Mode Timeout** (30 seconds by default).

### Writing, cleaning, and formatting

| Last Operation | What it means |
| --- | --- |
| **Waiting for tag** | A write, clean, or format is armed. Hold a tag on the reader before **Mode Timeout** runs out. |
| **Write done, verifying**, **Clean done, verifying**, **Format done, verifying** | The task ran. Keep the tag on the reader while the NFC-1 reads it back to check it. |
| **Write verified** | The NFC-1 read the tag back and the data matches. |
| **Write mismatch** | The tag was read back, but the data doesn't match. The message may be too big for the tag. Try a shorter message or a larger tag. |
| **Write failed (tag not formatted or unsupported)** | The NFC-1 couldn't prepare the tag, so nothing was written. Try another tag from the [supported tags](../../additional-info/supported-tags/) list. |
| **Clean done (no readable data)**, **Format done (no readable data)** | The tag is empty and ready to reuse. |
| **Clean failed (data remains)**, **Format failed (data remains)** | Data is still on the tag. Try again. On a Mifare Classic tag, **Format failed** can also mean the tag couldn't be set up for NDEF, for example because its keys were changed. Try **Clean Tag**, or use another tag. |
| **Write unverified (tag removed)**, **Clean unverified (tag removed)**, **Format unverified (tag removed)** | The tag was lifted before the NFC-1 could check it. Scan it to see what's on it. |
| **Write unverified (cancelled)**, **Clean unverified (cancelled)**, **Format unverified (cancelled)** | The task was canceled before the NFC-1 could check the tag. Scan it to see what's on it. |
| **Timed out** | No tag was presented before **Mode Timeout** ran out. |
| **Cancelled** | The armed task was canceled. |

### When a task is refused or fails

| Last Operation | What it means |
| --- | --- |
| **Write refused: URL is empty (set Write URL; Emulation URL is only for Card Emulation)** | **Write URL** is empty. Type a link into **Write URL** and try again. **Emulation URL** is only used for card emulation. |
| **Write refused: text is empty** | The `write_text` action was run with no text. Add your message to the action's `text_str` field and run it again. |
| **Write refused: longer than 800 characters** | The message is longer than 800 bytes. The limit counts bytes, not letters: accented letters and emoji take 2 to 4 bytes each. Shorten the message. |
| **Write refused: New Tag ID needs letters a-z or numbers** | **New Tag ID** has text, but nothing usable is left after cleanup. Use letters a-z or numbers, or clear **New Tag ID** to get a random ID. |
| **Write refused: no message set** | The NFC-1 couldn't arm the write. Start the write again from **Mode** or the action. |
| **Write refused: remove the phone and present an NFC tag**, **Clean refused: remove the phone and present an NFC tag**, **Format refused: remove the phone and present an NFC tag** | A phone is on the reader. Move the phone away, then start the task again and hold a tag on the reader. |
| **Write refused: tag on reader is not NTAG/Ultralight or Mifare Classic**, **Clean refused: tag on reader is not NTAG/Ultralight or Mifare Classic**, **Format refused: tag on reader is not NTAG/Ultralight or Mifare Classic** | The card left on the reader can't be written. Take it off and use a [supported tag](../../additional-info/supported-tags/). |
| **Write failed: a phone is not a writable tag**, **Clean failed: a phone is not a writable tag**, **Format failed: a phone is not a writable tag** | A phone was tapped while the task was armed. Start the task again and hold a tag on the reader instead. |
| **Write failed: only NTAG/Ultralight and Mifare Classic are supported**, **Clean failed: only NTAG/Ultralight and Mifare Classic are supported**, **Format failed: only NTAG/Ultralight and Mifare Classic are supported** | The tag you tapped can't be written. Use a [supported tag](../../additional-info/supported-tags/). |

### Card emulation results

| Last Operation | What it means |
| --- | --- |
| **Emulating: tap an unlocked phone** | Card emulation is on. Unlock a phone and tap it on the NFC-1. |
| **Emulated tag read by phone** | A phone read the link. |
| **Emulation off: Emulation URL is empty** | **Card Emulation** was turned on without an **Emulation URL**. Type a link into **Emulation URL**, then turn **Card Emulation** on again. |
| **Emulation failed to start** | The NFC-1 couldn't start card emulation. Check the **Emulation URL**, then turn **Card Emulation** on again. |
| **Emulation off** | You turned **Card Emulation** off. |

## Card emulation

With **Card Emulation** on, the NFC-1 acts as a tag: an unlocked phone tapped on it opens the link in **Emulation URL**, with no app needed. While **Tag Polling** is on (the default), the NFC-1 keeps reading your tags at the same time. The [card emulation guide](../card-emulation/) walks you through setting it up.

## Use actions in automations

The NFC-1 adds actions to Home Assistant so automations and scripts can write tags (`write_url`, `write_text`, `write_ha_tag`), clean and format them (`clean_tag`, `format_tag`), cancel a task (`cancel_tag_operation`), set the emulated link (`set_emulation_url`), and play tunes (`play_buzzer`). Each one appears in Home Assistant as `esphome.apollo_nfc_1_xxxxxx_<name>`, for example `esphome.apollo_nfc_1_xxxxxx_write_url`. The [automations and actions guide](../automations-and-actions/) shows each one with an example.

## What the LED and buzzer mean

Here's a quick reference. The [LED and buzzer guide](../led-and-buzzer/) covers every color and sound, and how to change them.

| LED | Buzzer | What happened |
| --- | --- | --- |
| One green flash | One short beep | A tag was scanned. |
| One purple flash | One lower beep | A phone was detected (only when **Card Emulation** is off). |
| One light blue flash | Two quick beeps | A phone read the emulated tag. |
| Pulsing blue, orange, or magenta | Two rising beeps | A write (blue), clean (orange), or format (magenta) is armed and waiting for a tag. |
| Two green flashes | Three quick rising beeps | The task ran. For a write, this plays before the NFC-1 checks the tag, so look at **Last Operation** for **Write verified**. For clean and format, it means the check passed. |
| Three red flashes | Two slow, low falling beeps | The task failed or was refused. |
| Two orange flashes | Two low beeps with a pause between | The armed task timed out. |
| Pulse stops | Two quick falling beeps | The armed task was canceled. |

## NFC Event types

The **NFC Event** entity fires one of these event types. Use them as triggers in automations.

| Event type | When it fires |
| --- | --- |
| `tag_scanned` | A tag was scanned while **Mode** was set to **Read** (the normal state). |
| `tag_removed` | The scanned tag was taken off the reader. |
| `phone_detected` | A phone was held to the reader. It fires once each time a phone arrives. It doesn't fire while **Tag Polling** is off. |
| `emulated_tag_scanned` | A phone read the emulated tag. |
| `armed` | A write, clean, or format was armed. |
| `written`, `cleaned`, `formatted` | The task ran, and the NFC-1 is about to check the tag. |
| `write_verified`, `clean_verified`, `format_verified` | The check passed. |
| `write_mismatch` | The tag was read back, but the data doesn't match. |
| `write_failed`, `clean_failed`, `format_failed` | The task was refused, didn't go through, or the check found data still on the tag. |
| `unverified` | The tag was removed, or the task was canceled, before the check. |
| `timed_out` | No tag was presented before **Mode Timeout** ran out. |
| `cancelled` | The armed task was canceled. |

!!! success "Next step: scan your first tag"

    Start with the most common use: tap a tag and run an automation in Home Assistant.

    [Scan tags](../scan-tags/){ .md-button .md-button--primary }

[Join our Discord if you need more help! :simple-discord:](https://link.apolloautomation.com/discord){ .md-button }
