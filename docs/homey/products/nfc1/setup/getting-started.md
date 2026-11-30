---
title: NFC-1 getting started
description: Step by step guide to getting your Apollo NFC-1 on Wi-Fi, adding it to Homey with the Apollo Automation app, and scanning your first tag.
---
# NFC-1 getting started

This guide takes your Apollo NFC-1 from the box to a working tag reader in Homey: you'll get it on your Wi-Fi, add it with the Apollo Automation app, and scan your first tag.

!!! note "Before you start"

    You need version 2.5.0 or later of the Apollo Automation app on your Homey. Earlier versions don't know the NFC-1's tiles and flow cards. If the app isn't on your Homey yet, the [general getting started guide](../../../general/setup/getting-started/#adding-apollo-automation-app-in-homey) shows you how to install it.

## Connect to your network

There are two ways to get your NFC-1 on Wi-Fi. Pick whichever suits you, you only need to do one.

- **USB** uses the Apollo installer in your browser. It also installs the latest firmware, so it's the way to go if you want to reflash the NFC-1.
- **Hotspot** works on any phone or computer. The NFC-1 broadcasts its own Wi-Fi network, you join it, then enter your Wi-Fi details.

=== "USB"

    !!! note "Use Chrome, Edge, or a recent version of Firefox on a computer"

        The installer needs a browser that can talk to the USB serial port, and a USB cable that carries data, not only power.

    1\. Plug the NFC-1 into your computer with a USB data cable.

    2\. Open the [Apollo installer for the NFC-1](https://install.apolloautomation.com/#/nfc-1) and click **Connect & Install**.

    3\. Pick the NFC-1's serial port in the browser popup and click **Connect**. (1)
    { .annotate }

    1.  If no port appears, try a different USB cable. Many cables only carry power.

    4\. If the installer shows a menu, click **Install ApolloAutomation.NFC-1** (it reads **Update ApolloAutomation.NFC-1** if the NFC-1 already runs Apollo's firmware). Click **Install** to confirm.

    5\. When you see **Installation complete!**, click **Next**. If the installer shows its menu again, click **Connect to Wi-Fi**. Under **Configure Wi-Fi**, pick your **Network**, type the **Password**, and click **Connect**.

    6\. Once you see **Device connected to the network!**, carry on with [Add to Homey](#add-to-homey) below.

=== "Hotspot"

    1\. Plug in your NFC-1.

    2\. On your phone or computer, open the Wi-Fi settings and connect to **Apollo NFC1 Hotspot**.

    !!! tip "Setup page didn't open?"

        Your phone should open the Wi-Fi setup page on its own after you join the hotspot. If it doesn't, go to [http://192.168.4.1](http://192.168.4.1).

    3\. Select the Wi-Fi network you want your NFC-1 to join, type in your Wi-Fi password, then click **Save**.

    4\. Once the NFC-1 joins your Wi-Fi, its hotspot goes away and your phone switches back to your own network. Your NFC-1 is now on your Wi-Fi.

## Add to Homey

Once the NFC-1 is on the same network as your Homey, the Apollo Automation app finds it. This is where it becomes a real, working device in Homey.

1\. In the Homey app, go to **Devices**, tap **+**, and choose **Apollo Automation**.

2\. Choose **Apollo device**, then tap **Continue**.

3\. Select your **Apollo NFC-1** from the list. Homey contacts the NFC-1 before adding it, so if it can't reach it, you find out right away.

4\. Choose a zone, change the name if you like, and finish the wizard.

!!! tip "NFC-1 not in the list?"

    Homey finds devices over mDNS, which doesn't cross every VLAN. Choose **Enter an address instead** on the first page and type the NFC-1's IP address or hostname. The [connection issues guide](../../../general/troubleshooting/connection-issues/) covers more fixes.

Your NFC-1 now has its own device in Homey, with **Last tag**, **Last tag UID**, and **Last tag content** tiles, buttons to write, clean, and format tags, and settings for the buzzer and LED.

## Scan your first tag

1\. Hold an NFC tag or card flat against the NFC-1. NTAG, MIFARE Ultralight, and MIFARE Classic tags all work.

2\. The LED flashes green and the buzzer beeps once.

3\. In Homey, **Last tag UID** shows the tag's UID. **Last tag** shows the tag's Home Assistant tag ID if it carries one, and its UID if it doesn't.

!!! warning "Red means the NFC reader didn't start"

    The first time your NFC-1 starts, its LED lights solid green for 5 seconds if the NFC reader started, or solid red if it didn't. If you see red, reach out on [Discord](https://link.apolloautomation.com/discord) or at support@apolloautomation.com so we can help.

!!! success "Next step: start a flow with a tag"

    Your NFC-1 is reading tags. Next, start a flow when a tag is scanned, write your own tags, and fine-tune the buzzer and LED.

    [Read and write tags in Homey](../../examples/read-and-write-tags/){ .md-button .md-button--primary }
