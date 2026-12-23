---
title: H-3 Bluetooth proxy
description: Turn on the Bluetooth proxy built into the Apollo H-3 Smart firmware so it relays nearby Bluetooth devices to Home Assistant.
---
# H-3 Bluetooth proxy

--8<-- "_snippets/bluetooth-proxy/intro.md"

The Bluetooth proxy is part of the H-3's Smart (Wi-Fi) firmware. The Basic (No Wi-Fi) firmware the ornament ships with doesn't include it, so [reflash to the Smart firmware](../../troubleshooting/reflash/) first. After that, the proxy stays off until you turn it on, and one switch does it.

!!! note "Before you start"

    Flash the Smart (Wi-Fi) firmware and add your H-3 to Home Assistant first. The [getting started guide](../../setup/getting-started/) walks you through it.

!!! warning "The H-3 has to stay awake"

    The Bluetooth proxy only works while the H-3 is awake. The **Prevent Sleep** switch under **Configuration** keeps it awake, and it starts out on with the Smart firmware, so leave it on. If you turn it off, the H-3 goes to sleep and stops relaying. Staying awake drains the AA batteries faster, so USB power is the better fit for a proxy.

## Turn on the Bluetooth proxy

--8<-- "_snippets/bluetooth-proxy/switch-steps.md"

[Join our Discord if you need more help! :simple-discord:](https://link.apolloautomation.com/discord){ .md-button }
