---
title: NFC-1 introduction
description: Meet the Apollo NFC-1, an ESPHome NFC reader, writer, and emulator that works with Homey through the Apollo Automation app.
---
# NFC-1 introduction

![The Apollo NFC-1 with its white case open on a wooden table, showing the green circuit board with the Apollo logo and NFC-1 REV-1 printed on it](/assets/nfc-1-hero.jpg)

The Apollo NFC-1 is an NFC reader, writer, and emulator that runs ESPHome. Add it to Homey with the Apollo Automation app, tap a tag on it, and start a flow.

!!! note "Needs version 2.5.0 of the Apollo Automation app"

    Homey support for the NFC-1 arrives in version 2.5.0 of the Apollo Automation app. Update the app on your Homey before you add your NFC-1.

**Start flows with a tap:** Every tag you tap fires a **When** card in Homey, with the tag's ID, UID, and content as tokens. Pick one of the last tags the reader saw to start a flow for that tag only. Use a tag by the door, the bed, or your desk to arm the alarm, start a bedtime scene, or switch on work mode.

**Write, clean, and format tags:** Write the saved URL or a brand-new tag ID to the next tag, from a flow card or a button on the device. After every write, the NFC-1 reads the tag back to check it. Clean or format a tag to reuse it.

**Card emulation:** Turn on **Card Emulation** on the NFC-1's web page and it acts as a tag itself. Visitors tap their phone on it to open a link, such as your guest page or a menu.

**Feedback you can see and hear:** An RGB LED and a buzzer confirm every scan, write, and error. Adjust the brightness and volume in the device's settings in Homey, or turn either one off.

**Local control:** The NFC-1 talks to Homey directly on your own network, with no cloud account. It keeps reading tags and doesn't restart while it waits for Wi-Fi to come back.

## What's in the box

- NFC-1

![The Apollo NFC-1 in its closed white case on a wooden table](/assets/nfc-1-case.jpg)

## Product details

| Spec | Detail |
| --- | --- |
| **NFC controller** | NXP PN7160 |
| **Microcontroller** | ESP32-C6 with 8MB flash |
| **Connectivity** | Wi-Fi and Bluetooth LE |
| **Tag modes** | Read, Write, Clean, Format |
| **Supported tags** | NTAG / MIFARE Ultralight and MIFARE Classic |
| **Feedback** | RGB LED and buzzer, with adjustable brightness and volume |
| **Buttons** | Two, beside the USB-C port. **Boot**, next to the port: tap it to show the connection status, then a green (OK) or red (fault) light for the NFC reader. Hold it for 10 seconds, then let go, to factory reset (this erases Wi-Fi and settings; see [Reset Wi-Fi credentials](../troubleshooting/nfc1-reset-wi-fi-credentials/)). **Reset**, farther from the port: restarts the NFC-1. |
| **Setup** | USB serial from the Apollo installer, plus a Wi-Fi fallback hotspot |
| **Homey** | Apollo Automation app, version 2.5.0 and later |
| **Firmware** | Open source ESPHome, with Stable and Beta channels and over-the-air updates. Source on [GitHub](https://github.com/ApolloAutomation/NFC-1). |

[Get started with your NFC-1 :material-arrow-right:](../setup/getting-started/){ .md-button .md-button--primary }
[Join our Discord if you need more help! :simple-discord:](https://link.apolloautomation.com/discord){ .md-button }
