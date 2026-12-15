---
title: CO2 calibration tutorial
description: Step by step guide for re-calibrating your SCD40 CO2 sensor
---
# CO<sub>2</sub> calibration

!!! info "Your sensor calibrates itself"

    The latest Apollo firmware enables the SCD40's automatic self-calibration by default on every device with the CO<sub>2</sub> sensor (AIR-1, R PRO-1, MSR-2, and MTR-1). As long as the sensor sees fresh air (about 420 ppm) at least once a week, it corrects its own baseline and you never need to calibrate manually. Airing out the room once a week is enough.

    If your device sits in a space that rarely gets fresh air (a sealed office, a basement, a grow room), automatic self-calibration will slowly drag the readings down. Turn off the **CO2 Auto Calibration** switch on the device page in Home Assistant and calibrate manually with the steps below instead.

!!! tip "Calibrate manually every 1 to 2 years when auto calibration is off"

    The <a href="https://sensirion.com/products/catalog/SCD40" title="Documentation on SCD40 CO<sub>2</sub> Sensor!" target="_blank" rel="noreferrer nofollow noopener">SCD40 CO<sub>2</sub> sensor</a> has a long lifetime (<a href="https://sensirion.com/media/documents/48C4B7FB/67FE0194/CD_DS_SCD4x_Datasheet_D1.pdf" title="SCD4x datasheet showing lifetime over 10 years" target="_blank" rel="noreferrer nofollow noopener">over 10 years</a>), but with automatic self-calibration turned off it needs re-calibration back to the 420 ppm baseline every 1 to 2 years.

To calibrate manually, you'll take your sensor outside into fresh air and reset its baseline from Home Assistant.

![AIR-1 plugged into USB power on an outdoor concrete step for CO2 calibration](/assets/air-1-co2-calibration-portrait-image-1.jpg "AIR-1 Shown Outdoors for CO2 Calibration")

1\. Bring your sensor outside and plug it in. You might need a USB battery bank if you live in an apartment or otherwise cannot get power outside of your building. Leave it for at least 5 minutes so the readings settle. On an AIR-1, keep **Prevent Sleep** on (the default), or **Calibrate CO2** can't collect the 3 minutes of readings it needs.

2\. Head to the **ESPHome** integration page (**Settings → Devices & services → ESPHome**).

[![Open your Home Assistant instance and show an integration.](https://my.home-assistant.io/badges/integration.svg)](https://my.home-assistant.io/redirect/integration/?domain=esphome)

3\. Click device as shown in the image below.

![ESPHome integration device list in Home Assistant with the 1 device link under Kitchen AIR-1 circled](/assets/air-1-co2-calibration-image-2-1.jpg)

4\. Click **Press** next to your device's calibration button:

- **Calibrate CO2** on an AIR-1 with firmware 26.11.11.1 or newer, which calibrates to the **CO2 Calibration Target** (420 ppm unless you changed it)
- **Calibrate SCD40 To 420ppm** on other Apollo devices and on older AIR-1 firmware

![AIR-1 Controls card in Home Assistant with the Press button for Calibrate SCD40 circled](/assets/air-1-co2-calibration-image-3.jpg)

*Shown on older AIR-1 firmware. Firmware 26.11.11.1 and newer labels this button **Calibrate CO2**.*

With **Calibrate SCD40 To 420ppm**, you should see the CO<sub>2</sub> readings at 420 ppm or near it. It might take several attempts clicking the **Press** button for it to equalize correctly. If you don't see the SCD40 reporting 400 to 500 ppm, click the button again.

With **Calibrate CO2**, don't keep pressing it. Wait about 30 seconds, then check **CO2 Calibration Result** under **Diagnostic** on the same page. It reads *Calibrated to 420 ppm (was 455 ppm)* when the calibration worked, or says why it didn't. See [what each result means](#what-the-co2-calibration-result-means).

5\. Now your CO<sub>2</sub> sensor should be calibrated! Be sure to set up some nice cards on your dashboard so you can monitor the CO<sub>2</sub> levels.

![Home Assistant CO2 10-minute average graph comparing readings from several rooms over a day](/assets/air-1-co2-calibration-image-4.jpg)

!!! danger "Dangerous CO<sub>2</sub> level considerations"

    CO<sub>2</sub> levels in a closed, unventilated bedroom can quickly rise to concentrations that may impair focus or even pose health risks.

Note the steep decline in CO<sub>2</sub> ppm detected due to the door and window being opened and fan turned on.

![Home Assistant history graph of MSR-1 CO2 climbing overnight to about 2,500 ppm, then dropping sharply](/assets/air-1-co2-calibration-image-5.jpg)

<a href="https://www.dhs.wisconsin.gov/chemical/carbondioxide.htm" target="_blank" rel="noreferrer nofollow noopener">Wisconsin Department of Health CO<sub>2</sub> Level Chart</a>

![List of CO2 levels from 400 to 40,000 ppm and their potential health effects](/assets/air-1-co2-calibration-image-6.jpg)

!!! example "CO<sub>2</sub> levels dropping due to HVAC Fan on a schedule"

    This could be improved by increasing air exchange to get below 1000 ppm for a safer environment.

![Bedroom CO2 graph in ppm with repeated drops from an HVAC fan running on a schedule](/assets/plotly-co2-graph.png)

## What the CO2 Calibration Result means

On an AIR-1 with firmware 26.11.11.1 or newer, **Calibrate CO2** only calibrates when the last 3 minutes of readings are steady (within 20 ppm of each other) and their average is within 100 ppm of the **CO2 Calibration Target**. That way, a press indoors by mistake usually changes nothing. Within about 30 seconds of a press, **CO2 Calibration Result** tells you what happened:

| Result | What to do |
| --- | --- |
| *Calibrated to 420 ppm (was 455 ppm)* | Nothing. The sensor took the new baseline. |
| *Not calibrated: less than 3 minutes of readings* | Wait 3 minutes and press again. The AIR-1 needs 3 minutes of readings after it starts up and after each calibration. If this comes back every time, turn on **Prevent Sleep**: a sleeping AIR-1 isn't awake long enough. |
| *Not calibrated: readings not steady (410-440 ppm)* | Keep the AIR-1 still and away from people, breath, and exhaust, then press again a few minutes later. |
| *Not calibrated: 560 ppm is too far from 420 ppm* | Check that the AIR-1 is really in fresh air and that **CO2 Calibration Target** is set to 420 ppm. If both are right, the sensor is more than about 100 ppm off. See [If your AIR-1 reads more than 100 ppm off](#if-your-air-1-reads-more-than-100-ppm-off). |
| *Not calibrated: the sensor is busy* | Don't press again yet. A calibration is still running, or the AIR-1 is applying the **CO2 Auto Calibration** setting, which it also does right after it starts up. Check the result again in 30 seconds. If it now says *Calibrated*, you're done. If it still says the sensor is busy, press again. |
| Any other message, or *Unknown* (blank on the web page) after a press | Wait 3 minutes and press again. If the same message comes back, [ask on Discord](https://link.apolloautomation.com/discord). |

## If your AIR-1 reads more than 100 ppm off

**Calibrate CO2** won't calibrate a sensor that reads more than about 100 ppm away from the target, so a sensor that has drifted further needs the AIR-1's `calibrate_co2_value` action.

!!! warning "Run the action outdoors only"

    The action skips every check and calibrates straight away. Run it only with the AIR-1 outdoors and its readings settled, or it sets the wrong baseline.

1. Open **Settings → Tools → Actions** (**Developer tools → Actions** before Home Assistant 2026.8):

    [![Open your Home Assistant instance and show your action tools.](https://my.home-assistant.io/badges/tools_actions.svg)](https://my.home-assistant.io/redirect/tools_actions/)

2. Search for `calibrate_co2_value` in the **Action** field and pick your AIR-1's action, `esphome.apollo_air_1_xxxxxx_calibrate_co2_value`, where `xxxxxx` is the end of its MAC address.

3. Set **co2_ppm** to `420` and click **Perform action**.

The **CO2** reading settles near 420 ppm within a few minutes. **CO2 Calibration Result** doesn't report this action, so check the reading instead.
