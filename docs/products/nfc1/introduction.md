---
title: NFC-1 introduction
description: Meet the Apollo NFC-1, an ESPHome NFC reader, writer, and emulator for Home Assistant built on the NXP PN7160 and an ESP32-C6.
---
# NFC-1 introduction

![The Apollo NFC-1 with its white case open on a wooden table, showing the green circuit board with the Apollo logo and NFC-1 REV-1 printed on it](/assets/nfc-1-hero.jpg)

The Apollo NFC-1 is an NFC reader, writer, and emulator that runs ESPHome and connects to Home Assistant. Tap a tag or card on it and Home Assistant gets a tag scan, ready to run an automation.

**Scan tags into Home Assistant:** Each tag you tap shows up under **Settings → Tags** in Home Assistant. Its ID number (UID) and anything stored on it appear on the NFC-1's device page (**Settings → Devices & services → ESPHome**). Use a tag by the door, the bed, or your desk to arm the alarm, start a bedtime scene, or switch on work mode.

**Write, clean, and format tags:** Write a link or a Home Assistant tag ID (so Home Assistant knows the tag on every scan) from your dashboard, or a line of text from a Home Assistant action, with no phone app needed. Type `example.com` and the NFC-1 adds the `https://` for you. After every write, clean, or format, the NFC-1 reads the tag back to check it, so hold the tag still for a moment. Clean or format a tag to wipe it and reuse it. **Clean** erases a tag. On a MIFARE Classic card, **Clean** puts it back to its factory state, while **Format** sets it up to hold a link or Home Assistant tag.

**Card emulation:** Set an **Emulation URL**, then turn on **Card Emulation**, and the NFC-1 acts as a tag itself. Anyone can tap an unlocked phone on the NFC-1 to open that link, such as your guest Wi-Fi page or a menu. As long as **Tag Polling** is on (the default), it keeps reading your tags at the same time, pausing for up to 5 seconds when a phone arrives so the phone can grab the link. If the link is a Home Assistant tag, you can also have the tap open the Home Assistant app on Android phones (with **HA App Record** on).

**Phone detection:** The NFC-1 can tell a phone from a tag. A phone tap turns on **Phone Present** and fires one `phone_detected` event (while **Tag Polling** is on), but never shows up as a tag or clutters **Settings → Tags**. Write, clean, and format refuse to run on a phone, so you can't wipe one by mistake.

**Automations and actions:** Trigger automations from a tag scan, a phone tap, or a phone opening the card emulation link. Home Assistant actions let your automations write tags, change the emulated link, and play a tune.

**Feedback you can see and hear:** An RGB LED and a buzzer let you know when a scan or write works, and when something goes wrong. Adjust the brightness and volume, or turn either one off.

**Bluetooth proxy:** If some Bluetooth sensors are too far from Home Assistant, turn on the NFC-1's [Bluetooth proxy](../additional-info/bluetooth-proxy/). It passes signals from nearby Bluetooth Low Energy (BLE) devices to Home Assistant.

**Updates over the air:** [Update the firmware](../setup/updating-firmware/) from Home Assistant, on the Stable or Beta channel.

**Local control:** Your home runs on your own network. Your devices keep working even if your internet goes down or Apollo goes away. The NFC-1 also keeps reading tags and doesn't restart while it waits for Wi-Fi or Home Assistant to come back.

## Guides

Pick the guide for what you want to do. Each one walks you through it step by step.

- [Get started](../setup/getting-started/): connect the NFC-1 to Wi-Fi and Home Assistant, and scan your first tag.
- [Run automations from tag scans](../examples/scan-tags/): name a tag and turn a tap into an automation.
- [Write tags](../examples/write-tags/): put a link, text, or a Home Assistant tag on a tag.
- [Clean and format tags](../examples/clean-and-format-tags/): wipe a tag so you can reuse it.
- [Let phones tap the NFC-1 (card emulation)](../examples/card-emulation/): share a link, so phones that tap the NFC-1 open a web page.
- [Use phones with the NFC-1](../examples/phones/): detect phone taps, and run an automation when a phone touches the NFC-1.
- [Automations and actions](../examples/automations-and-actions/): use events and Home Assistant actions to control the NFC-1.
- [What the LED and buzzer mean](../examples/led-and-buzzer/): learn every color and sound, and change brightness and volume.
- [Supported tags](../additional-info/supported-tags/): which tags work and what the NFC-1 can do with each.
- [Sensor definitions](../setup/sensor-definitions/): every control, sensor, and setting on the device page.
- [Bluetooth proxy](../additional-info/bluetooth-proxy/): relay nearby Bluetooth devices to Home Assistant.
- [Update the firmware](../setup/updating-firmware/): install updates and switch between Stable and Beta.
- [FAQ](../faq/): answers to common questions.

## What's in the box

- NFC-1

![The Apollo NFC-1 in its closed white case on a wooden table](/assets/nfc-1-case.jpg)

## Product details

| Spec | Detail |
| --- | --- |
| **NFC controller** | NXP PN7160 |
| **Microcontroller** | ESP32-C6 with 8MB flash |
| **Connectivity** | Wi-Fi and Bluetooth LE. The chip also has Zigbee and Thread radios, but the NFC-1 firmware doesn't use them (see the [FAQ](../faq/)). |
| **Tag modes** | **Read**, **Write**, **Clean**, **Format** |
| **Write types** | URLs, text, and Home Assistant tags, with an automatic check after each write. Up to 120 characters from the dashboard, or 800 from a Home Assistant action. |
| **Card emulation** | Acts as a tag for phones to tap while still reading tags. Can open the Home Assistant app on Android phones when the link is a Home Assistant tag. |
| **Phone detection** | Tells phones apart from tags, with a **Phone Present** sensor and a `phone_detected` event. |
| **Supported tags** | Read, write, clean, and format NTAG / MIFARE Ultralight and MIFARE Classic 1K (default keys). Other NFC-A cards scan by UID only. NFC-B, NFC-F, and ISO 15693 (NFC-V) tags aren't detected. |
| **Feedback** | RGB LED and buzzer, with adjustable brightness and volume. |
| **Buttons** | Two, beside the USB-C port. **Boot**, next to the port: tap it to show the connection status, then a green (OK) or red (fault) light for the NFC reader. Hold it for 10 seconds, then let go, to factory reset (this erases Wi-Fi and settings; see [Reset Wi-Fi credentials](../troubleshooting/nfc1-reset-wi-fi-credentials/)). **Reset**, farther from the port: restarts the NFC-1. |
| **Setup** | Set up Wi-Fi from your phone over Bluetooth or from a computer over USB (using Improv), or connect to the **Apollo NFC1 Hotspot** as a fallback. |
| **Firmware** | Open source ESPHome, with Stable and Beta channels and over-the-air updates. Custom builds need ESPHome 2026.10.1 or newer. Source on [GitHub](https://github.com/ApolloAutomation/NFC-1). |

[Get started with your NFC-1 :material-arrow-right:](../setup/getting-started/){ .md-button .md-button--primary }
[Join our Discord if you need more help! :simple-discord:](https://link.apolloautomation.com/discord){ .md-button }
