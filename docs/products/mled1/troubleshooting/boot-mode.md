---
title: Putting the MLED-1 in boot mode
description: Put the Apollo MLED-1 in boot mode with its BOOT button so the Apollo installer can flash it when it won't connect normally.
---
# Putting the MLED-1 in boot mode

Boot mode makes your Apollo MLED-1 wait for new firmware instead of starting WLED. You only need it when the [Apollo installer](https://install.apolloautomation.com/#/mled-1) can't connect to your MLED-1 the normal way, for example when no serial port shows up.

!!! note "Before you start"

    You need a computer, a USB cable that carries data, not only power, and a small flathead screwdriver to press the button. Try [updating over USB](../reflash/#update-or-reflash-over-usb) without boot mode first. Most of the time the installer connects without it.

## Reach the BOOT button

The **BOOT** button sits on the circuit board inside the case, so take the cover off first.

1\. Unplug the MLED-1 from power. Then take out your LED strip's wires: press each WAGO push button down lightly with the screwdriver and pull its wire free.

2\. Hold the MLED-1 on its side with the wire holes facing you, and pull the cover and the base apart at the seam. The [teardown guide](../teardown/) shows every step.

<video src="/assets/mled-1-remove-cover.mp4" autoplay loop muted playsinline aria-label="The MLED-1 held on its side with its wire holes facing the camera while fingers pull the cover and the base apart at the seam"></video>

3\. Find the **BOOT** button on the circuit board, next to the USB-C port.

![The MLED-1 circuit board out of its case, with an arrow pointing to the BOOT button below the USB-C port](/assets/mled-1-boot-button.jpg)

## Hold BOOT while you plug in

1\. Plug the USB cable into your computer, but not into the MLED-1 yet.

2\. Press and hold **BOOT** with the tip of the screwdriver. While you're still holding it, plug the USB cable into the MLED-1, then let go of **BOOT**.

!!! warning "Hold BOOT before you plug in"

    The MLED-1 only goes into boot mode if **BOOT** is already held down when it gets power. Pressing it after the MLED-1 is plugged in doesn't put it in boot mode.

<video src="/assets/mled-1-boot-mode.mp4" autoplay loop muted playsinline aria-label="Step captions over the open MLED-1: press and hold BOOT with a screwdriver tip, keep holding it while you plug in a USB-C cable, then let go of BOOT"></video>

Your MLED-1 is now in boot mode and waiting for firmware.

!!! success "Next step: flash the firmware"

    Your MLED-1 is ready for new firmware. Flash it from your browser with the Apollo installer, then put the cover back on.

    [Update or reflash the MLED-1](../reflash/#update-or-reflash-over-usb){ .md-button .md-button--primary }

Still stuck? Reach out on [Discord](https://link.apolloautomation.com/discord) or at support@apolloautomation.com so we can help.
