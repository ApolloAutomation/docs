---
title: Use the MLED-1 in Home Assistant
description: Add the Apollo MLED-1 to Home Assistant with the WLED integration, learn what each entity does, and build an automation that turns your strip on at sunset.
---
# Use the MLED-1 in Home Assistant

<span class="difficulty lvl-1">Difficulty: Level 1</span>

Home Assistant talks to your Apollo MLED-1 through its built-in WLED integration, over your own network. Once it's added, your strip is a light you can put on a dashboard, ask your voice assistant to change, and run from automations. By the end of this guide, the MLED-1 is in Home Assistant and turns on by itself at sunset.

!!! note "Before you start"

    Put the MLED-1 on the same network as Home Assistant. The [getting started guide](../setup/getting-started.md) walks you through it.

## Add the MLED-1

Home Assistant discovers the MLED-1 on its own once it's on your Wi-Fi.

1\. Go to **Settings → Devices & services**.

[![Open your Home Assistant instance and show your integrations.](https://my.home-assistant.io/badges/integrations.svg)](https://my.home-assistant.io/redirect/integrations/)

2\. Under **Discovered**, find **WLED** and click **Add**, then **Submit**.

3\. Choose an **Area** if you like, then click **Finish**.

<!-- TODO(image): mled-1-ha-discovered.png, the Discovered section of Devices & services in Home Assistant, with a WLED card for the Apollo MLED-1 and its Add button. -->

Your MLED-1 now has its own device page. Find it under **Settings → Devices & services → WLED**.

!!! tip "Not discovered?"

    Add it by hand: click **Add integration**, search for **WLED**, and type the MLED-1's IP address or hostname as the **Host**. See [find the IP address and hostname](../troubleshooting/find-ip-address-and-hostname.md).

    [![Open your Home Assistant instance and start setting up a new integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=wled)

    <video class="phone-media" src="/assets/mled-1-ha-add-wled-host.mp4" autoplay loop muted playsinline aria-label="Clicking Add integration in Home Assistant, searching for WLED, selecting it, and typing apollo-mled-1.local in the Host box"></video>

## The entities

The device page groups the MLED-1's entities into **Controls**, **Configuration**, and **Diagnostic**.

![The MLED-1's device page in Home Assistant, with the light, Preset, Playlist, and Next playlist entry under Controls, and Speed, Intensity, Color palette, Nightlight, and the sync switches under Configuration](/assets/mled-1-ha-device-page.png)

In the entity IDs below, `apollo_mled_1` is the device name Home Assistant gives the MLED-1. If you renamed it, yours start with your own name.

| Entity | What it does |
| --- | --- |
| **Light** (`light.apollo_mled_1`) | Turns the strip on and off and sets brightness, color, and effect. |
| **Preset** | Picks one of the presets saved on the MLED-1. |
| **Playlist** | Starts one of the playlists saved on the MLED-1. |
| **Next playlist entry** | Skips to the next preset in the running playlist. |
| **Color palette** | Sets the palette for the effect. |
| **Speed** and **Intensity** | Set the effect's speed and intensity sliders (0 to 255). |
| **Nightlight** | Starts the timer that fades the strip out. See [fade out with the timer](colors-and-effects.md#fade-out-with-the-timer). |
| **Sync send** and **Sync receive** | Share changes with other WLED lights. See [sync WLED devices](sync-wled-devices.md). |
| **Reverse** | Runs the effect the other way along the strip. |
| **Freeze** | Pauses the effect where it is. |
| **Live override** | Only matters while another app streams light data to the MLED-1. 0 shows the stream, 1 shows the MLED-1's own look until the stream ends, and 2 shows its own look until the next restart. |
| **Audio reactive** | Turns on WLED's sound-reactive effects. They need a sound source, which the MLED-1 doesn't have built in, so leave it off. |
| **Firmware** | Shows the installed firmware and tells you when a new MLED-1 release is out. See [update or reflash](../troubleshooting/reflash.md). |
| **Restart** | Restarts the MLED-1. |
| **Estimated current** | What WLED estimates the strip is drawing, in mA. |
| **Max current** | The brightness limiter's setting, in mA. See [set the brightness limiter](../setup/led-strip.md#set-the-brightness-limiter). |
| **LED count** | The number of LEDs WLED is set for. |
| **IP** | The MLED-1's IP address. |

The **Configuration** controls change the strip right away. Pick a **Color palette**, drag **Speed** or **Intensity**, and watch the effect change:

<video class="phone-media" src="/assets/mled-1-ha-device-controls.mp4" autoplay loop muted playsinline aria-label="The MLED-1's device page in Home Assistant, with a new Color palette picked and the Speed and Intensity sliders dragged"></video>

A few more diagnostic sensors (uptime, free memory, and Wi-Fi signal) are disabled by default. To turn one on, click the **entities not shown** line under **Diagnostic**, select the sensor, click the gear icon, and turn on **Enabled**.

!!! warning "Preset and Playlist show Unavailable at first"

    **Preset** and **Playlist** stay **Unavailable** until you save a preset (or a playlist) on the MLED-1. That's normal. Save one with the [presets and playlists guide](presets-and-playlists.md), and they come alive within a few seconds.

### Segments in Home Assistant

With more than one [segment](segments.md), Home Assistant adds a light for each segment, plus a main light for the whole strip. **Speed**, **Intensity**, **Color palette**, and **Reverse** show up once per segment.

## Control it from the light card

Click the light on the device page or a dashboard to open its controls. Set brightness and color there, and pick an effect from the **Effect** list.

<video src="/assets/mled-1-ha-select-effect.mp4" autoplay loop muted playsinline aria-label="The MLED-1 light dialog in Home Assistant, with a new color picked on the wheel and Rainbow picked from the Effect list"></video>

## Example: turn the strip on at sunset

This automation turns your strip on in warm orange, at 60% brightness, 15 minutes before sunset.

1\. Go to **Settings → Automations & scenes** and click **Create automation**, then **Create new automation**.

[![Open your Home Assistant instance and show your automations.](https://my.home-assistant.io/badges/automations.svg)](https://my.home-assistant.io/redirect/automations/)

2\. Click the three dots in the top right and choose **Edit in YAML**.

3\. Paste the YAML below over what's there.

```yaml title="Strip on at sunset"
alias: MLED-1 on at sunset
description: Turns the LED strip on in warm orange before sunset.
triggers:
  - trigger: sun
    event: sunset
    offset: "-00:15:00"
actions:
  - action: light.turn_on
    target:
      entity_id: light.apollo_mled_1
    data:
      brightness_pct: 60
      rgb_color: [255, 160, 0]
      effect: Solid
mode: single
```

4\. If your light's entity ID isn't `light.apollo_mled_1`, replace it with yours. Open the light, click the gear icon, and copy its **Entity ID**.

5\. Click **Save**.

To check it now, open the automation's three-dot menu and choose **Run actions**. The strip turns on in warm orange.

!!! tip "Make it your own"

    - **Run an effect:** change `Solid` to an effect name from the light's **Effect** list, such as `Candle` or `Rainbow`.
    - **Use a preset instead:** replace the `light.turn_on` action with the one below, using the name of a preset saved on the MLED-1.
    - **Turn it off at bedtime:** add a second automation with a **Time** trigger and the `light.turn_off` action.
    - **Show alerts:** blink the strip red when a door opens, or color it by a sensor reading. See [show Home Assistant alerts on your strip](home-assistant-alerts.md).
    - **Celebrate when your team scores:** with an Apollo M-1 running Apollo Automation Pulse, your strip can blink in your team's color. See [celebrate when your team scores](home-assistant-alerts.md#celebrate-when-your-team-scores).

```yaml title="Start a saved preset"
actions:
  - action: select.select_option
    target:
      entity_id: select.apollo_mled_1_preset
    data:
      option: Movie night
```

!!! success "Next step: show alerts on your strip"

    Your MLED-1 is part of your smart home. Now make it tell you things: blink red when a door opens, or shade from green to red as the air gets stuffy.

    [Show Home Assistant alerts on your strip](home-assistant-alerts.md){ .md-button .md-button--primary }
    [WLED app](wled-app.md){ .md-button }

[Join our Discord if you need more help! :simple-discord:](https://link.apolloautomation.com/discord){ .md-button }
