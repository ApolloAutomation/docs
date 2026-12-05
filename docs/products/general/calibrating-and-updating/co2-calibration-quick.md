---
title: CO2 calibration tutorial (quick)
description: Step by step guide for re-calibrating your SCD40 CO2 sensor
---
# CO<sub>2</sub> calibration - The quick method - Desktop only not mobile

!!! info "Your sensor calibrates itself"

    The latest Apollo firmware enables the SCD40's automatic self-calibration by default on every device with the CO<sub>2</sub> sensor (AIR-1, R PRO-1, MSR-2, and MTR-1), so you only need this guide if you turned the **CO2 Auto Calibration** switch off. See the [full calibration guide](co2-calibration.md) for how auto calibration works and when to turn it off.

!!! tip "Calibrate manually every 1 to 2 years when auto calibration is off"

    The <a href="https://sensirion.com/products/catalog/SCD40" title="Documentation on SCD40 CO<sub>2</sub> Sensor!" target="_blank" rel="noreferrer nofollow noopener">SCD40 CO<sub>2</sub> sensor</a> has a long lifetime (<a href="https://sensirion.com/media/documents/48C4B7FB/67FE0194/CD_DS_SCD4x_Datasheet_D1.pdf" title="SCD4x datasheet showing lifetime over 10 years" target="_blank" rel="noreferrer nofollow noopener">over 10 years</a>), but with automatic self-calibration turned off it needs re-calibration back to the 420 ppm baseline every 1 to 2 years.

This article will guide you through a simple calibration of your CO<sub>2</sub> sensor for any Apollo Automation device!

1\. Plug in your sensor outdoors and leave it for at least 5 minutes to allow the readings to stabilize. This should be around <a href="https://climate.nasa.gov/vital-signs/carbon-dioxide/?intent=121" title="NASA CO<sub>2</sub> levels" target="_blank" rel="noreferrer nofollow noopener">420 ppm per NASA</a>. On an AIR-1, keep **Prevent Sleep** on (the default) so it stays awake while it collects readings.

![AIR-1 plugged into USB power sitting on concrete outdoors](/assets/air-1-co2-calibration-portrait-quick-pic-3.jpg)

2\. Go to your Home Assistant dashboard and hit the `e` key. An entity filter pops up. Type `Calibrate` and select your device's calibration button: **Calibrate CO2** on an AIR-1 with firmware 26.11.11.1 or newer, or **Calibrate SCD40 To 420ppm** on other devices and older AIR-1 firmware.

!!! tip "Hint"

    If you cannot get this menu to pop up, click somewhere on the <a href="https://www.home-assistant.io/" target="_blank" rel="noreferrer nofollow noopener">Home Assistant</a> dashboard then press your `e` key.

![Home Assistant entity search for Calibrate CO2 with the AIR-1 Calibrate SCD40 To 420ppm button circled](/assets/co2-calibration-quick-pic-1.png)

*Shown on older AIR-1 firmware. Firmware 26.11.11.1 and newer labels this button **Calibrate CO2**.*

3\. Click **Press**.

![Calibrate SCD40 To 420ppm dialog with the Press button circled and an arrow to the new logbook entry](/assets/co2-calibration-quick-pic-2.png)

With **Calibrate SCD40 To 420ppm**, you're done. With **Calibrate CO2**, wait about 30 seconds, press `e` again, and open your AIR-1's **CO2 Calibration Result**. If it doesn't start with *Calibrated*, see [what each result means](../co2-calibration/#what-the-co2-calibration-result-means).
