---
title: Putting the NFC-1 in boot mode
description: Put the Apollo NFC-1 in boot mode with its boot button so the Apollo installer can flash it when it won't connect normally.
---
# Putting the NFC-1 in boot mode

Boot mode makes your Apollo NFC-1 wait for new firmware instead of starting up. You only need it when the [Apollo installer](https://install.apolloautomation.com/#/nfc-1) can't connect to your NFC-1 the normal way, for example when the firmware is crashing or no serial port shows up.

!!! note "Before you start"

    You need a computer and a USB cable that carries data, not only power. Try a [factory re-flash](../nfc1-reflash/) without boot mode first. Most of the time the installer connects without it.

## Hold the boot button while you plug in

1\. Unplug the NFC-1 from power.

2\. Plug the USB cable into your computer, but not into the NFC-1 yet.

3\. Press and hold the NFC-1's boot button. While you're still holding it, plug the USB cable into the NFC-1, then let go of the button.

!!! warning "Hold the button before you plug in"

    The NFC-1 only goes into boot mode if the boot button is already held down when it gets power. Pressing the button after it's plugged in does something else: a tap shows the status light, and a 10 second hold factory resets the NFC-1.

Your NFC-1 is now in boot mode and waiting for firmware.

!!! success "Next step: flash the firmware"

    Your NFC-1 is ready for new firmware. Flash it from your browser with the Apollo installer.

    [Factory re-flash the NFC-1](../nfc1-reflash/){ .md-button .md-button--primary }

[Join our Discord if you need more help! :simple-discord:](https://link.apolloautomation.com/discord){ .md-button }
