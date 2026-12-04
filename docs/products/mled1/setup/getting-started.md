---
title: MLED-1 getting started
description: Step by step guide to wiring an LED strip to your Apollo MLED-1, getting it on Wi-Fi, setting it up for your strip, and adding it to Home Assistant.
---
# MLED-1 getting started

This guide takes your Apollo MLED-1 from the box to a working light in Home Assistant: you'll wire up your LED strip, get the MLED-1 on your Wi-Fi, tell WLED about your strip, and add it through the WLED integration.

## Wire up your LED strip

!!! danger "Use a 5V strip"

    The MLED-1 is rated for 5V and 3A. Connect a 5V addressable LED strip, and unplug the MLED-1 before you connect or move any wires.

1\. Find your strip's three wires: power (5V), data, and ground.

2\. Insert each wire into its matching terminal on the MLED-1's WAGO connector.

The MLED-1 drives the strip's data line from GPIO 13, and the firmware already has that set, so there's no pin to choose later. For which strips work and how to tell the wires apart, see [set up your LED strip](led-strip.md#pick-a-strip-that-works).

## Connect to your network

There are two ways to get your MLED-1 on Wi-Fi. Pick whichever suits you; you only need to do one.

- **USB** uses the Apollo installer in your browser. It installs the latest firmware and then sets up Wi-Fi over the same cable.
- **Hotspot** works on any phone or computer. The MLED-1 broadcasts its own Wi-Fi network, you join it, then enter your Wi-Fi details.

=== "USB"

    !!! note "Use Chrome, Edge, or Firefox on a computer"

        The installer needs a browser that can talk to the USB serial port, and a USB cable that carries data, not only power.

    1\. Plug the MLED-1 into your computer with a USB data cable.

    2\. Open the [Apollo installer for the MLED-1](https://install.apolloautomation.com/#/mled-1) and click **Connect & Install**.

    ![The MLED-1 page on the Apollo installer with the Connect & Install button](/assets/mled-1-installer.png)

    3\. Pick the MLED-1's serial port in the browser popup and click **Connect**. (1)
    { .annotate }

    1.  If no port appears, try a different USB cable. Many cables only carry power.

    4\. If the installer shows a menu, click **Install Apollo MLED-1**. When it asks whether to erase the device, tick **Erase device** for a fresh start, then click **Next** and **Install**.

    5\. When you see **Installation complete!**, click **Next**. If the installer shows its menu again, click **Connect to Wi-Fi**. Under **Configure Wi-Fi**, pick your **Network**, type the **Password**, and click **Connect**.

    6\. Once you see **Device connected to the network!**, your MLED-1 is on your Wi-Fi. Carry on with [Set it up for your strip](#set-it-up-for-your-strip) below.

    !!! tip "The MLED-1 has no status LED"

        The board itself stays dark, so don't wait for a light to tell you it's ready. The installer's messages are your progress check.

=== "Hotspot"

    !!! tip "Set up one MLED-1 at a time"

        Every MLED-1 that isn't on Wi-Fi yet broadcasts the same hotspot name. If you have more than one, plug in and set up one at a time.

    1\. Plug in your MLED-1.

    2\. On your phone or computer, open the Wi-Fi settings and join **Apollo MLED-1 Hotspot**. It's an open network, so there's no password to type.

    3\. Wait for the **Welcome to WLED** page to open. If it doesn't, open <a href="http://4.3.2.1/" target="_blank" rel="noopener">http://4.3.2.1/</a> in a browser.

    <video class="phone-media" src="/assets/mled-1-hotspot-join.mp4" autoplay loop muted playsinline aria-label="A phone's Wi-Fi list with Apollo MLED-1 Hotspot selected, then the Welcome to WLED page opening and WIFI SETTINGS tapped"></video>

    4\. Select **WIFI SETTINGS**, click **Scan**, pick your network, and type your Wi-Fi password. Passwords are case sensitive, so take your time here. The MLED-1 joins 2.4 GHz networks.

    ![WiFi & Network settings on the MLED-1, with the Scan button, the network name and password boxes, and the mDNS address box](/assets/mled-1-wifi-settings.png)

    5\. Optionally, set the **mDNS address** to something like `apollo-mled-1`, so you can reach the MLED-1 at `http://apollo-mled-1.local` later instead of hunting for its IP address. If you leave it as is, the address is `wled-` followed by the last six characters of the MLED-1's MAC address.

    6\. Click **Save & Connect**.

    Once the MLED-1 joins your Wi-Fi, its hotspot goes away and your phone switches back to your own network. If it can't connect, the hotspot comes back, so run through the steps again and double-check the network name and password.

    !!! warning "http://4.3.2.1/ stops working once the MLED-1 joins your network"

        That address only exists while you're connected to the MLED-1's own hotspot. On your Wi-Fi, use the mDNS address you set, or [find the MLED-1's IP address](../troubleshooting/find-ip-address-and-hostname.md).

## Set it up for your strip

WLED starts out set for 30 **WS281x RGB** LEDs with **GRB** color order, so the first 30 LEDs of most strips light up warm orange. Match it to the strip you wired up so every LED lights in the right color.

1\. Open the MLED-1's WLED page in a browser at its IP address or mDNS address, or open it in the WLED app. If you don't know the address, [find the IP address and hostname](../troubleshooting/find-ip-address-and-hostname.md).

2\. Click **Config**, then **LED & Hardware**.

3\. Set the LED type, **Color Order**, and **Length** to match your strip. Leave **Data GPIO** at 13.

4\. Click **Save**.

Your whole strip now lights up. The [LED strip guide](led-strip.md) covers each setting in detail, including how to fix swapped colors.

!!! tip "Match the brightness limiter to your power supply"

    WLED's automatic brightness limiter starts at 850 mA, so a long strip may look dimmer than you expect. Under **LED & Hardware**, set **Maximum PSU Current** to what your power supply delivers, up to the MLED-1's 3A rating (3000 mA). See [set the brightness limiter](led-strip.md#set-the-brightness-limiter).

## Add to Home Assistant

Once the MLED-1 is on your Wi-Fi, Home Assistant discovers it through the WLED integration. This is where it becomes a real, working light on your dashboard.

1\. Open your integrations page in Home Assistant (**Settings → Devices & services**).

[![Open your Home Assistant instance and show your integrations.](https://my.home-assistant.io/badges/integrations.svg)](https://my.home-assistant.io/redirect/integrations/)

2\. Find the discovered **WLED** device and click **Add**, then **Submit**.

3\. Edit the name if you like, choose an **Area**, then click **Finish**.

Your MLED-1 now has its own device page in Home Assistant. Switch it on and off, change the color and brightness, and pick effects and presets right from your dashboard. The [Home Assistant guide](../examples/home-assistant.md) explains every entity and walks you through your first automation.

!!! tip "Using Homey instead?"

    Version 2.5.0 and later of the Apollo Automation app for Homey add the MLED-1 as a light, with on and off, brightness, color, and flow cards to set an effect, set a palette, or activate a preset. Homey finds MLED-1s on your network, and you can add one by its address if it doesn't show up.

!!! success "Next step: set up your LED strip"

    Your MLED-1 is on your network. Now tell WLED about your strip, set the brightness limiter, and see everything else it can do.

    [Set up your LED strip](led-strip.md){ .md-button .md-button--primary }
    [Everything your MLED-1 can do](../examples/everything-mled1-can-do.md){ .md-button }
