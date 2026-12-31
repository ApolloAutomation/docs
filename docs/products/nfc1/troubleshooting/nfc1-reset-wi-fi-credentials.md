---
title: Reset Wi-Fi credentials on your NFC-1
description: Factory reset the Apollo NFC-1 with its boot button or from Home Assistant to clear its Wi-Fi details and bring back its setup hotspot.
---
# Reset Wi-Fi credentials on your NFC-1

Moving your Apollo NFC-1 to a new Wi-Fi network, or starting over? A factory reset clears its Wi-Fi details so it broadcasts its setup hotspot again, ready for new ones.

!!! warning "A factory reset clears every setting"

    Along with the Wi-Fi details, a factory reset returns every setting to its default, including **Write URL**, **Emulation URL**, **Card Emulation**, **Volume**, and **Firmware Channel**. Write down anything you want to keep first.

## Reset with the boot button

Use this when the NFC-1 can't reach your network, for example after you change your Wi-Fi password. The factory reset is on the **boot** button, the one next to the USB-C port. The **reset** button, farther from the port, only restarts the NFC-1.

1\. Plug the NFC-1 into power.

2\. Press and hold **boot** for at least 10 seconds, then let go. The NFC-1 resets when you let go of the button.

![The end of the NFC-1 case with arrows labeling the reset button on the left and the boot button between it and the USB-C port](/assets/nfc-1-reset-boot-buttons.jpg)

!!! tip "Short presses don't reset"

    Releasing **boot** before 3 seconds shows the status light instead, and releasing it between 3 and 10 seconds does nothing. Hold it for the full 10 seconds.

## Reset from Home Assistant

Use this while the NFC-1 is still connected to Home Assistant.

1\. Open your NFC-1 in Home Assistant: go to **Settings → Devices & services → ESPHome** and select it.

[![Open your Home Assistant instance and show an integration.](https://my.home-assistant.io/badges/integration.svg)](https://my.home-assistant.io/redirect/integration/?domain=esphome)

2\. Under **Diagnostic**, find **Factory Reset**. It's disabled by default, so open the hidden entities, select **Factory Reset**, and enable it.

3\. Press **Factory Reset**.

## Join the hotspot again

After the reset, the NFC-1 starts up as if it were new. Its LED runs the [first start check](../../setup/getting-started/#first-start) again, and it broadcasts the **Apollo NFC1 Hotspot** network.

1\. On your phone or computer, connect to **Apollo NFC1 Hotspot**.

2\. Select the Wi-Fi network you want your NFC-1 to join, type in your Wi-Fi password, then click **Save**.

You can also set it up over Bluetooth or USB instead. The [getting started guide](../../setup/getting-started/#connect-to-your-network) covers every way.

!!! success "Next step: check it's back in Home Assistant"

    Once your NFC-1 is on your Wi-Fi, make sure it shows up in Home Assistant, adding it again if it's listed as discovered, then scan a tag to finish the first start check.

    [Add to Home Assistant](../../setup/getting-started/#add-to-home-assistant){ .md-button .md-button--primary }

[Join our Discord if you need more help! :simple-discord:](https://link.apolloautomation.com/discord){ .md-button }
