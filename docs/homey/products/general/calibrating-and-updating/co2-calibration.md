---
title: CO₂ calibration
description: "Step by step guide for re-calibrating your SCD40 CO2 sensor"
---
# CO<sub>2</sub> calibration

!!! info "Your sensor calibrates itself"

    The latest Apollo firmware enables the SCD40's automatic self-calibration by default on every device with the CO<sub>2</sub> sensor (AIR-1, R PRO-1, MSR-2, and MTR-1). As long as the sensor sees fresh air (about 420 ppm) at least once a week, it corrects its own baseline and you never need to calibrate manually. Airing out the room once a week is enough.

    If your device sits in a space that rarely gets fresh air (a sealed office, a basement, a grow room), automatic self-calibration will slowly drag the readings down. Turn off the **CO2 Auto Calibration** switch in your device's settings and calibrate manually with the steps below instead.

!!! tip "Calibrate manually every 1 to 2 years when auto calibration is off"

    The <a href="https://sensirion.com/products/catalog/SCD40" title="Documentation on SCD40 CO<sub>2</sub> Sensor!" target="_blank" rel="noreferrer nofollow noopener">SCD40 CO<sub>2</sub> sensor</a> has a long lifetime (<a href="https://sensirion.com/media/documents/48C4B7FB/67FE0194/CD_DS_SCD4x_Datasheet_D1.pdf" title="SCD4x datasheet showing lifetime over 10 years" target="_blank" rel="noreferrer nofollow noopener">over 10 years</a>), but with automatic self-calibration turned off it needs re-calibration back to the 420 ppm baseline every 1 to 2 years.

You'll take your sensor outside into fresh air and calibrate it from its settings in Homey.

![AIR-1 Shown Outdoors for CO2 Calibration Portrait Image](/assets/air-1-co2-calibration-portrait-image-1.jpg "AIR-1 Shown Outdoors for CO2 Calibration")

1\. Bring your sensor outside and plug it in. You might need a USB battery bank if you live in an apartment or otherwise cannot get power outside of your building. Leave it for at least 5 minutes so the readings settle.

2\. Open your Homey app or desktop browser and navigate to the Homey Dashboard.

3\. Navigate to your device, such as via the "Favorite Devices" section and right click (or on mobile short hold) then click on Settings.

![Homey Favorite Devices menu for the Apollo AIR-1 with Settings highlighted](/assets/co2-calibration-homey-pic-1.png)

!!! warning "AIR-1 firmware 26.11.11.1 and newer"

    This firmware replaced **Calibrate SCD40 to 420ppm** with **Calibrate CO2**. The old action may still be listed under **Maintenance**, but it no longer works. Follow [Calibrate CO2 on newer AIR-1 firmware](#calibrate-co2-on-newer-air-1-firmware) instead of steps 4 and 5.

4\. Scroll down until you see "Maintenance" and select it on mobile, then click on "Calibrate SCD40 to 420ppm" and you should see the CO<sub>2</sub> readings at 420 ppm or near it.

![Homey AIR-1 settings with Calibrate SCD40 to 420ppm under Maintenance highlighted](/assets/co2-calibration-homey-pic-2.png)

It might take several attempts selecting **Calibrate SCD40 to 420ppm** for it to equalize correctly. If you don't see the SCD40 reporting 400 to 500 ppm, click the button again.

5\. Now your CO<sub>2</sub> sensor should be calibrated! Be sure to set up some nice flows and check out the insights so you can monitor the CO<sub>2</sub> levels.

![Homey CO2 graph for the Apollo AIR-1 with readings between 550 and 700 ppm](/assets/co2-calibration-homey-pic-3.png)

!!! danger "Dangerous CO<sub>2</sub> level considerations"

    CO<sub>2</sub> levels in a closed, unventilated bedroom can quickly rise to concentrations that may impair focus or even pose health risks.

Note the steep decline in CO<sub>2</sub> ppm detected due to the door and window being opened and fan turned on.

![Home Assistant history of MSR-1 CO2 rising to about 2,500 ppm overnight, then dropping steeply](/assets/air-1-co2-calibration-image-5.jpg)

<a href="https://www.dhs.wisconsin.gov/chemical/carbondioxide.htm" target="_blank" rel="noreferrer nofollow noopener">Wisconsin Department of Health CO<sub>2</sub> Level Chart</a>

![CO2 level chart listing ppm ranges from 400 to 40,000 and their potential health effects](/assets/air-1-co2-calibration-image-6.jpg)

!!! example "CO<sub>2</sub> levels dropping due to HVAC Fan on a schedule"

    This could be improved by increasing air exchange to get below 1000 ppm for a safer environment.

![Bedroom CO2 graph rising and falling with the HVAC fan schedule, peaking near 1,500 ppm](/assets/plotly-co2-graph.png)

## Calibrate CO2 on newer AIR-1 firmware

AIR-1 firmware 26.11.11.1 and newer calibrates with **Calibrate CO2**. It only calibrates once the readings are steady, and it reports what happened in **CO2 Calibration Result**. Homey doesn't show that result, so you'll read it on the sensor's own web page.

1. Bring your AIR-1 outside, plug it in, and leave it for at least 5 minutes. Keep **Prevent Sleep** on (the default), or the AIR-1 can't collect the readings it needs.
2. Open the sensor's web page at `http://apollo-air-1-xxxxxx.local`, where `xxxxxx` is the last 6 characters of its MAC address. With the Apollo Automation app 2.4.5 or newer, the device's settings in Homey show the full address under **Device information**.
3. Press **Calibrate CO2** on the web page. Recent versions of the Apollo Automation app also show it as a button on the device in Homey.
4. Wait about 30 seconds, then check **CO2 Calibration Result** on the web page.

It reads *Calibrated to 420 ppm (was 455 ppm)* when the calibration worked. Anything else says why it didn't: see [what each result means](../../../../../products/general/calibrating-and-updating/co2-calibration/#what-the-co2-calibration-result-means). If it says the reading is too far from 420 ppm, [ask on Discord](https://link.apolloautomation.com/discord) for help.
