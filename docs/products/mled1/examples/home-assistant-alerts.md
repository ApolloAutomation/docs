---
title: Show Home Assistant alerts on your strip
description: Use Home Assistant automations to blink your Apollo MLED-1 strip red when a door opens, color it by a sensor reading, and celebrate when your team scores, then put your lights back.
---
# Show Home Assistant alerts on your strip

<span class="difficulty lvl-2">Difficulty: Level 2</span>

<p class="automation-steps-heading">🌱 New here? Try these first:</p>
<div class="automation-steps">
  <div class="step">
    <a class="step-title" href="../home-assistant/#example-turn-the-strip-on-at-sunset">Turn the strip on at sunset</a>
    <span class="difficulty lvl-1">Difficulty: Level 1</span>
  </div>
  <div class="step">
    <a class="step-title" href="../presets-and-playlists/">Save presets and playlists</a>
    <span class="difficulty lvl-1">Difficulty: Level 1</span>
  </div>
</div>

Your Apollo MLED-1 strip can tell you what's going on at home at a glance. Blink it red while the front door is open, shade it from green to red as the air gets stuffy, or flash it in your team's colors when they score. Each automation below puts your strip back the way it was afterward, so your everyday lighting carries on.

!!! note "Before you start"

    - Add the MLED-1 to Home Assistant. See [use the MLED-1 in Home Assistant](home-assistant.md).
    - Find your strip's entity ID. Open the light, click the gear icon, and copy its **Entity ID**. The examples use `light.apollo_mled_1`.

## How to add each example

Every example on this page goes in the same way:

1\. Go to **Settings → Automations & scenes** and click **Create automation**, then **Create new automation**.

[![Open your Home Assistant instance and show your automations.](https://my.home-assistant.io/badges/automations.svg)](https://my.home-assistant.io/redirect/automations/)

2\. Click the three dots in the top right and choose **Edit in YAML**.

3\. Paste the example over what's there.

4\. Replace `light.apollo_mled_1` and the other entity IDs with your own.

5\. Click **Save**.

## Blink red while a door is open

This one blinks the strip red the moment a door opens and puts your lights back when it closes. Swap the door for any sensor that turns on: a leak sensor, the garage door, or a motion sensor in the yard.

```yaml title="Blink red while a door is open"
alias: MLED-1 door alert
description: Blinks the LED strip red while the front door is open, then puts it back.
triggers:
  - trigger: state
    entity_id: binary_sensor.front_door
    to: "on"
actions:
  # Remember the strip's look before the alert
  - action: scene.create
    data:
      scene_id: mled_1_before_alert
      snapshot_entities:
        - light.apollo_mled_1
  - action: light.turn_on
    target:
      entity_id: light.apollo_mled_1
    data:
      brightness_pct: 100
      rgb_color: [255, 0, 0]
      effect: Blink
  - wait_for_trigger:
      - trigger: state
        entity_id: binary_sensor.front_door
        to: "off"
    timeout: "00:10:00"
  - action: scene.turn_on
    target:
      entity_id: scene.mled_1_before_alert
mode: single
```

Replace `binary_sensor.front_door` (in both places) with your own door sensor. If the door stays open for 10 minutes, the strip goes back anyway, so the alert never runs all night.

To check it, open the door. The strip blinks red, and goes back to its usual look when you close the door.

## Color the strip by a sensor reading

This one turns your strip into a status light. Here it follows the CO<sub>2</sub> reading from an Apollo AIR-1: green when the air is fresh, orange as it gets stuffy, and red when it's time to open a window. It only changes the color while the strip is on, so it never switches your lights on by itself.

```yaml title="Color the strip by CO2"
alias: MLED-1 air quality color
description: Colors the LED strip green, orange, or red from a CO2 reading.
triggers:
  - trigger: state
    entity_id: sensor.apollo_air_1_co2
conditions:
  - condition: state
    entity_id: light.apollo_mled_1
    state: "on"
actions:
  - action: light.turn_on
    target:
      entity_id: light.apollo_mled_1
    data:
      effect: Solid
      rgb_color: >-
        {%- set co2 = states('sensor.apollo_air_1_co2') | float(0) -%}
        {{ [0, 255, 0] if co2 < 800 else [255, 160, 0] if co2 < 1200 else [255, 0, 0] }}
mode: restart
```

Replace `sensor.apollo_air_1_co2` (in both places) with your own sensor. The same idea works for any number: outdoor temperature, the energy your home is using, or the battery level of your car. Change `800` and `1200` to the points where you want the color to change.

!!! tip "Use a segment as a status light"

    Want the rest of the strip to stay as it is? Split off a few LEDs at one end as their own [segment](segments.md). Home Assistant adds a light for each segment, so point the automation at that segment's light and only those LEDs change color.

## Celebrate when your team scores

If you have an Apollo M-1 running Apollo Automation Pulse, your MLED-1 strip can join the celebration. Follow [flash your lights when your team scores](../../m1/examples/game-day-score-lights.md), and replace the `actions:` section of its automation with the one below. The WLED integration doesn't support Home Assistant's `flash` option, so these blink the strip in your team's color for 10 seconds instead, then put it back.

```yaml title="Blink the strip in your team's color"
actions:
  - action: scene.create
    data:
      scene_id: mled_1_before_score
      snapshot_entities:
        - light.apollo_mled_1
  - action: light.turn_on
    target:
      entity_id: light.apollo_mled_1
    data:
      brightness_pct: 100
      rgb_color: [0, 80, 255]
      effect: Blink
  - delay: "00:00:10"
  - action: scene.turn_on
    target:
      entity_id: scene.mled_1_before_score
```

Change `rgb_color` to your team's color, as red, green, and blue values from 0 to 255.

## Make it your own

- **Pick a different effect:** change `Blink` or `Solid` to any name from the light's **Effect** list, such as `Breathe` or `Strobe`.
- **Use a preset for the alert:** save the alert look as a preset on the MLED-1, then swap the `light.turn_on` action for a `select.select_option` action on the **Preset** entity, as in [start a saved preset](home-assistant.md#example-turn-the-strip-on-at-sunset).
- **Only alert at night:** add a **State** condition that `sun.sun` is `below_horizon`, so the strip stays calm during the day.

!!! success "Next step: sync your WLED lights"

    Got more than one strip? Make them change together, so one alert lights up the whole room.

    [Sync WLED devices](sync-wled-devices.md){ .md-button .md-button--primary }

[Join our Discord if you need more help! :simple-discord:](https://link.apolloautomation.com/discord){ .md-button }
