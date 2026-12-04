---
title: Find the MLED-1's IP address and hostname
description: Find your Apollo MLED-1's IP address and mDNS hostname with the WLED app, Homey, or your router, and give it an address you'll remember.
---
# Find the MLED-1's IP address and hostname

Once your Apollo MLED-1 is on your Wi-Fi, you reach its WLED page at its IP address or its mDNS hostname. Here's how to find both, and how to set a hostname you'll remember.

!!! note "Before you start"

    Your MLED-1 needs to be on the same Wi-Fi network as your phone or computer. If it isn't yet, follow [getting started](../../setup/getting-started/#connect-to-your-network) first.

## Try the default hostname

Unless you changed it during setup, the MLED-1's hostname is `wled-` followed by the last six characters of its MAC address, like `wled-a1b2c3`. Open `http://wled-a1b2c3.local` in a browser, with your own six characters in place of `a1b2c3`.

If you set your own **mDNS address** during setup, such as `apollo-mled-1`, open `http://apollo-mled-1.local` instead.

## Find it with the WLED app

The WLED Native app finds WLED devices on your network and shows each one's address.

1\. Download the WLED Native app for your phone.

=== "iOS"

    <a href="https://apps.apple.com/us/app/wled-native/id6446207239" target="_blank" rel="noreferrer nofollow noopener">Get WLED Native on the App Store</a>

=== "Android"

    <a href="https://play.google.com/store/apps/details?id=ca.cgagnier.wlednativeandroid" target="_blank" rel="noreferrer nofollow noopener">Get WLED Native on Google Play</a>

2\. Open the app. Your MLED-1 shows up in the device list. Select it.

3\. Tap **Config**, then **WiFi & Network**.

4\. Scroll to **DNS & mDNS**. The box before `.local` is the hostname, and **Client IP** below it is the IP address.

<!-- TODO(video): mled-1-wled-app-find-ip.mp4, the WLED Native app on a phone, selecting the Apollo MLED-1 in the device list, then Config, WiFi & Network, and scrolling to DNS & mDNS. Needs a phone; blank the Client IP and any network names. -->

![The DNS & mDNS section of the MLED-1's WiFi & Network settings, with the hostname in the mDNS address box before .local and the IP address next to Client IP](/assets/mled-1-dns-mdns.png)

The same page opens in any browser at the MLED-1's address, under **Config → WiFi & Network**.

!!! tip "Update from the Apollo installer, not the app"

    If the WLED app offers a firmware update, skip it. Update the MLED-1 with Apollo's own files from the [update guide](../reflash/).

## Find it in Homey

If you added the MLED-1 to Homey with the Apollo Automation app (version 2.5.0 and later), open the MLED-1's device settings. **Device information** at the top lists its web page and IP address.

## Find it in your router

Your router's list of connected devices shows the MLED-1's IP address too. Look for the hostname from [Try the default hostname](#try-the-default-hostname) above.

## Give it a name you'll remember

A hostname you choose is easier to remember than an IP address, and it doesn't change if your router hands out a new IP.

1\. Open the MLED-1's WLED page and click **Config**, then **WiFi & Network**.

2\. Under **DNS & mDNS**, type a new **mDNS address** using letters, numbers, and dashes, like `kitchen-shelf`.

![WiFi & Network settings on the MLED-1, with the DNS & mDNS section and its mDNS address box at the bottom](/assets/mled-1-wifi-settings.png)

3\. Click **Save & Connect**.

From now on, open `http://kitchen-shelf.local` (with your own name) in a browser to reach your MLED-1.

!!! tip "Pick a name that works as an address"

    Use lowercase letters `a` to `z`, numbers, and dashes, up to 32 characters, and start and end with a letter or number. Skip spaces, underscores, and dots, which don't belong in a network address: use `kitchen-shelf`, not `Kitchen Shelf` or `kitchen_shelf`. Give each WLED light its own name, so two never answer to the same address.

!!! tip "Change the name the apps show"

    The hostname is the network address. To change the name the WLED page and app show for the MLED-1, open **Config → User Interface**, edit **Device Name**, and click **Save**.

!!! success "Next step: set it up for your strip"

    You've found your MLED-1. Now match WLED to your LED strip's type, color order, and length so every LED lights in the right color.

    [Set up the MLED-1 for your strip](../../setup/getting-started/#set-it-up-for-your-strip){ .md-button .md-button--primary }
