---
title: Update or reflash the MLED-1
description: Update your Apollo MLED-1 to the latest firmware over USB with the Apollo installer or over Wi-Fi with WLED's manual upload, or reflash it from scratch.
---
# Update or reflash the MLED-1

There are two ways to put new firmware on your Apollo MLED-1. The Apollo installer works over USB and can also start you fresh. WLED's manual upload works over Wi-Fi, so the MLED-1 can stay where it's mounted.

!!! tip "Auto update works from firmware 16.0.2"

    From firmware 16.0.2, the **Auto update** button on WLED's update page downloads Apollo's latest MLED-1 build for you. On 16.0.1 it can't, so update once with one of the ways below, or from Home Assistant.

## Update or reflash over USB

!!! note "Before you start"

    You need a computer with Chrome, Edge, or Firefox, and a USB cable that carries data, not only power.

1\. Plug the MLED-1 into your computer with a USB data cable.

2\. Open the [Apollo installer for the MLED-1](https://install.apolloautomation.com/#/mled-1) and click **Connect & Install**.

3\. Pick the MLED-1's serial port in the browser popup and click **Connect**.

4\. Click **Install Apollo MLED-1**.

5\. When the installer asks whether to erase the device, choose what you want to keep:

- Leave **Erase device** unticked to keep your Wi-Fi, LED settings, and presets.
- Tick **Erase device** to wipe everything and start fresh.

6\. Click **Next**, then **Install**, and keep the page visible until you see **Installation complete!**.

If you kept your settings, the MLED-1 rejoins your Wi-Fi on its own, and Homey picks it up again. If you erased it, set it up again from [getting started](../../setup/getting-started/#connect-to-your-network). If the MLED-1 doesn't start up after **Installation complete!**, unplug it and plug it back in.

### If the installer can't connect

If no serial port shows up, or the installer stops with an error while connecting, first try a different USB cable, since many only carry power. If that doesn't help, start the MLED-1 in boot mode, which makes it wait for new firmware:

1\. Unplug the MLED-1 from USB.

2\. Press and hold the MLED-1's button.

3\. While still holding the button, plug the USB cable back in, then let go.

4\. Click **Connect & Install** again and pick the serial port.

<!-- TODO(video): mled-1-boot-mode.mp4, a hand holding the MLED-1's button while plugging in the USB-C cable, then letting go. Needs hardware; confirm on a real MLED-1 that this starts download mode before publishing. -->

The MLED-1 stays in boot mode until it restarts, so unplug it and plug it back in once the installer shows **Installation complete!**.

### Go back to WLED after Luxio

If your MLED-1 runs [Luxio](../../luxio/flash-luxio/), reflash it over USB with the steps above and tick **Erase device**. Close Luxio Studio first, so the installer can open the serial port. Luxio's settings don't carry over, so set up Wi-Fi and your strip again from [getting started](../../setup/getting-started/#connect-to-your-network), then add the MLED-1 to Homey again with the Apollo Automation app. The full steps are in [go back to WLED](../../luxio/use-luxio/#go-back-to-wled).

## Update over Wi-Fi

Each MLED-1 release on GitHub carries an update file named like `WLED_<version>_Apollo_MLED-1.bin`. Upload it from the MLED-1's own WLED page and your settings and presets stay put.

1\. Download the `WLED_<version>_Apollo_MLED-1.bin` file from the latest [MLED-1 release on GitHub](https://github.com/ApolloAutomation/MLED-1/releases).

2\. Open the MLED-1's WLED page in a browser. In Homey, the MLED-1's device settings list its **Web page** under **Device information**.

3\. Click **Config**, then **Security & Updates**, then **Update WLED**.

4\. Under **Manual upload**, choose the file you downloaded and click **Upload**.

The MLED-1 restarts on the new firmware when the upload finishes.

!!! warning "Leave Ignore firmware validation unticked"

    The MLED-1 only accepts update files built for the MLED-1, which keeps other WLED builds from landing on it by accident. Ticking **Ignore firmware validation** turns that check off. Only upload Apollo's `Apollo_MLED-1` files.

Still stuck? Reach out on [Discord](https://link.apolloautomation.com/discord) or at support@apolloautomation.com so we can help.
