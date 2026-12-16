---
title: Use Luxio
description: Add your Apollo MLED-1 running Luxio to Homey with the Luxio app, control it from Luxio Studio or the Luxio app, update Luxio, and go back to WLED.
---
# Use Luxio

Once your Apollo MLED-1 runs Luxio, the Luxio app for Homey adds it as a light, and your strip shows a single color, a gradient that blends colors along its length, or a moving animation. This guide covers Homey, the Luxio apps, updates, and how to go back to WLED.

!!! note "Before you start"

    Flash Luxio on your MLED-1 and set **Data Pin** to `13` first. [Flash Luxio on your MLED-1](../flash-luxio/) walks you through it.

!!! tip "Who supports what"

    Luxio is a third-party project. Help with Luxio, its apps, and the Luxio app for Homey comes from the [Luxio project on GitHub](https://github.com/luxio-lighting). Apollo supports the MLED-1 hardware and its WLED firmware.

## Add to Homey

The Luxio app for Homey works on Homey Pro and Homey Self-Hosted Server, over your local network. It's a different app from the Apollo Automation app, which adds the MLED-1 while it runs WLED.

1\. Install the [Luxio app for Homey](https://homey.app/a/lighting.luxio/).

2\. In the Homey app, go to **Devices**, tap **+**, and choose **Luxio**.

3\. Select your MLED-1 from the list of Luxio lights on your network and finish the wizard.

<!-- TODO(image): mled-1-luxio-homey-device.png, the MLED-1 running Luxio as a Luxio light in the Homey app, with its on and off, brightness, and color controls. Needs a Homey and an MLED-1 running Luxio. -->

Your MLED-1 now shows up in Homey as a light with on and off, brightness, and color, plus an animation picker. Strips with white LEDs get a white temperature control too.

!!! tip "Remove the old Apollo MLED-1 device"

    If you added the MLED-1 with the Apollo Automation app while it ran WLED, that device stops responding after you flash Luxio. Remove it from Homey once the Luxio device is working.

## Use it in flows

The Luxio app adds these **Then** cards:

- **Set a Gradient** blends three colors you pick along the strip.
- **Set a preset color**, **Set a preset gradient**, and **Set a preset animation** apply one of Luxio's built-in looks.
- **Set a saved color**, **Set a saved gradient**, and **Set a saved animation** apply a look you saved on the MLED-1.

Save your favorite looks on the MLED-1 in Studio or the Luxio app first, then call them from a flow.

## Colors, gradients, and animations

[Luxio Studio](https://studio.luxio.lighting/) in your browser and the Luxio app for [iPhone](https://apps.apple.com/us/app/luxio/id6828093615) and [Android](https://play.google.com/store/apps/details?id=lighting.luxio) control the MLED-1 directly, over Wi-Fi or Bluetooth. To control a light over Wi-Fi, open Studio in Chrome or Edge on a computer or Android phone. On iPhone, use the Luxio app. Open the MLED-1 and pick a tab:

![Luxio Studio's light page, with the power switch and brightness slider at the top, the Color, Gradient, and Animation tabs, the color wheel, and a grid of presets](/assets/mled-1-luxio-studio-light.png){ .phone-media }

| Tab | What it does |
| --- | --- |
| **Color** | One color across the whole strip. Pick it on the wheel or tap a preset. |
| **Gradient** | Several colors blended along the strip. Shows up once **LED Count** is more than 1. |
| **Animation** | Moving light. Tap a preset to play it. |

To keep a look you made, click **Save** under **My Colors** or **My Gradients** and give it a name. Animations are short Lua scripts: open the **Animation** tab in Studio and click **New** to write your own. The [Luxio animation documentation](https://studio.luxio.lighting/docs.html) explains how.

## Update Luxio

Luxio only updates when you ask it to, over your Wi-Fi.

1\. In Studio, open the MLED-1 and click **⋯** (**Luxio settings**).

2\. Under **FIRMWARE**, click **Check for Updates**. If the MLED-1 is current, Studio says **Your Luxio is up to date.**

3\. If a new build is out, Studio shows **Update Available**. Click **Install** and keep the MLED-1 powered until the update finishes.

## Go back to WLED

The Apollo installer puts Apollo's build of WLED back on the MLED-1 over USB. Luxio's settings don't carry over to WLED, so you start fresh.

!!! note "Before you start"

    You need a computer with Chrome, Edge, or Firefox, and a USB data cable. Close Luxio Studio first, so the installer can open the MLED-1's serial port.

1\. Plug the MLED-1 into your computer with a USB data cable.

2\. Open the [Apollo installer for the MLED-1](https://install.apolloautomation.com/#/mled-1) and click **Connect & Install**.

3\. Pick the MLED-1's serial port in the browser popup and click **Connect**.

4\. Click **Install Apollo MLED-1**.

5\. Tick **Erase device**, then click **Next** and **Install**.

6\. Keep the page visible until you see **Installation complete!**.

Your MLED-1 is back on WLED, with its **Apollo MLED-1 Hotspot** ready for setup. Put it on your Wi-Fi with [getting started](../../setup/getting-started/#connect-to-your-network), then add it to Homey again with the Apollo Automation app and remove the Luxio device.

If the installer can't connect, see [if the installer can't connect](../../troubleshooting/reflash/#if-the-installer-cant-connect).

[Join our Discord if you need more help! :simple-discord:](https://link.apolloautomation.com/discord){ .md-button }
