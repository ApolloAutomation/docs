---
title: Supported tags for the NFC-1
description: See which NFC tags and cards the Apollo NFC-1 can read, write, clean, and format, which ones it reads by UID only, and which tags to buy for Home Assistant.
---
# Supported tags for the NFC-1

Your Apollo NFC-1 reads almost any NFC card you hold to it, but it can only write to some of them. This page shows what the NFC-1 can do with each kind of tag, how to check which kind you have, and which tags to buy.

Every tag has a UID, a fixed serial number the NFC-1 reads even when it can't read what's stored on the tag.

!!! note "Before you start"

    Add your NFC-1 to Home Assistant first. The [getting started guide](../../setup/getting-started/) walks you through it.

## Tag support at a glance

| Tag family | Read UID | Read content | Write | Clean and format | **Last Tag Type** shows |
| --- | :---: | :---: | :---: | :---: | --- |
| NTAG213, NTAG215, NTAG216, and MIFARE Ultralight | Yes | Yes | Yes | Yes | **NFC Forum Type 2** |
| MIFARE Classic | Yes | Yes | Yes | Yes | **Mifare Classic** (the sensor spells it this way) |
| Secure cards (DESFire, NTAG 424), most bank and transit cards, and other NFC-A cards | Yes | No | No | No | **Unknown** |
| Phones | No (see below) | No | No | No | Not reported |

Every tag in the first three rows works for automations (except tags treated as phones, see [Phones and random UIDs](#phones-and-random-uids)). When you tap one, the NFC-1 fires `tag_scanned` and Home Assistant gets the scan, so it shows up under **Settings → Tags**. Tags in the third row are reported by their UID only, which is still enough to trigger an automation. The [scan tags guide](../../examples/scan-tags/) shows you how.

The NFC-1 does not read NFC-V (ISO 15693) tags, like some library and ski-pass tags, or cards that use NFC-B or NFC-F, like Japanese FeliCa transit cards. Nothing happens when you tap one.

If a write, clean, or format is waiting, tapping an NFC-B or NFC-F card cancels the task: a write shows **Write failed (tag not formatted or unsupported)**, and a clean or format ends as **Clean unverified (tag removed)** or **Format unverified (tag removed)**.

## NTAG and MIFARE Ultralight

These are the most common stickers, cards, and key fobs sold as "NFC tags". The NFC-1 can read, write, clean, and format all of them.

| Tag | Memory |
| --- | --- |
| NTAG213 | 144 bytes |
| NTAG215 | 504 bytes |
| NTAG216 | 888 bytes |

The **Write URL** field holds up to 120 characters, which fits on any NTAG213. Actions such as `esphome.apollo_nfc_1_xxxxxx_write_url` and `esphome.apollo_nfc_1_xxxxxx_write_text` take up to 800 characters. Long messages from these actions need a bigger tag, such as an NTAG216. The [automations and actions guide](../../examples/automations-and-actions/#use-actions-in-automations) covers every action.

If a message is bigger than the tag, **Last Operation** shows **Write mismatch** after the re-read, and the tag's old content is erased. Use a bigger tag or a shorter message.

On these tags, **Clean** and **Format** do the same thing: both erase anything written to the tag, so it's blank and ready to write again.

## MIFARE Classic

NDEF is the standard format phones use for links and text. MIFARE Classic cards are split into sectors, and each sector is locked with a key. New blank cards use factory keys, which the NFC-1 knows. Cards from hotels or offices usually use other keys.

The NFC-1 reads NDEF messages from MIFARE Classic cards that use the standard NDEF key, and writes to cards whose key B is still the factory default (FFFFFFFFFFFF) on every sector. Cards with other keys can't be written or formatted, and **Clean** only erases the sectors it can unlock.

Clean and format do different things on MIFARE Classic:

- **Clean** puts the card back to its factory layout and erases the data. Sectors locked with other keys are skipped and keep their data, and **Clean** still reports done.
- **Format** sets the card up to hold NDEF messages, ready for writing. It fails if any sector can't be unlocked.

Both are built for the MIFARE Classic 1K layout. The [clean and format guide](../../examples/clean-and-format-tags/#which-should-i-use) helps you pick one.

## Cards the NFC-1 reads by UID only

Secure cards (DESFire, NTAG 424), most bank and transit cards, and other NFC-A cards all show up with **Last Tag Type** set to **Unknown**. The NFC-1 reads their UID, fires `tag_scanned`, and sends the scan to Home Assistant, but it can't read what's stored on them. **Last Tag Content** stays empty. Most of these are Type 4 (ISO-DEP) cards, which keep their data behind their own security.

You can't write, clean, or format these cards:

- If one is resting on the reader when you start a task, **Last Operation** shows **Write refused: tag on reader is not NTAG/Ultralight or Mifare Classic** (**Clean refused: ...** or **Format refused: ...** if you started a clean or format) and the LED flashes red.
- If you tap one while a write is waiting, **Last Operation** shows **Write failed (tag not formatted or unsupported)**.
- If you tap one while a clean or format is waiting, **Last Operation** shows **Clean done, verifying** or **Format done, verifying**, then **Clean failed: only NTAG/Ultralight and Mifare Classic are supported** or **Format failed: only NTAG/Ultralight and Mifare Classic are supported** once the NFC-1 re-reads the card. Keep the card on the reader until then.

The [full list of results](../../examples/read-and-write-tags/#check-the-result) shows every message.

## Phones and random UIDs

A phone shows a new random UID starting with `08-` every time it's read, so it can't work as a tag. The NFC-1 treats any card with a short (4-byte) UID that starts with `08-` and has no stored content as a phone, for example `08-1A-2B-3C`. It turns on **Phone Present** and fires `phone_detected` instead of `tag_scanned`, and it never sends that UID to Home Assistant.

A blank tag that happens to have a short UID starting with `08-` gets treated as a phone too. Use a different tag if that happens. The [phones guide](../../examples/phones/) covers what you can do with phones.

## Check what kind of tag you have

The **Last Tag Type** sensor tells you which family a tag belongs to. It's disabled by default, so enable it first.

1\. Open your NFC-1 in Home Assistant: go to **Settings → Devices & services → ESPHome** and select it.

[![Open your Home Assistant instance and show an integration.](https://my.home-assistant.io/badges/integration.svg)](https://my.home-assistant.io/redirect/integration/?domain=esphome)

2\. On the **Diagnostic** card, select **+N entities not shown** at the bottom, then select **Last Tag Type**.

3\. Select the gear icon, turn on **Enabled**, and select **Update**.

4\. Wait about 30 seconds for Home Assistant to add the sensor, then tap your tag on the NFC-1.

**Last Tag Type** now shows **NFC Forum Type 2**, **Mifare Classic**, or **Unknown**. A blank supported tag still reports its UID in **Last Tag UID**, with **Last Tag Content** left empty. The [sensor definitions](../../setup/sensor-definitions/) list every other sensor.

## Which tags to buy

- **For Home Assistant tags:** pick NTAG215. It's widely sold, cheap, and has room for a Home Assistant tag link (the link Home Assistant writes so phones can scan the tag too).
- **For short links:** NTAG213 holds anything you can type in **Write URL**.
- **For long links or text from actions:** pick NTAG216, the largest NTAG.

Avoid DESFire, NTAG 424, and other Type 4 tags if you want to write to them. The NFC-1 can only read their UID.

## Troubleshooting

| Problem | What to try |
| --- | --- |
| **Last Tag Type** shows **Unknown** and **Last Tag Content** is empty | The card is a UID-only type. Use it for automations by UID, or switch to an NTAG tag to store a link. |
| Nothing happens when you tap a card | The card may be NFC-V (ISO 15693), NFC-B, or NFC-F, which the NFC-1 doesn't read. Try an NTAG tag. |
| **Last Operation** shows **Write failed (tag not formatted or unsupported)** | The card may be NFC-B or NFC-F, or a secure card, which cancels a waiting write. Write to an NTAG, MIFARE Ultralight, or MIFARE Classic tag instead. |
| A tag turns on **Phone Present** instead of **Tag Present** | The tag has a random-style UID starting with `08-` and no content. Use a different tag. |
| **Last Operation** shows **Write refused: tag on reader is not NTAG/Ultralight or Mifare Classic** | Take the card off the reader and use an NTAG, MIFARE Ultralight, or MIFARE Classic tag. |
| **Last Operation** shows **Write mismatch** after a long write | The message may be too big for the tag. Use a bigger tag such as an NTAG216, or shorten the link. |
| **Format** fails on a MIFARE Classic card | One or more sectors use keys the NFC-1 doesn't know. Try **Clean** instead, or use a different card. |

!!! success "Next step: write your tags"

    You know which tags work with your NFC-1. Next, write a Home Assistant tag link or your own URL to one.

    [Write tags](../../examples/write-tags/){ .md-button .md-button--primary }

[Join our Discord if you need more help! :simple-discord:](https://link.apolloautomation.com/discord){ .md-button }
