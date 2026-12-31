---
title: Reset Wi-Fi credentials on your NFC-1
description: Factory reset the Apollo NFC-1 with its boot button to clear its Wi-Fi details and bring back its setup hotspot, then add it back to Homey.
---
# Reset Wi-Fi credentials on your NFC-1

Moving your Apollo NFC-1 to a new Wi-Fi network, or starting over? A factory reset clears its Wi-Fi details so it broadcasts its setup hotspot again, ready for new ones.

!!! warning "A factory reset clears every setting"

    Along with the Wi-Fi details, a factory reset returns every setting to its default, including **Write URL**, **Emulation URL**, **Card Emulation**, the buzzer volume, and the firmware channel. Write down anything you want to keep first.

## Reset with the boot button

Use this when the NFC-1 can't reach your network, for example after you change your Wi-Fi password. The factory reset is on the **boot** button, the one next to the USB-C port. The **reset** button, farther from the port, only restarts the NFC-1.

1\. Plug the NFC-1 into power.

2\. Press and hold **boot** for at least 10 seconds, then let go. The NFC-1 resets when you let go of the button.

![The end of the NFC-1 case with arrows labeling the reset button on the left and the boot button between it and the USB-C port](/assets/nfc-1-reset-boot-buttons.jpg)

!!! tip "Short presses don't reset"

    Releasing **boot** before 3 seconds shows the status light instead, and releasing it between 3 and 10 seconds does nothing. Hold it for the full 10 seconds.

## Join the hotspot again

After the reset, the NFC-1 starts up as if it were new and broadcasts the **Apollo NFC1 Hotspot** network.

1\. On your phone or computer, connect to **Apollo NFC1 Hotspot**.

2\. Select the Wi-Fi network you want your NFC-1 to join, type in your Wi-Fi password, then click **Save**.

You can also set it up over USB instead. The [getting started guide](../../setup/getting-started/#connect-to-your-network) covers both ways.

!!! success "Next step: check it's back in Homey"

    Once your NFC-1 is on your Wi-Fi, make sure it shows up in Homey, and add it again if it doesn't.

    [Add to Homey](../../setup/getting-started/#add-to-homey){ .md-button .md-button--primary }

[Join our Discord if you need more help! :simple-discord:](https://link.apolloautomation.com/discord){ .md-button }
