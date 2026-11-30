---
title: NFC-1 FAQ
description: Answers to common questions about the Apollo NFC-1 NFC reader, writer, and emulator, from supported tags and card emulation to setup, firmware, and troubleshooting.
---
# NFC-1 FAQ

Answers to common questions about the Apollo NFC-1, grouped by topic.

## Tags and features

1\. **Which tags does the NFC-1 work with?**

* NTAG and MIFARE Ultralight tags, and MIFARE Classic cards. It reads them, writes URLs, text, and Home Assistant tags to them, and cleans or formats them so you can reuse them.

2\. **How long can a URL be?**

* Up to 120 characters for both **Write URL** and **Emulation URL**. That keeps a URL record within the memory of an NTAG213 tag.

3\. **Can I use my phone as a tag?**

* Not reliably. A phone held to the NFC-1 can show up with a random UID that starts with `08-` and changes every time, so the NFC-1 doesn't report it to **Settings → Tags**. Use a real tag or card for automations, or write a Home Assistant tag that phones with the Home Assistant app can scan.

4\. **Can a phone read the NFC-1?**

* Yes. Turn on **Card Emulation** and the NFC-1 acts as a tag that hands phones the **Emulation URL**. See [Card emulation](examples/read-and-write-tags.md#card-emulation).

5\. **Can I turn off the beeps or the LED flashes?**

* Yes. Turn off **Buzzer** or lower **Volume** for the sounds, and turn off **LED Feedback** or lower **Feedback Brightness** for the flashes. [What the LED and buzzer mean](examples/read-and-write-tags.md#what-the-led-and-buzzer-mean) lists every pattern.

6\. **Can I use the LED as a regular light?**

* Yes. Turn off **LED Feedback**, then control **RGB Light** like any other light in Home Assistant. It has **Slow Pulse**, **Fast Pulse**, and **Armed Pulse** effects.

7\. **Can I play my own sounds on the buzzer?**

* Yes. The `play_buzzer` action plays any RTTTL tune. See [Use actions in automations](examples/read-and-write-tags.md#use-actions-in-automations) and the [piezo buzzer guide](../general/piezo.md) for tunes to try.

8\. **Does the NFC-1 keep working when Home Assistant or the internet is down?**

* It keeps reading tags with LED and buzzer feedback, and it doesn't restart while it waits for Wi-Fi or Home Assistant to come back. It only reaches the internet to check for firmware updates.

## Setup and connection

9\. **How do I connect the NFC-1 to Home Assistant?**

* Get it on your Wi-Fi over Bluetooth, USB, or its hotspot, then add it through the ESPHome integration. The [getting started guide](setup/getting-started.md) covers each way.

10\. **Does Home Assistant ask for an encryption key?**

* No. The NFC-1 firmware ships without an API encryption key, so you add it to Home Assistant with no key to type in.

11\. **Does the NFC-1 have its own web page?**

* Yes. Open its IP address in a browser to see and control its entities. Find the address with the **IP Address** diagnostic entity, which is disabled by default, so enable it first. The web page doesn't show the device logs.

12\. **Can the NFC-1 be a Bluetooth proxy?**

* Yes. Turn on **Bluetooth Proxy** under **Configuration**. See [NFC-1 Bluetooth proxy](additional-info/bluetooth-proxy.md).

13\. **Does the NFC-1 support Zigbee or Thread?**

* Its ESP32-C6 supports them at the chip level, but the NFC-1 firmware connects over Wi-Fi.

## Firmware

14\. **How do I update the firmware?**

* From Home Assistant, with the **Firmware Update** entity on the NFC-1's device page. See [Update the NFC-1 firmware](setup/updating-firmware.md).

15\. **How do I try beta firmware?**

* Set **Firmware Channel** to **Beta**, then press **Reinstall Firmware**. Do the same with **Stable** to switch back. See [Switch to beta firmware](setup/updating-firmware.md#switch-to-beta-firmware).

16\. **Can I customize the firmware?**

* Yes. The NFC-1 runs open source ESPHome firmware, and the YAML is on [GitHub](https://github.com/ApolloAutomation/NFC-1). Take control of it in ESPHome Device Builder to build your own version. Custom builds need ESPHome 2026.10.1 or newer.

17\. **Which pins does the NFC-1 use?**

* These are the connections on the NFC-1's ESP32-C6, from its firmware:

| Part | Pins |
| --- | --- |
| NXP PN7160 NFC controller (I²C address `0x28`) | SDA GPIO0, SCL GPIO1, IRQ GPIO22, VEN GPIO23, DWL_REQ GPIO21 |
| RGB LED (WS2812) | GPIO5 |
| Buzzer | GPIO6 |
| Button | GPIO9 |

## Troubleshooting

18\. **What does the button do?**

* Tap it to show the connection color on the status light, then a green light if the NFC reader is working or red if it isn't. Hold it for 10 seconds to factory reset the NFC-1. See [Reset Wi-Fi credentials](troubleshooting/nfc1-reset-wi-fi-credentials.md).

19\. **What do the status light colors mean?**

* Blue is connected to Home Assistant, green is on Wi-Fi but not Home Assistant yet, and yellow is not on Wi-Fi. A first start looks different. See [Check the status light](setup/getting-started.md#check-the-status-light).

20\. **My NFC-1 lights red. What's wrong?**

* The NFC reader didn't start, and the **NFC Reader** diagnostic entity shows it as disconnected. Reach out on [Discord](https://link.apolloautomation.com/discord) or at support@apolloautomation.com so we can help.

21\. **My NFC-1 stopped reading tags. What do I check?**

* Make sure **Mode** is set to **Read**. A write, clean, or format waits for the next tag instead of reading it.
* Make sure **Tag Polling** is on. It's disabled in Home Assistant by default, so enable the entity to check it.
* If the reader goes quiet, the NFC-1 restarts tag reading on its own. If that doesn't help, press **Restart** under **Diagnostic**.

22\. **How do I flash the NFC-1 from scratch?**

* Use the [Apollo installer](https://install.apolloautomation.com/#/nfc-1) over USB. See [Factory re-flash NFC-1](troubleshooting/nfc1-reflash.md).

[Join our Discord if you need more help! :simple-discord:](https://link.apolloautomation.com/discord){ .md-button }
