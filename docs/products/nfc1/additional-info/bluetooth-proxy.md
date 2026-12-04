---
title: NFC-1 Bluetooth proxy
description: Turn on the Bluetooth proxy built into the Apollo NFC-1 firmware so it relays nearby Bluetooth devices to Home Assistant.
---
# NFC-1 Bluetooth proxy

--8<-- "_snippets/bluetooth-proxy/intro.md"

The Bluetooth proxy is already part of the NFC-1 firmware, so there's nothing to flash or edit. It's off out of the box, and one switch turns it on.

!!! note "Before you start"

    Add your NFC-1 to Home Assistant first. The [getting started guide](../../setup/getting-started/) walks you through it.

## Turn on the Bluetooth proxy

1\. Open your NFC-1 in Home Assistant: go to **Settings → Devices & services → ESPHome** and select it.

[![Open your Home Assistant instance and show an integration.](https://my.home-assistant.io/badges/integration.svg)](https://my.home-assistant.io/redirect/integration/?domain=esphome)

2\. Under **Configuration**, turn on **Bluetooth Proxy**.

The NFC-1 starts scanning for Bluetooth devices right away, with no restart. It remembers the setting, so the proxy comes back on by itself after a restart or power cut. Turn **Bluetooth Proxy** off to stop it.

!!! success "Verify it works"

    Open the **Bluetooth advertisement monitor** with the button below to watch nearby BLE devices roll in through your NFC-1. Anything that shows up is ready to add under **Settings → Devices & services → Bluetooth** like any other device.

    [![Open your Home Assistant instance and show your Bluetooth Advertisements.](https://my.home-assistant.io/badges/bluetooth_advertisement_monitor.svg)](https://my.home-assistant.io/redirect/bluetooth_advertisement_monitor/)

[Join our Discord if you need more help! :simple-discord:](https://link.apolloautomation.com/discord){ .md-button }
