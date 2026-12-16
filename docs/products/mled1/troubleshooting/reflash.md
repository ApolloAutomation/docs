---
title: Update or reflash the MLED-1
description: Update your Apollo MLED-1 to the latest firmware over USB with the Apollo installer or over Wi-Fi with WLED's manual upload, or reflash it from scratch.
---
# Update or reflash the MLED-1

There are two ways to put new firmware on your Apollo MLED-1. The Apollo installer works over USB and can also start you fresh. WLED's manual upload works over Wi-Fi, so the MLED-1 can stay where it's mounted.

!!! tip "Auto update works from firmware 16.0.2"

    From firmware 16.0.2, the **Auto update** button on WLED's update page downloads Apollo's latest MLED-1 build for you. On 16.0.1 it can't, so update once with one of the ways below, or from Home Assistant.

## Know when an update is out

New MLED-1 releases are listed on [GitHub](https://github.com/ApolloAutomation/MLED-1/releases). If you use Home Assistant, the MLED-1's **Firmware** entity tells you too: it shows the installed version and the latest MLED-1 release, and an update shows up under **Settings** when a new one is out. Click **Install** to update over Wi-Fi; your settings stay put.

!!! warning "If the update is refused with \"Client is not on local subnet\""

    By default, the MLED-1 only accepts updates from the same network it's on. If Home Assistant, or the computer you upload from, is on a different subnet or VLAN, open the MLED-1's WLED page, click **Config → Security & Updates**, untick **Only allow update from same network/WiFi**, and click **Save**. Tick it again after updating if you like.

![The MLED-1's Firmware update dialog in Home Assistant, showing the installed version 16.0.1 and the latest version 16.0.1](/assets/mled-1-ha-firmware.png)

To check which version your MLED-1 runs, open its WLED page and click **Config → Security & Updates → Update WLED**. **Installed version** shows the version, and **Release** shows **Apollo_MLED-1** on Apollo's firmware.

## Update or reflash over USB

!!! note "Before you start"

    You need a computer with Chrome, Edge, or Firefox, and a USB cable that carries data, not only power.

1\. Plug the MLED-1 into your computer with a USB data cable.

2\. Open the [Apollo installer for the MLED-1](https://install.apolloautomation.com/#/mled-1) and click **Connect & Install**.

![The MLED-1 page on the Apollo installer with the Connect & Install button](/assets/mled-1-installer.png)

3\. Pick the MLED-1's serial port in the browser popup and click **Connect**.

4\. Click **Install Apollo MLED-1**.

5\. When the installer asks whether to erase the device, choose what you want to keep:

- Leave **Erase device** unticked to keep your Wi-Fi, LED settings, and presets.
- Tick **Erase device** to wipe everything and start fresh.

6\. Click **Next**, then **Install**, and keep the page visible until you see **Installation complete!**.

<!-- TODO(video): mled-1-installer-steps.mp4, the Apollo installer with an MLED-1 plugged in over USB: Connect & Install, the serial port picked in the browser popup, Install Apollo MLED-1, the Erase device prompt, and Installation complete!. Needs an MLED-1 on USB; blank the serial port name if it includes a serial number. -->

If you kept your settings, the MLED-1 rejoins your Wi-Fi and Home Assistant on its own. If you erased it, set it up again from [getting started](../../setup/getting-started/#connect-to-your-network). If the MLED-1 doesn't start up after **Installation complete!**, unplug it and plug it back in.

### If the installer can't connect

If no serial port shows up, or the installer stops with an error while connecting, first try a different USB cable, since many only carry power. If that doesn't help, start the MLED-1 in boot mode, which makes it wait for new firmware:

1\. Unplug the MLED-1 from USB.

2\. Press and hold the MLED-1's button.

3\. While still holding the button, plug the USB cable back in, then let go.

4\. Click **Connect & Install** again and pick the serial port.

<!-- TODO(video): mled-1-boot-mode.mp4, a hand holding the MLED-1's button while plugging in the USB-C cable, then letting go. Needs hardware; confirm on a real MLED-1 that this starts download mode before publishing. -->

The MLED-1 stays in boot mode until it restarts, so unplug it and plug it back in once the installer shows **Installation complete!**.

### Go back to WLED after Luxio

If your MLED-1 runs [Luxio](../../luxio/flash-luxio/), reflash it over USB with the steps above and tick **Erase device**. Close Luxio Studio first, so the installer can open the serial port. Luxio's settings don't carry over, so set up Wi-Fi and your strip again from [getting started](../../setup/getting-started/#connect-to-your-network). The full steps are in [go back to WLED](../../luxio/use-luxio/#go-back-to-wled).

## Update over Wi-Fi

Each MLED-1 release on GitHub carries an update file named like `WLED_16.0.2_Apollo_MLED-1.bin`. Upload it from the MLED-1's own WLED page and your settings and presets stay put.

1\. Download the `WLED_<version>_Apollo_MLED-1.bin` file from the latest [MLED-1 release on GitHub](https://github.com/ApolloAutomation/MLED-1/releases).

2\. Open the MLED-1's WLED page in a browser. If you don't know its address, [find the IP address and hostname](../find-ip-address-and-hostname/).

3\. Click **Config**, then **Security & Updates**, then **Update WLED**.

4\. Under **Manual upload**, choose the file you downloaded and click **Upload**.

![WLED's update page on the MLED-1, with Installed version 16.0.1, Release Apollo_MLED-1, and the Manual upload section with Ignore firmware validation unticked](/assets/mled-1-update-page.png)

The MLED-1 restarts on the new firmware when the upload finishes.

!!! warning "Leave Ignore firmware validation unticked"

    The MLED-1 only accepts update files built for the MLED-1, which keeps other WLED builds from landing on it by accident. Ticking **Ignore firmware validation** turns that check off. Only upload Apollo's `Apollo_MLED-1` files.

!!! tip "Want the full firmware image?"

    Each release also carries `MLED-1_full_install.bin`, a full image you flash at offset 0x0, plus `SHA256SUMS.txt` to check your download.

Still stuck? See [common problems](common-problems.md), or reach out on [Discord](https://link.apolloautomation.com/discord) or at support@apolloautomation.com so we can help.
