---
title: Clean and format tags with the NFC-1
description: Erase NFC tags, reset Mifare Classic cards to factory settings, and prepare cards for writing with the Clean Tag and Format Tag buttons on the Apollo NFC-1.
---
# Clean and format tags with the NFC-1

<span class="difficulty lvl-1">Difficulty: Level 1</span>

Your Apollo NFC-1 can wipe a tag so you can reuse it, reset a Mifare Classic card to its factory settings, or prepare a card for writing. This guide explains the difference between **Clean** and **Format**, which one to pick, and how to tell that it worked.

!!! note "Before you start"

    - Add your NFC-1 to Home Assistant first. The [getting started guide](../../setup/getting-started/) walks you through it.
    - Use a supported tag: NTAG213, NTAG215, NTAG216, Mifare Ultralight, or Mifare Classic 1K. See [supported tags](../../additional-info/supported-tags/) if you're not sure what you have.

## Clean and format at a glance

What each option does depends on the type of tag.

| Tag | **Clean** | **Format** |
| --- | --- | --- |
| NTAG and Mifare Ultralight | Erases all the data on the tag. | Same as **Clean**. Both erase all the data on the tag. |
| Mifare Classic | Erases the data and puts each sector back to its factory layout with the default keys. Sectors it can't unlock with the default key are skipped and keep their data and keys. | Erases the data and sets the card up as an NFC tag with an empty message, ready to write. Fails if any sector can't be unlocked with the default key. |

Mifare Classic cards use passwords called keys to protect their data. On each sector it can unlock, **Clean** sets them back to the factory passwords that other systems expect. Cards formatted by the NFC-1 keep the default key, so **Clean** fully erases them. See [supported tags](../../additional-info/supported-tags/#mifare-classic) for which keys the NFC-1 can unlock.

On NTAG and Ultralight tags, **Clean** and **Format** do exactly the same thing, so pick either one.

On Mifare Classic cards, they are different. **Clean** returns the card to the state it left the factory in, which is what another access or door system expects. **Format** sets the card up to hold NFC data, such as a URL or a Home Assistant tag.

!!! warning "Cleaning and formatting erase the tag"

    Everything stored on the tag is removed and can't be recovered. Check that you have the right tag before you hold it on the reader. If a tag is already resting on the NFC-1, it's erased as soon as you press the button. Remove any tag you want to keep first.

    On a Mifare Classic card, **Clean** only erases sectors it can unlock with the default key. It skips the rest and still reports done, so a card with custom keys, such as a hotel or office card, can still hold protected data and keys afterward. **Format** doesn't skip: it fails if any sector can't be unlocked.

## Which should I use?

| You want to | Use |
| --- | --- |
| Erase an NTAG or Ultralight tag so you can reuse it | **Clean** or **Format** (they're the same) |
| Hand a Mifare Classic card back to another system, such as a door lock or access reader | **Clean** |
| Get a Mifare Classic card ready to hold a URL or Home Assistant tag | **Format** |
| Write a new URL or Home Assistant tag onto a tag | Neither. Write it directly (see the tip below). |

!!! tip "You don't need to clean a tag before writing it"

    Before the NFC-1 writes a tag, it erases it for you. It also formats a Mifare Classic card automatically. To replace what's on a tag, go straight to [writing tags](../write-tags/).

## Clean a tag

1\. Open your NFC-1 in Home Assistant: go to **Settings → Devices & services → ESPHome** and select it.

[![Open your Home Assistant instance and show an integration.](https://my.home-assistant.io/badges/integration.svg)](https://my.home-assistant.io/redirect/integration/?domain=esphome)

2\. Under **Controls**, press **Clean Tag**. (Setting **Mode** to **Clean** does the same thing.)

![The NFC-1 Controls card in Home Assistant with Press buttons for Cancel Tag Operation, Clean Tag, and Format Tag, and the Mode dropdown set to Read](/assets/nfc-1-controls-card.png)

3\. Check that the LED pulses orange and you hear two rising beeps. **Mode** shows **Clean** and **Last Operation** reads **Waiting for tag**.

4\. Hold the tag flat against the NFC-1 within 30 seconds (the default **Mode Timeout**).

5\. Keep the tag in place until you see two green flashes and hear a three-note chime.

When it worked, **Last Operation** reads **Clean done (no readable data)** and **Mode** goes back to **Read**. The tag is now empty, and **Last Tag Content** is blank the next time you scan it.

## Format a tag

1\. Open your NFC-1 in Home Assistant: go to **Settings → Devices & services → ESPHome** and select it.

2\. Under **Controls**, press **Format Tag**. (Setting **Mode** to **Format** does the same thing.)

![The Mode dropdown on the NFC-1 Controls card opened to show the Read, Write, Clean, and Format options](/assets/nfc-1-mode-select.png)

3\. Check that the LED pulses magenta and you hear two rising beeps. **Mode** shows **Format** and **Last Operation** reads **Waiting for tag**.

4\. Hold the tag flat against the NFC-1 within 30 seconds (the default **Mode Timeout**).

5\. Keep the tag in place until you see two green flashes and hear a three-note chime.

When it worked, **Last Operation** reads **Format done (no readable data)** and **Mode** goes back to **Read**. A formatted Mifare Classic card now holds an empty NFC message, ready for you to write.

!!! tip "The tag can already be on the reader"

    If a supported tag is resting on the NFC-1 when you press **Clean Tag** or **Format Tag**, the NFC-1 uses that tag. You don't need to lift it and put it back.

## How the NFC-1 checks the result

After cleaning or formatting, the NFC-1 reads the tag again to make sure no data is left. That is why you need to keep the tag on the reader until the chime. The check usually takes about a second and a half, and can take a few seconds longer if the tag was already on the reader when you started.

| What you see | **Last Operation** | What it means |
| --- | --- | --- |
| Two green flashes, three-note chime | **Clean done (no readable data)** or **Format done (no readable data)** | The tag is empty. You're done. |
| Three red flashes, two falling notes | **Clean failed (data remains)** or **Format failed (data remains)** | Data is still on the tag. See [troubleshooting](#troubleshooting). |
| Usually no green flashes or chime | **Clean unverified (tag removed)** or **Format unverified (tag removed)** | You lifted the tag before the check. Hold the tag on the NFC-1 again. If **Last Tag Content** is blank, the tag is empty. If not, run the task again. |
| Two orange flashes, two low beeps | **Timed out** | No tag was presented in time. **Mode** is back to **Read**. |

If the tag was already resting on the reader when you pressed the button, you can still see two green flashes and hear the chime after lifting it too soon. Check **Last Operation** to be sure.

The NFC-1 waits 30 seconds for a tag by default. To change this, set **Mode Timeout** under **Configuration** to between 5 and 300 seconds, in steps of 5.

The colors and sounds only play while **LED Feedback** and **Buzzer** are on under **Configuration**. If you've turned them off, watch **Last Operation** instead.

## Cancel a clean or format

Changed your mind before you held a tag on the reader? Press **Cancel Tag Operation**, or set **Mode** to **Read**.

The pulse stops, you hear two falling beeps, and **Last Operation** reads **Cancelled**. Nothing on the tag is changed.

If you press **Cancel Tag Operation** after the tag was already cleaned or formatted, but before the check finished, **Last Operation** reads **Clean unverified (cancelled)** or **Format unverified (cancelled)**, and no beep plays. The tag was erased, but the NFC-1 didn't confirm it.

## Phones can't be cleaned or formatted

A phone is not a tag, so the NFC-1 won't clean or format one. If a phone is on the reader when you press **Clean Tag** or **Format Tag**, the NFC-1 refuses right away. You see three red flashes and hear two falling notes, and **Last Operation** reads **Clean refused: remove the phone and present an NFC tag** (or **Format refused: remove the phone and present an NFC tag**). **Mode** goes back to **Read**.

Move the phone away, wait about 5 seconds, and start again with a tag.

## Troubleshooting

| Problem | What to try |
| --- | --- |
| **Last Operation** reads **Clean refused: remove the phone and present an NFC tag** | Move your phone away from the NFC-1, wait about 5 seconds, then press **Clean Tag** again. |
| **Last Operation** reads **Clean refused: tag on reader is not NTAG/Ultralight or Mifare Classic** | A tag the NFC-1 can't clean, such as a bank or transit card, is resting on the reader. Remove it, then press **Clean Tag** again and hold a [supported tag](../../additional-info/supported-tags/). |
| **Last Operation** reads **Clean failed: only NTAG/Ultralight and Mifare Classic are supported** | The tag you held isn't one the NFC-1 can clean or format. Use a [supported tag](../../additional-info/supported-tags/). |
| **Last Operation** reads **Clean failed: a phone is not a writable tag** | A phone was tapped while the clean was waiting. Start again and hold a tag instead. |
| **Last Operation** reads **Clean failed (data remains)** or **Format failed (data remains)** | Run it again and hold the tag still and flat until the chime. A Mifare Classic card protected with custom keys by another system can't be fully reset by the NFC-1. |
| **Last Operation** reads **Clean unverified (tag removed)** | You lifted the tag too soon. Run it again and wait for the chime. |
| **Last Operation** reads **Timed out** | Press the button again and present the tag sooner, or raise **Mode Timeout**. |
| Nothing happens when you hold the tag | Hold the tag flat in the center of the NFC-1. If you enabled and turned off **Tag Polling** (the switch that turns tag reading on and off) under **Configuration**, turn it back on. It's hidden by default, so you only see it if you enabled it. |

The same messages appear with **Format** in place of **Clean** when you format a tag.

## Use clean and format in automations

You can also start a clean or format from a script or automation with the `clean_tag` and `format_tag` actions, and stop it with `cancel_tag_operation`. See [automations and actions](../automations-and-actions/) for how to use them.

!!! success "Next step: write tags"

    Your tag is empty and ready for new data. Next, write a URL, some text, or a Home Assistant tag onto it.

    [Write tags](../write-tags/){ .md-button .md-button--primary }

[Join our Discord if you need more help! :simple-discord:](https://link.apolloautomation.com/discord){ .md-button }
