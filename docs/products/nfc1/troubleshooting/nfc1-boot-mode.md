---
title: Putting the NFC-1 in boot mode
description: Put the Apollo NFC-1 in boot mode with its boot button so the Apollo installer can flash it when it won't connect normally.
---
# Putting the NFC-1 in boot mode

Boot mode makes your Apollo NFC-1 wait for new firmware instead of starting up. You only need it when the [Apollo installer](https://install.apolloautomation.com/#/nfc-1) can't connect to your NFC-1 the normal way, for example when the firmware is crashing or no serial port shows up.

!!! note "Before you start"

    You need a computer and a USB cable that carries data, not only power. Try a [factory re-flash](../nfc1-reflash/) without boot mode first. Most of the time the installer connects without it.

## Find the boot button

The NFC-1 has two buttons beside its USB-C port. **Boot** is the one next to the port. **Reset**, farther from the port, restarts the NFC-1.

![The end of the NFC-1 case with arrows labeling the reset button on the left and the boot button between it and the USB-C port](/assets/nfc-1-reset-boot-buttons.jpg)

## Method 1: Hold boot while you plug in

1\. Unplug the NFC-1 from power.

2\. Plug the USB cable into your computer, but not into the NFC-1 yet.

3\. Press and hold **boot**. While you're still holding it, plug the USB cable into the NFC-1, then let go of **boot**.

!!! warning "Hold boot before you plug in"

    The NFC-1 only goes into boot mode if **boot** is already held down when it gets power. Pressing **boot** on its own once the NFC-1 is plugged in does something else: a tap shows the status light, and holding it for 10 seconds, then letting go, factory resets the NFC-1 and erases its Wi-Fi details and settings.

<video src="/assets/nfc-1-boot-mode.mp4" autoplay loop muted playsinline aria-label="Step captions over a close-up of the NFC-1: press and hold the boot button next to the USB-C port, keep holding it while you plug in a USB-C cable, then let go of boot"></video>

## Method 2: Boot and reset buttons

Use this when the NFC-1 is already plugged into your computer, so you don't have to unplug it.

1\. Plug the NFC-1 into your computer with the USB cable.

2\. Put your NFC-1 in boot mode. Use both buttons, in this order:

- Press and hold the **boot** button (next to the USB-C port). Keep holding it.
- While you're still holding **boot**, press and release the **reset** button (farther from the port).
- Let go of **boot**.

!!! warning "Keep holding boot the whole time"

    Pressing **reset** by itself only restarts the NFC-1. It goes into boot mode only when **boot** is held down while you press and release **reset**.

Your NFC-1 is now in boot mode and waiting for firmware.

!!! success "Next step: flash the firmware"

    Your NFC-1 is ready for new firmware. Flash it from your browser with the Apollo installer.

    [Factory re-flash the NFC-1](../nfc1-reflash/){ .md-button .md-button--primary }

[Join our Discord if you need more help! :simple-discord:](https://link.apolloautomation.com/discord){ .md-button }
