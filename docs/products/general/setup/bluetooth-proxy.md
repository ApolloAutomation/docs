---
title: Bluetooth proxy setup
description: Tutorial for how to turn your Apollo device into a BLE proxy!
---
# Bluetooth proxy

--8<-- "_snippets/bluetooth-proxy/intro.md"

!!! tip "Check for a Bluetooth Proxy switch first"

    The AIR-1, MSR-1, MSR-2, CAST-1, CAST PRO-1, H-3, and NFC-1 firmware already includes the Bluetooth proxy. Open your device under **Settings → Devices & services → ESPHome** and look for **Bluetooth Proxy** under **Configuration**. If it's there, turn it on and you're done, with nothing to flash. Each device's own Bluetooth proxy page has the steps: [AIR-1](../../../air1/additional-info/bluetooth-proxy/), [MSR-1](../../../msr1/additional-info/bluetooth-proxy/), [MSR-2](../../../msr2/additional-info/bluetooth-proxy/), [CAST-1](../../../cast1/additional-info/bluetooth-proxy/), [CAST PRO-1](../../../castpro1/additional-info/bluetooth-proxy/), [H-3](../../../h3/additional-info/bluetooth-proxy/), and [NFC-1](../../../nfc1/additional-info/bluetooth-proxy/).

## Method 1: Switch to \_BLE.yaml firmware

Select your product below to see the full walkthrough.

=== "AIR-1"

    --8<-- "_snippets/bluetooth-proxy/method1-air-1.md"

=== "MSR-1"

    --8<-- "_snippets/bluetooth-proxy/method1-msr-1.md"

=== "MSR-2"

    --8<-- "_snippets/bluetooth-proxy/method1-msr-2.md"

=== "MTR-1"

    --8<-- "_snippets/bluetooth-proxy/method1-mtr-1.md"

=== "R PRO-1"

    --8<-- "_snippets/bluetooth-proxy/no-ble-fork-tab.md"

=== "PUMP-1"

    --8<-- "_snippets/bluetooth-proxy/no-ble-fork-tab.md"

=== "PLT-1"

    --8<-- "_snippets/bluetooth-proxy/method1-plt-1.md"

=== "PLT-1B"

    --8<-- "_snippets/bluetooth-proxy/method1-plt-1b.md"

=== "TEMP-1"

    --8<-- "_snippets/bluetooth-proxy/method1-temp-1.md"

=== "TEMP-1B"

    --8<-- "_snippets/bluetooth-proxy/method1-temp-1b.md"

=== "BTN-1"

    !!! info "This product needs Method 2"

        This product does not have a prebuilt \_BLE.yaml firmware, so Method 1 does not apply. Scroll down and follow **Method 2** to add the BLE proxy yaml to your existing config by hand.

        Sleep must be disabled for the BTN-1 to work as a Bluetooth Proxy. See the [Prevent Sleep guide](https://wiki.apolloautomation.com/products/btn1/additional-info/prevent-sleep/).

=== "NFC-1"

    !!! info "The NFC-1 has a Bluetooth Proxy switch"

        The Bluetooth proxy is already part of the NFC-1 firmware, so you don't need Method 1 or Method 2. Turn on **Bluetooth Proxy** under **Configuration** on the NFC-1's device page. See [NFC-1 Bluetooth proxy](../../../nfc1/additional-info/bluetooth-proxy/) for the steps.

---

## Method 2: Manually enter the BLE proxy YAML

This method works the same on every product.

--8<-- "_snippets/bluetooth-proxy/method2.md"
