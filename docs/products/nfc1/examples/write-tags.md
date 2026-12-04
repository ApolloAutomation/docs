---
title: Write tags with the NFC-1
description: Write Home Assistant tags, URLs, and text to NFC tags with the Apollo NFC-1, and check that every write was verified.
---
# Write tags with the NFC-1

<span class="difficulty lvl-1">Difficulty: Level 1</span>

Your Apollo NFC-1 can write tags as well as read them. This guide shows how to write a Home Assistant tag that runs automations, a URL that opens on a phone, a line of text, and a second copy of an existing Home Assistant tag. By the end, you'll know how to arm a write, how long you have to present a tag, and how to tell that the write worked.

!!! note "Before you start"

    - Add your NFC-1 to Home Assistant. The [getting started guide](../../setup/getting-started/) walks you through it.
    - Have a supported tag ready, such as an NTAG213, NTAG215, NTAG216, MIFARE Ultralight, or MIFARE Classic tag. See [supported tags](../../additional-info/supported-tags/) for the full list.
    - Read [scan tags](../scan-tags/) first if you haven't scanned a tag with your NFC-1 yet.

## How a write works

Every write follows the same pattern, whichever way you start it:

1\. Arm the write, which tells the NFC-1 to write the next tag it sees. You do this with a write button, **Mode**, or an action, as shown below. The LED pulses blue, the buzzer plays two rising notes, **Mode** shows **Write**, and **Last Operation** reads **Waiting for tag**.

2\. Hold a tag flat against the NFC-1 before **Mode Timeout** runs out. The default is 30 seconds. You can set it anywhere from 5 to 300 seconds with **Mode Timeout** in the **Configuration** card.

3\. Keep the tag still. The NFC-1 writes it, then gives two green flashes and three rising notes. **Mode** goes back to **Read** and **Last Operation** reads **Write done, verifying**.

4\. Wait while the NFC-1 reads the tag back to check it. **Last Operation** reads **Write verified** when the data matches.

Writing replaces whatever was on the tag, so you don't need to clean a tag before you write it.

!!! warning "Keep the tag on the reader until it's checked"

    The green flashes and three rising notes mean the write ran, not that it was checked. If you lift the tag before the read-back, **Last Operation** reads **Write unverified (tag removed)**. Hold the tag in place until **Last Operation** reads **Write verified**.

## Open the write controls

All the write buttons live on the NFC-1's device page in Home Assistant.

1\. Go to **Settings → Devices & services → ESPHome** and select your NFC-1.

[![Open your Home Assistant instance and show an integration.](https://my.home-assistant.io/badges/integration.svg)](https://my.home-assistant.io/redirect/integration/?domain=esphome)

2\. Find **Write New HA Tag**, **New Tag ID**, **Write URL**, **Write URL Tag**, **Mode**, and **Cancel Tag Operation** in the **Controls** card.

![NFC-1 Controls card in Home Assistant with Cancel Tag Operation, Clean Tag, Format Tag, Mode, New Tag ID, RGB Light, Write New HA Tag, Write URL, and Write URL Tag](/assets/nfc-1-controls-card.png)

3\. Find **Mode Timeout** and **HA App Record** in the **Configuration** card.

## Write a Home Assistant tag

A Home Assistant tag holds a link with a tag ID. The ID is random unless you [give the tag a readable ID](#give-a-tag-a-readable-id). When you scan it on the NFC-1, or tap it with a phone that has the Home Assistant app, Home Assistant runs any automation tied to that tag.

1\. On the NFC-1's device page, click **Write New HA Tag**. The LED starts pulsing blue.

2\. Hold a tag flat against the NFC-1.

3\. Keep holding until **Last Operation** reads **Write verified**.

The new tag shows up under **Settings → Tags** right away, ready for an automation.

[![Open your Home Assistant instance and show your tags.](https://my.home-assistant.io/badges/tags.svg)](https://my.home-assistant.io/redirect/tags/)

With **HA App Record** on (the default), the tag also tells Android phones to open the Home Assistant app when tapped. The app record adds about 50 bytes, which still fits on an NTAG213.

## Give a tag a readable ID

Random tag IDs are hard to tell apart in Home Assistant. Type a name into **New Tag ID** first, and **Write New HA Tag** uses it as the tag ID, so the tag shows up as `front-door` instead of a long random string.

!!! note "Needs firmware 26.12.4.1 or newer"

    **New Tag ID** is on firmware 26.12.4.1 and newer. Check **Apollo Firmware Version** in the **Diagnostic** card, and update the NFC-1 if you don't see **New Tag ID** in the **Controls** card.

1\. In the **Controls** card, type a name into **New Tag ID** and press Enter. It can be up to 48 characters.

<video class="phone-media" src="/assets/nfc-1-new-tag-id.mp4" autoplay loop muted playsinline></video>

2\. Check that **New Tag ID** now shows the tag ID. The NFC-1 turns what you typed into a tag ID: lowercase letters and numbers, with a single dash in place of spaces and other characters. **Front Door** becomes `front-door`, and **Garage_2** becomes `garage-2`. Accented and non-Latin letters are dropped. If nothing usable is left, the NFC-1 keeps your text in the box and refuses the write with **Write refused: New Tag ID needs letters a-z or numbers**. Use letters a-z or numbers, or clear the box to get a random ID. This refusal is also listed in [write results](#write-results).

3\. Click **Write New HA Tag**.

4\. Hold a tag flat against the NFC-1 until **Last Operation** reads **Write verified**.

The tag gets the link `https://www.home-assistant.io/tag/front-door`. After **Write verified**, **New Tag ID** empties itself so the next tag doesn't get the same ID. If the write fails, doesn't verify, is cancelled, or times out, the ID stays in the box so you can try again. Leave **New Tag ID** empty to get a random ID, as before. The NFC-1 remembers what's in the box across restarts.

In Home Assistant, the tag shows up under **Settings → Tags** as **Tag front-door**, and the **Tag** trigger in the automation editor lists it the same way. The NFC-1 can't set the tag's **Name** in Home Assistant. To give it a friendlier name, select the tag in **Settings → Tags**, edit **Name**, and click **Update**.

!!! warning "Use a new ID for each tag"

    If you type an ID that Home Assistant already has, the NFC-1 writes a second tag with that ID. Both tags then run the same automations, as in [make a second tag with the same ID](#make-a-second-tag-with-the-same-id). Check **Settings → Tags** for the ID before you write, unless a copy is what you want.

The `write_ha_tag` action doesn't tidy up its `tag_id` this way. It uses the ID exactly as you type it.

## Write a URL

A URL tag opens a web page, or another kind of link, when a phone taps it. You type the URL into **Write URL**, then start the write with a button or with **Mode**.

1\. In the **Controls** card, type the URL into **Write URL** and press Enter. It can be up to 120 characters.

2\. Check that **Write URL** now shows the full link. The NFC-1 adds `https://` if you left it off (see [how the NFC-1 tidies up URLs](#how-the-nfc-1-tidies-up-urls)). If the tidied link would be longer than 120 characters, **Write URL** keeps what you typed, but the tag still gets `https://` added.

3\. Start the write in one of two ways:

- Click **Write URL Tag**.
- Set **Mode** to **Write**.

![Mode dropdown open in the NFC-1 Controls card with Read, Write, Clean, and Format options](/assets/nfc-1-mode-select.png)

<video class="phone-media" src="/assets/nfc-1-write-url-arm-cancel.mp4" autoplay loop muted playsinline></video>

The clip shows `apolloautomation.com/nfc` becoming `https://apolloautomation.com/nfc` in **Write URL**, then **Write URL Tag** arming the write (**Mode** shows **Write** and **Last Operation** reads **Waiting for tag**), and **Cancel Tag Operation** stopping it.

4\. Hold a tag flat against the NFC-1 until **Last Operation** reads **Write verified**.

**Write URL** keeps its value, so you can write the same URL to a stack of tags by clicking **Write URL Tag** again for each one.

!!! tip "Write URL and Emulation URL are separate"

    **Write URL** is only for writing tags. You set the link a phone sees when it taps the NFC-1 itself in **Emulation URL**. See [card emulation](../card-emulation/).

### How the NFC-1 tidies up URLs

When you save **Write URL**, the NFC-1 cleans up what you typed so phones know how to open it. It trims spaces and adds `https://` when the link has no scheme (the prefix before the colon, such as `https:` or `mailto:`). **Write URL** then shows the result.

| You type | The NFC-1 writes |
| --- | --- |
| `apolloautomation.com` | `https://apolloautomation.com` |
| `192.168.1.50:8123` | `https://192.168.1.50:8123` |
| `HTTP://example.com` | `http://example.com` |
| `mailto:hello@example.com` | `mailto:hello@example.com` (kept as is) |
| `tel:5551234` | `tel:5551234` (kept as is) |
| `sip:frontdesk@example.com` | `sip:frontdesk@example.com` (kept as is) |

A host with a port number, like `192.168.1.50:8123`, gets `https://` added. The NFC-1 keeps links that already start with a scheme such as `mailto:`, `tel:`, or `sip:`, and only changes that prefix to lowercase. The `write_url` action (see [automations and actions](../automations-and-actions/)) tidies up URLs the same way.

## Write text

A text tag holds a short note, such as "Spare batteries in the hall closet". You write text with the `write_text` action, which you can run from the action tools or from an automation.

1\. Go to **Settings → Tools → Actions**.

[![Open your Home Assistant instance and show your action tools.](https://my.home-assistant.io/badges/tools_actions.svg)](https://my.home-assistant.io/redirect/tools_actions/)

2\. Type `write_text` in the action box and pick the one for your NFC-1. It's named like `esphome.apollo_nfc_1_xxxxxx_write_text`. The `xxxxxx` part is unique to your NFC-1 and matches the name ESPHome shows for the device. If you have one NFC-1, there's only one to pick.

3\. Click **Go to YAML mode** and enter your text in `text_str`:

```yaml
action: esphome.apollo_nfc_1_xxxxxx_write_text
data:
  text_str: "Spare batteries in the hall closet"
```

4\. Click **Perform action**. The LED on the NFC-1 starts pulsing blue.

5\. Hold a tag flat against the NFC-1 until **Last Operation** reads **Write verified**.

Text can be up to 800 bytes. Plain letters, numbers, and spaces take 1 byte each, but accented letters take 2 bytes and emoji take up to 4. The NFC-1 writes it exactly as you typed it, without adding `https://`. If `text_str` is empty, the NFC-1 refuses the write with **Write refused: text is empty**.

You can also write URLs with the `write_url` action (field `url`) and Home Assistant tags with `write_ha_tag` (field `tag_id`). Actions accept up to 800 bytes, more than the 120 characters that fit in **Write URL**. See [automations and actions](../automations-and-actions/) for every action.

![The write_url action for an NFC-1 in Settings, Tools, Actions, with https://wiki.apolloautomation.com in the url field and the Perform action button](/assets/nfc-1-write-url-action.png)

## Make a second tag with the same ID

Sometimes you want two tags that do the same thing, such as one by the front door and one on your keyring. The `write_ha_tag` action writes a Home Assistant tag with an ID you choose.

1\. Find the tag ID you want to copy. Open **Settings → Tags** and select the tag, or scan the original tag and read **Last Tag** on the device page.

2\. Go to **Settings → Tools → Actions**, type `write_ha_tag` in the action box, and pick the one for your NFC-1.

3\. Click **Go to YAML mode** and enter the tag ID in `tag_id`:

```yaml
action: esphome.apollo_nfc_1_xxxxxx_write_ha_tag
data:
  tag_id: "your-tag-id"
```

4\. Click **Perform action**.

5\. Hold a new tag flat against the NFC-1 until **Last Operation** reads **Write verified**.

You can enter the tag ID on its own or the full `https://www.home-assistant.io/tag/...` link. Leave `tag_id` empty to get a new random ID instead, the same as clicking **Write New HA Tag**.

!!! warning "Both tags run the same automations"

    Home Assistant can't tell two tags with the same ID apart. Every automation tied to that tag runs when either one is scanned. Only copy a tag ID when that's what you want.

## How much fits on a tag

Bigger tags hold longer messages. If a message is bigger than the tag, the write won't verify, so pick a tag with room to spare.

!!! warning "A message that doesn't fit can leave the tag blank"

    On NTAG and MIFARE Ultralight tags, the NFC-1 erases the tag before it writes. If the message is too big for the tag, the old data is already gone, so the tag ends up erased. Write it again with a shorter message or use a bigger tag.

| What you write | Tag to use |
| --- | --- |
| A URL from **Write URL** (up to 120 characters) | NTAG213 (144 bytes) or larger |
| A Home Assistant tag, with or without **HA App Record** | NTAG213 or larger |
| Long URLs or text from an action (up to 800 bytes) | NTAG216 |

An original MIFARE Ultralight tag holds only about 46 bytes, which is too small for most URLs and for a Home Assistant tag. Use an NTAG213 or larger for these.

The NFC-1 refuses anything longer than 800 bytes with **Write refused: longer than 800 characters**. The message says characters, but the limit counts bytes, so text with accented letters or emoji hits it sooner.

## Write a tag that's already on the reader

You don't need to lift a tag off and put it back. If a supported tag is already resting on the NFC-1 when you arm a write, the NFC-1 writes that tag and still reads it back to check it. On the device page, **Tag Present** stays on the whole time, so automations that watch it won't see the tag leave.

## Phones and writing

A phone can't be written like a tag. If a phone is on the reader when you arm a write, the NFC-1 refuses with **Write refused: remove the phone and present an NFC tag**, three red flashes, and two falling notes. **Mode** goes back to **Read**. Take the phone away and arm the write again.

If you tap a phone on the NFC-1 while a write is armed, the write fails. **Last Operation** first reads **Write failed (tag not formatted or unsupported)** with three red flashes and two falling notes, then changes to **Write failed: a phone is not a writable tag**. **Mode** goes back to **Read**. Arm the write again and hold a tag instead.

## Cancel a write

To stop an armed write, click **Cancel Tag Operation** or set **Mode** back to **Read**. The pulse stops, the buzzer plays two falling notes, and **Last Operation** reads **Cancelled**.

## Write results

**Last Operation** tells you how the write went. These are the results you'll see most often when writing. The [full results table](../read-and-write-tags/#check-the-result) covers cleaning and formatting too.

| Last Operation | What it means |
| --- | --- |
| **Waiting for tag** | A write is armed. Hold a tag on the reader. |
| **Write done, verifying** | The write ran. Keep the tag on the reader while the NFC-1 checks it. |
| **Write verified** | The NFC-1 read the tag back and the data matches. |
| **Write mismatch** | The tag was read back, but the data doesn't match. The message may be too big for the tag. |
| **Write failed (tag not formatted or unsupported)** | The NFC-1 couldn't prepare the tag, so nothing was written. For a MIFARE Classic tag, [format it](../clean-and-format-tags/) first. Otherwise, try another tag. |
| **Write unverified (tag removed)** | The tag was lifted before it was checked. Scan it to see what's on it, or write it again. |
| **Write unverified (cancelled)** | The write was cancelled before the tag was checked. |
| **Write refused: URL is empty (set Write URL; Emulation URL is only for Card Emulation)** | **Write URL** is empty. Fill it in and try again. |
| **Write refused: text is empty** | The `write_text` action had no text. |
| **Write refused: longer than 800 characters** | The message is longer than 800 bytes. Accented letters and emoji count as 2 to 4 bytes each. Shorten it. |
| **Write refused: New Tag ID needs letters a-z or numbers** | **New Tag ID** has nothing usable after cleanup. Use letters a-z or numbers, or clear the box for a random ID. |
| **Write refused: remove the phone and present an NFC tag** | A phone was on the reader. Take it away and try again. |
| **Write refused: tag on reader is not NTAG/Ultralight or Mifare Classic** | The tag resting on the reader can't be written. Swap it for a supported tag. |
| **Write failed: a phone is not a writable tag** | A phone was tapped instead of a tag. |
| **Write failed: only NTAG/Ultralight and Mifare Classic are supported** | The tag that was tapped can't be written. Use a supported tag. |
| **Timed out** | No tag was presented before **Mode Timeout** ran out. |
| **Cancelled** | The write was cancelled. |

## Troubleshooting

| Problem | What to try |
| --- | --- |
| The LED doesn't pulse blue after you click a write button | Check **Last Operation** for a refusal. If **LED Feedback** is off, the pulse won't show, but the write is still armed. |
| **Timed out** before you could find a tag | Raise **Mode Timeout** under **Configuration**, then arm the write again. |
| **Write unverified (tag removed)** | Hold the tag still for a few seconds after the three rising notes, until **Write verified** appears. |
| **Write mismatch** | The message didn't fit or the write didn't stick. Use a bigger tag, such as an NTAG215 or NTAG216 instead of an original MIFARE Ultralight, or try a different tag. |
| **Write URL** shows something different from what you typed | The NFC-1 added `https://` or lowercased the scheme. See [how the NFC-1 tidies up URLs](#how-the-nfc-1-tidies-up-urls). |
| Android phones open a web page instead of the Home Assistant app | Turn on **HA App Record** and write the Home Assistant tag again. |
| The URL you need is longer than 120 characters | Use the `write_url` action, which accepts up to 800 bytes, and a bigger tag. |
| Writes fail on the same tag every time | The tag may be locked or not supported. Try a different tag, and check [supported tags](../../additional-info/supported-tags/). |

!!! success "Next step: clean and format tags"

    You can write tags now. Next, learn how to wipe a tag so you can reuse it, and when to format instead of clean.

    [Clean and format tags](../clean-and-format-tags/){ .md-button .md-button--primary }

[Join our Discord if you need more help! :simple-discord:](https://link.apolloautomation.com/discord){ .md-button }
