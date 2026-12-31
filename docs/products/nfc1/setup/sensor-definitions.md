---
title: NFC-1 sensor definitions
description: Every entity the Apollo NFC-1 exposes in Home Assistant, from tag and phone sensors and write buttons to card emulation, feedback, and diagnostic settings.
---
# NFC-1 sensor definitions

Once your Apollo NFC-1 is in Home Assistant, its device page has controls, sensors, and settings for reading, writing, and emulating tags. Each tab below matches a card on the NFC-1's device page (**Controls**, **Sensors**, **Configuration**, and **Diagnostic**). Each row is one entity: a button, switch, sensor, or setting Home Assistant shows for the device.

!!! note "Before you start"

    Add your NFC-1 to Home Assistant first. The [getting started guide](../getting-started/) walks you through it. Open the device page from **Settings → Devices & services → ESPHome** and select your NFC-1. Some entities are disabled by default. To show one, select the line that says how many entities are not shown, select the entity, select the gear icon, and turn on **Enabled**.

=== "Controls"

    ![Controls card on the NFC-1 device page in Home Assistant, with Mode set to Read, an empty New Tag ID box, the Write URL field, and Press buttons for each tag task](/assets/nfc-1-controls-card.png)

    | Control | What it does |
    |---------|--------------|
    | **Mode** | What the NFC-1 does with the next tag: **Read**, **Write**, **Clean**, or **Format**. Picking **Write**, **Clean**, or **Format** arms that task: the NFC-1 waits for the next tag you hold on it and runs the task on that tag. Picking **Read** cancels it. **Write** puts the URL from **Write URL** on the tag, so set that first. **Mode** goes back to **Read** once the task finishes, is canceled, times out, or can't run on that tag. Always starts as **Read** after a restart. |
    | **Write URL** | The URL that **Write URL Tag** and **Mode: Write** write to a tag. Up to 120 characters. If you leave off `https://`, the NFC-1 adds it for you (`example.com` becomes `https://example.com`). **Card Emulation** doesn't use it. See [Write tags](../../examples/write-tags/). |
    | **Write URL Tag** | Arms a write of the **Write URL** to the next tag you present. |
    | **New Tag ID** | The tag ID that **Write New HA Tag** uses, so the tag shows up under **Settings → Tags** with a name you can read. Up to 48 characters. After you press Enter, the box shows the cleaned-up ID: lowercase letters and numbers, with a dash in place of spaces and other characters (`Front Door` becomes `front-door`). Leave it empty for a random ID. It empties itself after a verified write, so the next tag doesn't reuse the ID. Using an ID that already exists makes a second tag that runs the same automations. Needs firmware 26.12.4.1 or newer. See [Write tags](../../examples/write-tags/). |
    | **Write New HA Tag** | Arms a write of a new Home Assistant tag to the next tag you present. It uses the ID in **New Tag ID**, or a random ID if that box is empty. |
    | **Clean Tag** | Arms a clean of the next tag you present, which removes the data on it so you can reuse it. |
    | **Format Tag** | Arms a format of the next tag you present. On NTAG and MIFARE Ultralight tags, format does the same as clean. On MIFARE Classic tags, it sets the tag up to hold NFC data. See [Clean and format tags](../../examples/clean-and-format-tags/). |
    | **Cancel Tag Operation** | Cancels an armed write, clean, or format and puts the NFC-1 back in **Read** mode. |
    | **RGB Light** | The NFC-1's RGB LED, with **Slow Pulse**, **Fast Pulse**, and **Armed Pulse** effects. While **LED Feedback** is on, scans and tag tasks take over the LED. Turn off **LED Feedback** (on the **Configuration** card) to use it as a regular light. The startup status color and a tap of the **boot** button still light the LED even with **LED Feedback** off, and after a tap the reader check stays lit until you scan a tag. See [What the LED and buzzer mean](../../examples/led-and-buzzer/). |
    | **NFC Event** | Sends an event to Home Assistant for each tag scan, tag removal, phone tap, emulated read, and step of a tag task. Use it as a trigger in automations. See [NFC Event types](../../examples/read-and-write-tags/#nfc-event-types) and [Automations and actions](../../examples/automations-and-actions/). |

=== "Sensors"

    ![Sensors card on the NFC-1 device page showing Last Operation as Write verified, the last tag's Home Assistant tag ID, content, and UID, Phone Present and Tag Present off, and the NFC Event entity on the Events card below](/assets/nfc-1-sensors-card.png)

    | Sensor | What it reports |
    |--------|-----------------|
    | **Tag Present** | On while a tag is on the reader. Phones never turn it on. |
    | **Phone Present** | On while a phone is on the reader. Turns off about 5 seconds after the phone leaves. See [Use phones with the NFC-1](../../examples/phones/). |
    | **Last Tag** | The Home Assistant tag ID of the last tag scanned, or its UID (the serial number built into every tag) when the tag doesn't carry a Home Assistant tag. This is the ID the tag shows under **Settings → Tags**. Phones never change it. |
    | **Last Tag UID** | The UID of the last tag scanned, written as pairs of characters separated by dashes (for example, `04-A1-...`). |
    | **Last Tag Content** | The content of the first non-empty record on the last tag scanned, such as a URL or a line of text. Up to 250 characters. Empty if the tag is blank or its content can't be read. |
    | **Last Operation** | The result of the last write, clean, format, or card emulation change, such as **Waiting for tag**, **Write verified**, **Write mismatch**, **Timed out**, **Cancelled**, or **Emulated tag read by phone**. See [Check the result](../../examples/read-and-write-tags/#check-the-result). |

=== "Configuration"

    ![Configuration card on the NFC-1 device page with switches for Bluetooth Proxy, Buzzer, Card Emulation, HA App Record, and LED Feedback, plus the Emulation URL, Feedback Brightness, Firmware Channel, Mode Timeout, and Volume settings](/assets/nfc-1-configuration-card.png)

    | Setting | Default | What it does |
    |---------|:-------:|--------------|
    | **Mode Timeout** | 30 s | How long the NFC-1 waits for a tag after you arm a write, clean, or format, from 5 to 300 seconds in steps of 5. |
    | **Emulation URL** | Empty | The URL the NFC-1 hands to a phone while **Card Emulation** is on. Up to 120 characters. If you leave off `https://`, the NFC-1 adds it for you (`example.com` becomes `https://example.com`). Changing it updates the link right away while **Card Emulation** is on. |
    | **Card Emulation** | Off | Makes the NFC-1 act as a tag that holds the **Emulation URL**, so a phone tapped on it opens that link. Works while **Tag Polling** is on, so the NFC-1 keeps reading tags at the same time. Set **Emulation URL** first. If it's empty, the switch turns itself back off. See [Card emulation](../../examples/card-emulation/). |
    | **HA App Record** | On | Adds a hidden note to Home Assistant tag links that the NFC-1 writes or emulates. It tells Android phones to open the Home Assistant app. iPhones ignore it, and other URLs never get it. |
    | **Buzzer** | On | Turns the beeps for scans, phone taps, tasks, and errors on or off. |
    | **Volume** | 50% | Buzzer volume, from 0 to 100%. |
    | **LED Feedback** | On | Turns the LED flashes for scans, phone taps, tasks, and errors on or off. While it's off, scans, phone taps, and tag tasks no longer flash the LED, but the startup status color and the first-boot and Wi-Fi setup lights still show. |
    | **Feedback Brightness** | 100% | How bright the LED feedback flashes and the armed pulse are, from 1 to 100%. |
    | **Bluetooth Proxy** | Off | Lets the NFC-1 act as a Bluetooth proxy for Home Assistant, extending Bluetooth range to nearby devices. See [Bluetooth proxy](../../additional-info/bluetooth-proxy/). |
    | **Tag Polling** | On | Turns tag reading on or off. It stays on when the reader pauses for a phone or while **Card Emulation** is on. To have the NFC-1 act only as a tag, turn on **Card Emulation** and turn off **Tag Polling**. Disabled by default (see **Before you start** to show it). |
    | **Firmware Channel** | Stable | Which firmware channel the NFC-1 updates from. **Beta** gets new features earlier but is less tested than **Stable**. See [Update the NFC-1 firmware](../updating-firmware/#switch-to-beta-firmware). |
    | **Firmware Update** | n/a | Shows whether a newer firmware is available on the selected channel and installs it, straight from Home Assistant. The NFC-1 checks every 6 hours, each time it connects to Wi-Fi, and each time you change **Firmware Channel**. See [Update the NFC-1 firmware](../updating-firmware/). |
    | **Reinstall Firmware** | n/a | Installs the latest firmware from the selected channel, even if it's the version you already have or older. **Firmware Update** already offers any channel version that differs from yours, so use this button when you want to reinstall the same version or **Firmware Update** isn't offering the channel's firmware. If the NFC-1 can't fetch that channel's firmware details within 20 seconds, it installs nothing. |

=== "Diagnostic"

    ![Diagnostic card on the NFC-1 device page showing Apollo Firmware Version, ESP Temperature, ESPHome Version, NFC Reader and Online as Connected, Reader Listen Only off, a Restart button, RSSI, and Uptime](/assets/nfc-1-diagnostic-card.png)

    | Entity | What it shows |
    |--------|---------------|
    | **Online** | Connection status of the device to Home Assistant. |
    | **ESP Temperature** | Internal temperature of the ESP32-C6 chip. Runs warmer than the room because of the processor and Wi-Fi radio. |
    | **Uptime** | How long the device has been running since its last restart. |
    | **NFC Reader** | Whether the NFC reader chip is working. It only shows **Disconnected** after the chip fails to start several times in a row. If it does, restart the NFC-1, and contact Apollo support if it stays disconnected. |
    | **Reader Listen Only** | On while **Card Emulation** is on and the reader isn't reading tags. That happens when **Tag Polling** is off, or for a few seconds while a phone reads the **Emulation URL**. See [Act only as a tag](../../examples/card-emulation/#act-only-as-a-tag-listen-only). |
    | **Last Tag Type** | The type of the last tag scanned: **NFC Forum Type 2**, **Mifare Classic**, or **Unknown**. Disabled by default. See [Supported tags](../../additional-info/supported-tags/). |
    | **RSSI** | Wi-Fi signal strength in dBm. Closer to 0 is stronger. Around -70 or lower can cause dropouts. |
    | **IP Address**, **Connected SSID**, **Connected BSSID**, **MAC Address** | Wi-Fi connection details. Disabled by default. |
    | **ESPHome Version** | The ESPHome version the firmware was compiled with. |
    | **Apollo Firmware Version** | The Apollo firmware build installed on the device (for example, `26.12.3.1`). |
    | **Reset Reason** | Why the device last restarted. Helpful when Apollo support asks for it. Disabled by default. |
    | **Free Heap** | How much free memory the device has. Disabled by default. |
    | **Loop Time** | How long the device's main loop takes to run, updated every 60 seconds. Disabled by default. |
    | **Restart** | Restarts the device. Helpful for troubleshooting or refreshing the connection. |
    | **Restart (Safe Mode)** | Restarts into safe mode for 5 minutes. The NFC-1 connects to Wi-Fi but skips its normal features, so you can install firmware over the network if a bad update keeps it from starting. Disabled by default. |
    | **Factory Reset** | Erases settings and Wi-Fi details and returns the device to its firmware defaults. Disabled by default. Holding the NFC-1's **boot** button (the one next to the USB-C port) for 10 seconds and then letting go does the same (don't hold it while plugging in, which starts boot mode). See [Reset Wi-Fi credentials](../../troubleshooting/nfc1-reset-wi-fi-credentials/). |

!!! success "Next step: put your NFC-1 to work"

    You know what every entity does. Next, pick a guide for scanning, writing, phones, or card emulation.

    [Everything your NFC-1 can do](../../examples/read-and-write-tags/){ .md-button .md-button--primary }

[Join our Discord if you need more help! :simple-discord:](https://link.apolloautomation.com/discord){ .md-button }
