---
title: Pinout - M-1 LED Matrix
description: Pin map of the M-1 controller (Rev6), with the GPIO number behind every HUB75 line, the microphone addon and the button.
---
# M-1 controller pinout

Use this map to find the GPIO numbers on your M-1 controller when you set up custom firmware, wire your own HUB75 panel, or check WLED and ESPHome pin settings.

!!! note "Check your controller revision"

    This map is for Rev6 controllers. The revision is printed on the controller board. Rev4 controllers use different pins, listed [below](#rev4-controllers).

![M-1 controller Rev6 pinout with the 16-pin HUB75 connector, the microphone addon pins and the button, each labeled with its ESP32-S3 GPIO number](/assets/apollo-m1-rev6-pinout.webp)

## HUB75 connector

The table follows the standard HUB75 pin order, with pin 1 at the top left.

| Pin | Signal | GPIO | | Pin | Signal | GPIO |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | R1 | GPIO1 | | 2 | G1 | GPIO5 |
| 3 | B1 | GPIO6 | | 4 | Ground | |
| 5 | R2 | GPIO7 | | 6 | G2 | GPIO13 |
| 7 | B2 | GPIO9 | | 8 | E | GPIO38 |
| 9 | A | GPIO16 | | 10 | B | GPIO48 |
| 11 | C | GPIO47 | | 12 | D | GPIO21 |
| 13 | CLK | GPIO18 | | 14 | LAT | GPIO8 |
| 15 | OE | GPIO4 | | 16 | Ground | |

In ESPHome, the `apollo-automation-m1-rev6` board preset of the HUB75 display sets all of these pins for you.

## Microphone and button

| Function | GPIO |
| --- | --- |
| Microphone SD (data) | GPIO10 |
| Microphone SCK (bit clock) | GPIO11 |
| Microphone WS (word select) | GPIO12 |
| Button | GPIO0 |

The microphone pins are for the [microphone addon](../addons/adding-microphone-to-m-1.md). The button is also the boot button, so holding it while you plug in power puts the M-1 in [boot mode](../troubleshooting/m1-boot-mode.md).

!!! tip "Same pins as the MoonHub75"

    The Rev6 controller uses the same HUB75 and microphone pins as the MoonModules MoonHub75 board, so firmware built for the MoonHub75 pinout runs on it.

## Rev4 controllers

Rev4 controllers drive the HUB75 connector from different GPIOs and have no microphone connector. In ESPHome, use the `apollo-automation-m1-rev4` board preset.

| Signal | GPIO | Signal | GPIO |
| --- | --- | --- | --- |
| R1 | GPIO42 | A | GPIO45 |
| G1 | GPIO41 | B | GPIO36 |
| B1 | GPIO40 | C | GPIO48 |
| R2 | GPIO38 | D | GPIO35 |
| G2 | GPIO39 | E | GPIO21 |
| B2 | GPIO37 | LAT | GPIO47 |
| CLK | GPIO2 | OE | GPIO14 |
