---
title: Control the MLED-1 with the WLED app
description: Install the WLED Native app on iPhone or Android, find your Apollo MLED-1 on your network, and control colors, effects, and presets from your phone.
---
# Control the MLED-1 with the WLED app

<span class="difficulty lvl-1">Difficulty: Level 1</span>

The WLED Native app finds every WLED light on your network and opens each one's full WLED page on your phone, so you can change your Apollo MLED-1 from the couch without Home Assistant or a browser. By the end of this guide, your MLED-1 is in the app's device list.

!!! note "Before you start"

    Put the MLED-1 on your Wi-Fi and connect your phone to the same network. The [getting started guide](../setup/getting-started.md) walks you through it.

## Add the MLED-1 to the app

1\. Install the WLED Native app.

=== "iOS"

    <a href="https://apps.apple.com/us/app/wled-native/id6446207239" target="_blank" rel="noreferrer nofollow noopener">Get WLED Native on the App Store</a>

=== "Android"

    <a href="https://play.google.com/store/apps/details?id=ca.cgagnier.wlednativeandroid" target="_blank" rel="noreferrer nofollow noopener">Get WLED Native on Google Play</a>

2\. Open the app. It searches your network and lists the WLED lights it finds. Your MLED-1 shows up as **Apollo MLED-1**, or the name you gave it.

3\. Tap the MLED-1 to open its controls.

<!-- TODO(image): mled-1-wled-app.png, the WLED Native app's device list on a phone, with the Apollo MLED-1 listed and switched on. -->

Everything on the WLED page works in the app: colors, effects, segments, presets, and **Config**. The guides for [colors and effects](colors-and-effects.md), [segments](segments.md), and [presets and playlists](presets-and-playlists.md) work the same way here.

!!! tip "Not in the list?"

    The app finds lights with mDNS, which some routers and guest networks block. Check that your phone is on the same network as the MLED-1, then add it by its IP address with the app's add button. See [find the IP address and hostname](../troubleshooting/find-ip-address-and-hostname.md).

## Change the name the app shows

The app shows the MLED-1's **Device Name**. Give each strip a name that says where it lives, like `Kitchen shelf`, so you can tell your lights apart at a glance.

1\. Open the MLED-1 in the app, or its WLED page in a browser.

2\. Tap **Config**, then **User Interface**.

3\. Edit **Device Name** and tap **Save**.

<video class="phone-media" src="/assets/mled-1-device-name.mp4" autoplay loop muted playsinline aria-label="Opening Config, then User Interface on the MLED-1's WLED page, and changing Device Name from Apollo MLED-1 to Kitchen shelf"></video>

The new name shows in the app's device list and runs up the right edge of the WLED page. Home Assistant keeps its own name for the device, so rename it there separately if you like. To change the address you type in a browser instead, see [give it a name you'll remember](../troubleshooting/find-ip-address-and-hostname.md#give-it-a-name-youll-remember).

## Update from Apollo, not the app

!!! warning "Skip firmware updates offered in the app"

    The MLED-1 runs Apollo's build of WLED. If the app offers a firmware update, skip it, and update with Apollo's own files from the [update guide](../troubleshooting/reflash.md) instead.

!!! success "Next step: learn the button"

    The MLED-1 has a button too. Learn what each press does, and how to start fresh if you ever need to.

    [Button and factory reset](button-and-factory-reset.md){ .md-button .md-button--primary }

[Join our Discord if you need more help! :simple-discord:](https://link.apolloautomation.com/discord){ .md-button }
