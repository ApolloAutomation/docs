---
title: MSR-1 Bluetooth proxy
description: Tutorial for how to turn your MSR-1 into a BLE proxy!
---
# MSR-1 Bluetooth proxy

--8<-- "_snippets/bluetooth-proxy/intro.md"

Select a method below. The quickest is the **Bluetooth Proxy** switch on your MSR-1's device page. Method 1 switches your MSR-1 to the prebuilt MSR-1_BLE.yaml firmware. Method 2 adds the BLE proxy yaml to your existing config by hand.

=== "Turn on the Bluetooth Proxy switch"

    Current MSR-1 firmware already includes the Bluetooth proxy, so there's nothing to flash or edit. Try this first.

    --8<-- "_snippets/bluetooth-proxy/switch-steps.md"

    !!! note "No Bluetooth Proxy switch?"

        Your MSR-1 is running older firmware. Update its firmware and check again, or use one of the other methods on this page.

=== "Method 1: MSR-1_BLE.yaml firmware"

    --8<-- "_snippets/bluetooth-proxy/method1-msr-1.md"

=== "Method 2: Manually enter the BLE proxy yaml"

    --8<-- "_snippets/bluetooth-proxy/method2.md"