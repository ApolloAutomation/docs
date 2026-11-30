---
title: Update or reflash the MLED-1
description: Update your Apollo MLED-1 to the latest firmware over USB with the Apollo installer or over Wi-Fi with WLED's manual upload, or reflash it from scratch.
---
# Update or reflash the MLED-1

There are two ways to put new firmware on your Apollo MLED-1. The Apollo installer works over USB and can also start you fresh. WLED's manual upload works over Wi-Fi, so the MLED-1 can stay where it's mounted.

!!! tip "WLED's Auto update button can't fetch MLED-1 builds yet"

    The **Auto update** button on WLED's update page can't download Apollo's MLED-1 builds yet. Use one of the two ways below instead.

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

If you kept your settings, the MLED-1 rejoins your Wi-Fi and Home Assistant on its own. If you erased it, set it up again from [getting started](../../setup/getting-started/#connect-to-your-network).

## Update over Wi-Fi

Each MLED-1 release on GitHub carries an update file named like `WLED_16.0.1_Apollo_MLED-1.bin`. Upload it from the MLED-1's own WLED page and your settings and presets stay put.

1\. Download the `WLED_<version>_Apollo_MLED-1.bin` file from the latest [MLED-1 release on GitHub](https://github.com/ApolloAutomation/MLED-1/releases).

2\. Open the MLED-1's WLED page in a browser. If you don't know its address, [find the IP address and hostname](../find-ip-address-and-hostname/).

3\. Click **Config**, then **Security & Updates**, then **Update WLED**.

4\. Under **Manual upload**, choose the file you downloaded and click **Upload**.

The MLED-1 restarts on the new firmware when the upload finishes.

!!! warning "Leave Ignore firmware validation unticked"

    The MLED-1 only accepts update files built for the MLED-1, which keeps other WLED builds from landing on it by accident. Ticking **Ignore firmware validation** turns that check off. Only upload Apollo's `Apollo_MLED-1` files.

!!! tip "Want the full firmware image?"

    Each release also carries `MLED-1_full_install.bin`, a full image you flash at offset 0x0, plus `SHA256SUMS.txt` to check your download.

Still stuck? Reach out on [Discord](https://link.apolloautomation.com/discord) or at support@apolloautomation.com so we can help.
