---
title: NFC-1 FAQ
description: Answers to common questions about the Apollo NFC-1 NFC reader, writer, and emulator, from supported tags, phones, and card emulation to setup, firmware, and troubleshooting.
---
# NFC-1 FAQ

Answers to common questions about the Apollo NFC-1, grouped by topic. Each answer links to the guide that walks you through it step by step.

!!! note "Before you start"

    Most answers assume your NFC-1 is already in Home Assistant. If it isn't yet, follow the [getting started guide](../setup/getting-started/) first.

## Tags

1\. **Which tags does the NFC-1 work with?**

* NTAG and MIFARE Ultralight tags, and MIFARE Classic 1K cards. It reads them, writes URLs, text, and Home Assistant tags to them, and cleans or formats them so you can reuse them.
* Other cards, like transit cards and DESFire cards, are read by their UID (the card's unique ID number) only. They still trigger automations, but the NFC-1 can't read their content or write to them.
* Cards that show a new random UID starting with `08-` on every tap, such as many bank cards, are handled like phones. They turn on **Phone Present** and fire `phone_detected` instead of `tag_scanned`, so they can't be used as tags. See [Supported tags](../additional-info/supported-tags/).

2\. **Which tags should I buy?**

* NTAG213, NTAG215, or NTAG216 tags. They're cheap, widely sold as stickers, cards, and key fobs, and the NFC-1 can read, write, clean, and format all of them.
* NTAG213 holds a short URL or a Home Assistant tag. Pick NTAG215 or NTAG216 if you want to write longer links or text.
* Skip ISO 15693 (NFC-V) tags. The NFC-1 doesn't read them. See [Supported tags](../additional-info/supported-tags/).

3\. **Why is my card's content blank?**

* The NFC-1 reads content only from NTAG, MIFARE Ultralight, and MIFARE Classic tags. Other cards show their UID with an empty **Last Tag Content**. **Last Tag Type**, a diagnostic entity that is disabled by default, shows `Unknown` for them.
* You can still use them to run automations. They fire `tag_scanned` and show up under **Settings → Tags** by their UID. Phones and cards with a random `08-` UID are the exception. They turn on **Phone Present** instead and never update **Last Tag UID**. See [Run automations from tag scans](../examples/scan-tags/).

4\. **How do I find my tag when making an automation?**

* Give it a name first. Go to **Settings → Tags**, click the tag, type a **Name**, and press **Update**. The Tag trigger in the automation editor then lists it by that name.
* Not sure which tag is yours? Scan it, then look at the top of **Settings → Tags**. When it is sorted by **Last scanned**, the tag scanned most recently is listed first.
* With firmware 26.12.4.1 or newer, you can also type a readable ID like `front-door` into **New Tag ID** before you write a Home Assistant tag. It then shows up as **Tag front-door** instead of a random ID. See [Give a tag a readable ID](../examples/write-tags/#give-a-tag-a-readable-id).

![Settings → Tags in Home Assistant sorted by Last scanned, with the tag scanned 8 seconds ago at the top and tags listed by Home Assistant tag ID or UID](/assets/nfc-1-ha-tags-list.png)

5\. **How long can a URL be?**

* Up to 120 characters in the **Write URL** and **Emulation URL** boxes. That keeps a URL within the memory of an NTAG213 tag.
* The `write_url`, `write_text`, and `write_ha_tag` actions accept up to 800 bytes. Plain letters and numbers take 1 byte each, while accented letters and emoji take 2 to 4. Longer messages are refused with **Write refused: longer than 800 characters**, even though the limit counts bytes.
* The tag still needs room for the message, so use an NTAG215 or NTAG216 for long messages. If it doesn't fit, **Last Operation** shows **Write mismatch**, after a green flash and then a red one.

!!! warning "A write that doesn't fit still erases the tag"

    The NFC-1 erases NTAG and MIFARE Ultralight tags before writing, so a message that is too long for the tag leaves it blank. Write the message again on a tag with more memory, like an NTAG215 or NTAG216.

6\. **Does typing a URL without `https://` work?**

* Yes. The NFC-1 adds `https://` for you when you save, so `example.com` becomes `https://example.com` and `homeassistant.local:8123` becomes `https://homeassistant.local:8123`. The box then shows the full URL.
* Links that already start with a prefix like `http://`, `mailto:`, or `tel:` are kept as they are (only the prefix is made lowercase). See [Write tags](../examples/write-tags/).

7\. **What is the difference between Clean and Format?**

* On NTAG and MIFARE Ultralight tags, there is none. Both erase everything on the tag.
* On MIFARE Classic cards, **Clean** erases the card and resets the sectors that still use the default keys. **Format** erases it and sets it up to hold a URL or text, so it reads as an empty NFC tag.
* You don't need either one before writing. A write erases and prepares the tag first. See [Clean and format tags](../examples/clean-and-format-tags/#which-should-i-use).

8\. **Why does the NFC-1 refuse to write while my phone is near?**

* A phone can't be written, cleaned, or formatted. While **Phone Present** is on, the NFC-1 refuses the task, flashes red, and **Last Operation** shows **Write refused: remove the phone and present an NFC tag** (Clean and Format show a matching **Clean refused: remove the phone and present an NFC tag** or **Format refused: remove the phone and present an NFC tag**).
* Move the phone away, wait about 5 seconds for **Phone Present** to turn off, then try again with a tag. See [Phones can't be written](../examples/phones/#phones-cant-be-written).

## Phones and card emulation

9\. **Why does my phone not show up under Settings → Tags?**

* Phones send a new random UID, starting with `08-`, every time the NFC-1 sees them. A tag that changes every tap can't trigger an automation, so the NFC-1 never sends phones to **Settings → Tags**.
* Instead, it turns on **Phone Present** and fires a `phone_detected` event once per visit. A re-tap within about 5 seconds counts as the same visit. Use those to run an automation when any phone is tapped. See [Use phones with the NFC-1](../examples/phones/).

10\. **Can a phone read the NFC-1?**

* Yes. Set an **Emulation URL** and turn on **Card Emulation**. The NFC-1 then acts like a tag and hands the link to any unlocked phone that taps it. See [Let phones tap the NFC-1](../examples/card-emulation/).

11\. **Can the NFC-1 read tags and emulate at the same time?**

* Yes, as long as **Tag Polling** is on. It's on by default, but hidden on the device page. [Act only as a tag](../examples/card-emulation/#act-only-as-a-tag-listen-only) shows how to find it. The NFC-1 switches between reading tags and acting as a tag.
* When a phone taps, the NFC-1 pauses tag reading for up to 5 seconds so the phone can read the link, then goes back to reading. A tag resting on the reader stays reported during the pause.
* To have the NFC-1 act only as a tag, turn off **Tag Polling**. See [Reading and emulating at the same time](../examples/card-emulation/#reading-and-emulating-at-the-same-time).

## LED, buzzer, and automations

12\. **Can I turn off the beeps or the LED flashes?**

* Yes. On the NFC-1's device page, under **Configuration**, turn off **Buzzer** or lower **Volume** for the sounds, and turn off **LED Feedback** or lower **Feedback Brightness** for the flashes. [What the LED and buzzer mean](../examples/led-and-buzzer/) lists every pattern.

13\. **Can I use the LED as a regular light?**

* Yes. Turn off **LED Feedback**, then control **RGB Light** like any other light in Home Assistant. The NFC-1 still shows its status colors at start and when you tap the **boot** button. It has **Slow Pulse**, **Fast Pulse**, and **Armed Pulse** effects. See [Use the RGB light as a normal light](../examples/led-and-buzzer/#use-the-rgb-light-as-a-normal-light).

14\. **Can I play my own sounds on the buzzer?**

* Yes. The `play_buzzer` action plays any RTTTL tune, a short text format for ringtones. See [Play your own tune](../examples/led-and-buzzer/#play-your-own-tune) and the [piezo buzzer guide](../../general/piezo/) for tunes to try.

15\. **Can I write tags from an automation?**

* Yes. The NFC-1 has actions to write a URL, text, or Home Assistant tag, and to clean, format, or cancel. See [Automations and actions](../examples/automations-and-actions/).

16\. **Does the NFC-1 keep working when Home Assistant or the internet is down?**

* It keeps reading tags with LED and buzzer feedback, and it doesn't restart while it waits for Wi-Fi or Home Assistant to come back. Automations need Home Assistant, so they run again once it's back. The NFC-1 only reaches the internet to check for firmware updates.

## Setup and connection

17\. **How do I connect the NFC-1 to Home Assistant?**

* Connect it to your Wi-Fi using one of three methods (Bluetooth, USB, or its **Apollo NFC1 Hotspot**), then add it through the ESPHome integration. The [getting started guide](../setup/getting-started/) covers each way.

18\. **Does Home Assistant ask for an encryption key?**

* No. The NFC-1 firmware ships without an API encryption key, so you add it to Home Assistant with no key to type in. Home Assistant sets an encryption key for you when you add it. To add the NFC-1 to a different Home Assistant later, [factory reset it](../troubleshooting/nfc1-reset-wi-fi-credentials/) first. The **reset** button only restarts it.

19\. **Does the NFC-1 have its own web page?**

* Yes. On the device page, under **Diagnostic**, enable the hidden **IP Address** entity (select the **entities not shown** line). Then open that address in a browser to see and control its entities. The web page doesn't show the device logs.

20\. **Can the NFC-1 be a Bluetooth proxy?**

* Yes. Turn on **Bluetooth Proxy** under **Configuration**. See [NFC-1 Bluetooth proxy](../additional-info/bluetooth-proxy/).

21\. **Does the NFC-1 support Zigbee or Thread?**

* No. The NFC-1 firmware connects over Wi-Fi only. Its ESP32-C6 chip supports Zigbee and Thread, but the firmware doesn't use them.

## Firmware

22\. **How do I update the firmware?**

* From Home Assistant, with the **Firmware Update** entity on the NFC-1's device page. See [Update the NFC-1 firmware](../setup/updating-firmware/).

23\. **How do I try beta firmware?**

* On the NFC-1's device page, under **Configuration**, set **Firmware Channel** to **Beta**, then press **Reinstall Firmware**. Do the same with **Stable** to switch back. See [Switch to beta firmware](../setup/updating-firmware/#switch-to-beta-firmware).

24\. **Can I customize the firmware?**

* Yes. The NFC-1 runs open source ESPHome firmware, and the YAML is on [GitHub](https://github.com/ApolloAutomation/NFC-1). Select **Take Control** on the NFC-1 in ESPHome Device Builder, which copies its YAML so you can edit and flash it. Custom builds need ESPHome 2026.10.1 or newer.

25\. **Which pins does the NFC-1 use?**

* These are the connections on the NFC-1's ESP32-C6, from its firmware:

| Part | Pins |
| --- | --- |
| NXP PN7160 NFC controller (I²C address `0x28`) | SDA GPIO0, SCL GPIO1, IRQ GPIO22, VEN GPIO23, DWL_REQ GPIO21 |
| RGB LED (WS2812) | GPIO5 |
| Buzzer | GPIO6 |
| Boot button | GPIO9 |

## Troubleshooting

26\. **What do the buttons do?**

* The NFC-1 has two buttons beside its USB-C port. **Boot** is the one next to the port. Tap it to show the connection color on the status light, then a green light if the NFC reader is working or red if it isn't. The green or red light stays on until you scan a tag. Hold it for 10 seconds, then let go, to factory reset the NFC-1. See [Reset Wi-Fi credentials](../troubleshooting/nfc1-reset-wi-fi-credentials/).
* **Reset**, farther from the port, restarts the NFC-1. It doesn't clear any settings.
* Hold **boot** while you plug in the NFC-1 to put it in [boot mode](../troubleshooting/nfc1-boot-mode/) for a factory re-flash.

27\. **What do the status light colors mean?**

* Blue is connected to Home Assistant, green is on Wi-Fi but not Home Assistant yet, and yellow is not on Wi-Fi. On its first start, it lights green to show the NFC reader works, blinks light blue while it waits for Wi-Fi, then stays green until you scan a tag. See [First start](../setup/getting-started/#first-start).

28\. **My NFC-1 lights red. What's wrong?**

* Before you've scanned your first tag, or after you tap the **boot** button, solid red means the NFC reader didn't start, and the **NFC Reader** diagnostic entity shows it as disconnected. To make the NFC-1 try the reader again, restart it: unplug it and plug it back in, or press its **reset** button. Tapping **boot** only shows the last result again. If it's still red after a restart, reach out on [Discord](https://link.apolloautomation.com/discord) or at support@apolloautomation.com so we can help.
* Red flashes after a write, clean, or format mean the task failed. Check **Last Operation** for the reason. See [Check the result](../examples/read-and-write-tags/#check-the-result).

29\. **My NFC-1 stopped reading tags. What do I check?**

* Make sure **Mode** is set to **Read**. A write, clean, or format waits for the next tag instead of reading it.
* Make sure **Tag Polling** is on. It's hidden by default. On the device page, under **Configuration**, select the **+1 entity not shown** line and enable **Tag Polling**.
* If **Reader Listen Only** stays on, **Tag Polling** is off and the NFC-1 is only acting as a tag. Turn on **Tag Polling** to read tags again. It also turns on for a few seconds while a phone reads the link. That's normal.
* If the reader goes quiet, the NFC-1 restarts tag reading on its own. If that doesn't help, press **Restart** under **Diagnostic**.

30\. **How do I flash the NFC-1 from scratch?**

* Use the [Apollo installer](https://install.apolloautomation.com/#/nfc-1) over USB. See [Factory re-flash NFC-1](../troubleshooting/nfc1-reflash/).

!!! success "Next step: see everything your NFC-1 can do"

    Find the right guide for scanning, writing, cleaning, phones, and card emulation.

    [Everything your NFC-1 can do](../examples/read-and-write-tags/){ .md-button .md-button--primary }

[Join our Discord if you need more help! :simple-discord:](https://link.apolloautomation.com/discord){ .md-button }
