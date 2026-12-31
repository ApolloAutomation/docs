---
title: Factory re-flash NFC-1
description: Flash the latest Apollo NFC-1 firmware from your browser with the Apollo installer when your NFC-1 stops responding.
---
# Factory re-flash NFC-1

If your Apollo NFC-1 stops responding and over-the-air updates can't help, flash it again over USB. The Apollo installer puts the latest stable firmware on it straight from your browser, with nothing to download or build.

!!! note "Before you start"

    You need a computer with Chrome, Edge, another Chromium-based browser, or a recent version of Firefox, and a USB cable that carries data, not only power.

If your NFC-1 is already in Home Assistant and you plan to set it up from scratch, [remove it from the ESPHome integration](../../../general/troubleshooting/removing-device-from-home-assistant/) first.

## Flash the firmware

1\. Plug the NFC-1 into your computer with a USB data cable.

2\. Open the [Apollo installer for the NFC-1](https://install.apolloautomation.com/#/nfc-1) and click **Connect & Install**.

3\. Pick the NFC-1's serial port in the browser popup and click **Connect**. (1)
{ .annotate }

1.  If no port appears, try a different USB cable. Many cables only carry power. If it still doesn't show up, put the NFC-1 in [boot mode](../nfc1-boot-mode/) and try again.

4\. Click **Install ApolloAutomation.NFC-1** (it reads **Update ApolloAutomation.NFC-1** if the NFC-1 already runs Apollo's firmware), then click **Install** to confirm.

5\. Keep the page open until you see **Installation complete!**, then click **Next**.

!!! warning "Restart it if you used boot mode"

    An NFC-1 in boot mode stays there after the flash. Unplug it and plug it back in, or press its **reset** button (the one farther from the USB-C port), so it starts the new firmware.

6\. If the installer offers **Connect to Wi-Fi**, pick your **Network**, type the **Password**, and click **Connect**. Otherwise, set up Wi-Fi with the [getting started guide](../../setup/getting-started/#connect-to-your-network).

!!! success "Next step: set up your NFC-1"

    Your NFC-1 is running fresh firmware. Get it on your Wi-Fi and back into Home Assistant.

    [Set up your NFC-1](../../setup/getting-started/){ .md-button .md-button--primary }

[Join our Discord if you need more help! :simple-discord:](https://link.apolloautomation.com/discord){ .md-button }
