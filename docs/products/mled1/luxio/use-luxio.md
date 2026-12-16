---
title: Use Luxio
description: Control your Apollo MLED-1 running Luxio from Luxio Studio or the Luxio app, add it to Homey, Home Assistant, or Matter, update Luxio, and go back to WLED.
---
# Use Luxio

Once your Apollo MLED-1 runs Luxio, your strip shows a single color, a gradient that blends colors along its length, or a moving animation. This guide covers the apps, your smart home, updates, and how to go back to WLED.

!!! note "Before you start"

    Flash Luxio on your MLED-1 and set **Data Pin** to `13` first. [Flash Luxio on your MLED-1](../flash-luxio/) walks you through it.

!!! tip "Who supports what"

    Luxio is a third-party project. Help with Luxio, its apps, and its integrations comes from the [Luxio project on GitHub](https://github.com/luxio-lighting). Apollo supports the MLED-1 hardware and its WLED firmware.

## Pick an app

Luxio has a web app and a phone app, and both talk to the MLED-1 directly:

- **[Luxio Studio](https://studio.luxio.lighting/)** runs in your browser. It lists the Luxio lights on your network, and **Connect via USB** and **Connect via Bluetooth** at the bottom of the sidebar reach one directly. Studio is also where you write your own animations. To control a light over Wi-Fi, open Studio in Chrome or Edge on a computer or Android phone. On iPhone, use the Luxio app.
- **The Luxio app** for iPhone and Android controls your lights over Wi-Fi or Bluetooth.

=== "iOS"

    [Get Luxio on the App Store](https://apps.apple.com/us/app/luxio/id6828093615)

=== "Android"

    [Get Luxio on Google Play](https://play.google.com/store/apps/details?id=lighting.luxio)

<!-- TODO(image): mled-1-luxio-phone-app.png, the Luxio app on a phone showing an MLED-1 running Luxio, with its color wheel and presets. Needs a phone and an MLED-1 running Luxio; blank any other light names. -->

## Colors, gradients, and animations

Open the MLED-1 in Studio or the app. The power switch and brightness slider sit at the top, with three tabs below them:

![Luxio Studio's light page, with the power switch and brightness slider at the top, the Color, Gradient, and Animation tabs, the color wheel, and a grid of presets](/assets/mled-1-luxio-studio-light.png){ .phone-media }

| Tab | What it does |
| --- | --- |
| **Color** | One color across the whole strip. Pick it on the wheel or tap a preset. |
| **Gradient** | Several colors blended along the strip. Shows up once **LED Count** is more than 1. |
| **Animation** | Moving light. Tap a preset to play it. |

To keep a look you made, click **Save** under **My Colors** or **My Gradients** and give it a name. It's saved on the MLED-1, so your other apps, Homey, and Home Assistant can use it too.

Animations are short Lua scripts. Some presets have their own settings, under the sliders icon on the playing animation. To write your own, open the **Animation** tab in Studio and click **New**. **Test** plays it on your strip, and **Save** keeps it on the MLED-1. The [Luxio animation documentation](https://studio.luxio.lighting/docs.html) explains every function, with examples.

<!-- TODO(video): mled-1-luxio-animation.mp4, an LED strip on the MLED-1 playing a Luxio animation preset, then a gradient picked in Studio. Needs an MLED-1 running Luxio with a strip. -->

## Homey

The Luxio app for Homey adds the MLED-1 as a light on Homey Pro and Homey Self-Hosted Server, over your local network.

1\. Install the [Luxio app for Homey](https://homey.app/a/lighting.luxio/).

2\. In the Homey app, go to **Devices**, tap **+**, and choose **Luxio**.

3\. Select your MLED-1 from the list of Luxio lights on your network and finish the wizard.

Your MLED-1 now shows up in Homey as a light with on and off, brightness, and color, plus an animation picker. Flow cards set a gradient from three colors, or a preset or saved color, gradient, or animation.

!!! tip "Remove the old Apollo MLED-1 device"

    If you added the MLED-1 to Homey with the Apollo Automation app while it ran WLED, that device stops responding after you flash Luxio. Remove it from Homey once the Luxio device is working.

<!-- TODO(image): mled-1-luxio-homey-device.png, the MLED-1 running Luxio as a Luxio light in the Homey app, with its on and off, brightness, and color controls. Needs a Homey and an MLED-1 running Luxio. -->

## Home Assistant

The Luxio integration for Home Assistant connects to the MLED-1 over your local network, with no account or cloud connection. It needs Home Assistant 2026.2 or newer. On Home Assistant 2026.11 or newer you install it from the built-in **Marketplace**, and on older versions from HACS, so pick the tab for your version (**Settings → About** shows it). The button under step 1 works with both.

=== "Marketplace (2026.11+)"

    1. Go to **Settings → Marketplace** and search for **Luxio**. Or use the button below, which opens Luxio in the Marketplace.

        [![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=luxio-lighting&repository=luxio-hass&category=integration)

    2. Open **Luxio** and click **Install**, then confirm the version in the dialog.
    3. Restart Home Assistant if it asks you to.

=== "HACS (older)"

    1. Open **HACS** from your sidebar and search for **Luxio**. Or use the button below, which opens Luxio in HACS.

        [![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=luxio-lighting&repository=luxio-hass&category=integration)

    2. Open **Luxio** and click **Download**.
    3. Restart Home Assistant.

Then add your MLED-1:

1\. Go to **Settings → Devices & services**. Under **Discovered**, find **Luxio** and click **Add**.

[![Open your Home Assistant instance and show your integrations.](https://my.home-assistant.io/badges/integrations.svg)](https://my.home-assistant.io/redirect/integrations/)

2\. If it isn't discovered, click **Add integration**, search for **Luxio**, and type the MLED-1's IP address or hostname. Leave the port at `80`.

[![Open your Home Assistant instance and start setting up a new integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=luxio)

Your MLED-1 is now one light in Home Assistant. Its **Effect** list holds Luxio's preset colors, gradients, and animations, plus the ones you saved on the MLED-1. Changes you make in Studio or the Luxio app show up in Home Assistant right away.

<!-- TODO(image): mled-1-luxio-ha-light.png, the MLED-1 running Luxio as a Luxio light in Home Assistant, with the light's more-info dialog and its Effect list open. Needs Home Assistant with the Luxio integration and an MLED-1 running Luxio. -->

The integration also adds actions for automations. This one sets a gradient from three colors; replace `light.luxio` with your light's entity ID:

```yaml
action: luxio.set_gradient
target:
  entity_id: light.luxio
data:
  colors: ["#ff0000", "#00ff00", "#0000ff"]
```

The [Luxio integration's README](https://github.com/luxio-lighting/luxio-hass#readme) lists every action and preset.

!!! tip "Remove the old WLED device"

    The WLED integration's MLED-1 device goes unavailable after you flash Luxio. Once the Luxio light works, delete the old device from **Settings → Devices & services → WLED**.

## Matter

Matter adds the MLED-1 to Apple Home, Google Home, Alexa, and other Matter apps over your Wi-Fi. Luxio lists the MLED-1 as Matter capable, and Matter is on by default.

1\. Put the MLED-1 on your Wi-Fi first. Matter works over Wi-Fi only.

2\. In Studio, open the MLED-1 and click **⋯** (**Luxio settings**).

3\. Under **MATTER**, check that **Enable Matter** is on, then click **Show Pairing Code**.

4\. In your Matter app, add a new accessory or device and scan the QR code, or type the pairing code.

<!-- TODO(image): mled-1-luxio-matter-code.png, the Matter section of Luxio settings in Studio, with Enable Matter on. Needs an MLED-1 running Luxio on Wi-Fi; blank the QR code and the pairing code completely. -->

!!! warning "Keep your pairing code to yourself"

    Anyone with the code can add your MLED-1 to their Matter app while it's on your network. Don't post screenshots of it.

## Script it with the Luxio CLI

The Luxio command line tool controls your lights from scripts and scheduled jobs. Install it with npm (it needs [Node.js](https://nodejs.org/)), then call a light by its name:

```bash
npm install -g @luxio-lighting/cli
luxio --device "Living Room" on set true
luxio --device "Living Room" brightness set 75%
luxio --device "Living Room" set-gradient ff0000,00ff00,0000ff
```

## Update Luxio

Luxio only updates when you ask it to, over your Wi-Fi.

1\. In Studio, open the MLED-1 and click **⋯** (**Luxio settings**).

2\. Under **FIRMWARE**, click **Check for Updates**. If the MLED-1 is current, Studio says **Your Luxio is up to date.**

3\. If a new build is out, Studio shows **Update Available**. Click **Install** and keep the MLED-1 powered until the update finishes.

**Build** under **FIRMWARE** shows the build the MLED-1 runs.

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

Your MLED-1 is back on WLED, with its **Apollo MLED-1 Hotspot** ready for setup. Put it on your Wi-Fi with [getting started](../../setup/getting-started/#connect-to-your-network), then set up your strip again. Home Assistant finds it through the WLED integration again, and you can remove the Luxio light.

If the installer can't connect, see [if the installer can't connect](../../troubleshooting/reflash/#if-the-installer-cant-connect).

!!! success "Next step: see everything your MLED-1 can do"

    Back on WLED, or curious what WLED offers? Every MLED-1 feature has its own short guide.

    [Everything your MLED-1 can do](../../examples/everything-mled1-can-do/){ .md-button .md-button--primary }

[Join our Discord if you need more help! :simple-discord:](https://link.apolloautomation.com/discord){ .md-button }
