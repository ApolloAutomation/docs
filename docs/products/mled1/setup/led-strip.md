---
title: Set up your LED strip
description: Wire a 5V addressable LED strip to the Apollo MLED-1, set its LED count, type, and color order in WLED, and set the brightness limiter for the 5V 3A rating.
---
# Set up your LED strip

<span class="difficulty lvl-1">Difficulty: Level 1</span>

WLED needs to know three things about your strip: how many LEDs it has, what kind of LEDs they are, and the order they expect red, green, and blue in. Get those right and every LED lights in the color you pick. By the end of this guide, your whole strip lights up correctly and the brightness limiter matches your power supply.

!!! note "Before you start"

    - Put your Apollo MLED-1 on your Wi-Fi. The [getting started guide](getting-started.md) walks you through it.
    - Check your strip's packaging or listing for its voltage, LED chip (such as WS2812B or SK6812), and number of LEDs.

## Pick a strip that works

The MLED-1 drives one addressable LED strip with a single data line. Your strip needs:

- **5V power.** The MLED-1 is rated for 5V and 3A. 12V and 24V strips, like WS2815 or 12V WS2811, need a different controller.
- **Three wires:** 5V, data, and ground. Strips with a separate clock wire (APA102, WS2801) need a fourth terminal the MLED-1 doesn't have.

Common strips that fit: WS2812B, WS2811 (5V), SK6812 RGB, and SK6812 RGBW.

## Wire it up

!!! danger "Unplug before you wire"

    Unplug the MLED-1 before you connect or move any wires. Use a 5V strip only.

1\. Find your strip's three wires: 5V, data, and ground. The data wire is often labeled **DIN** or **DI**. Use the end of the strip where the arrows point away from you.

2\. Match each wire to its hole on the MLED-1's WAGO connector. The case marks them **5V**, **IO13** (data), and **GND**, and the holes sit in the slot beside the push buttons.

![The MLED-1 case with arrows labeling its three wire holes: 5V at the top, IO13 (data) in the middle, and GND at the bottom](/assets/mled-1-case-labels.jpg)

!!! danger "Press lightly, and never lift"

    The push buttons look like levers, but they only move down, and only a little. A light press with the tip of the screwdriver opens the clamp. Pressing hard or prying a push button up can break the connector.

3\. For each wire, rest the tip of a small flathead screwdriver on the dimple in its push button and press down lightly. While you hold it down, push the wire all the way into its hole, then let go of the push button. Give the wire a gentle tug to check that it's held.

<video src="/assets/mled-1-wire-led-strip.mp4" autoplay loop muted playsinline aria-label="A small screwdriver pressing lightly down on each push button on the MLED-1's WAGO connector in turn while the strip's power, data, and ground wires go into the matching holes: 5V at the top, IO13 in the middle, and GND at the bottom"></video>

If a wire won't go in, don't press harder. Twist its strands together, line it up with the hole, and try again. To take a wire out, press the same push button lightly and pull the wire free.

4\. Plug the MLED-1 back into power.

The first 30 LEDs light up warm orange. That's WLED's starting look, and it tells you the wiring works.

!!! tip "Nothing lights up?"

    Check that the data wire goes to the strip's input end (arrows pointing away from the MLED-1). An addressable strip only takes data in one direction.

## Set the LED count, type, and color order

WLED starts out set for 30 **WS281x RGB** LEDs with **GRB** color order on GPIO 13. That matches most WS2812B strips, so you may only need to change the length.

1\. Open the MLED-1's WLED page in a browser at its IP address or mDNS address. If you don't know the address, [find the IP address and hostname](../troubleshooting/find-ip-address-and-hostname.md).

2\. Click **Config**, then **LED & Hardware**.

![The MLED-1's Config menu, with WiFi & Network, LED & Hardware, Pin Info, 2D Configuration, User Interface, Sync Interfaces, Time & Macros, and Usermods buttons](/assets/mled-1-config-menu.png){ .phone-media }

3\. Under **LED outputs**, set:

- **LED type** (the drop-down next to **1:**): the LED chip on your strip. Pick **WS281x RGB** for WS2812B and 5V WS2811 strips, or **SK6812/WS2814 RGBW** for strips with a separate white LED.
- **Color Order**: leave **GRB** for most WS2812B strips. If colors come out swapped, see the table below.
- **Length**: the number of LEDs on your strip. Count them, or multiply the LEDs per meter by the strip's length in meters.
- **Data GPIO**: leave it at **13**. That's the pin wired to the MLED-1's data terminal.

![LED & Hardware settings on the MLED-1 with one LED output set to WS281x RGB, Color Order GRB, Length 60, and Data GPIO 13](/assets/mled-1-led-settings.png)

<video class="phone-media" src="/assets/mled-1-led-count.mp4" autoplay loop muted playsinline aria-label="Opening Config, then LED & Hardware on the MLED-1's WLED page, scrolling to LED outputs, and changing Length from 600 to 150. The Recommended power supply line updates to match"></video>

4\. Click **Save**.

Go back to the main page, set the color to pure red, and check the whole strip. Every LED to the end of the strip should be red.

### Fix swapped colors

If the colors don't match what you picked, the color order is wrong. Set the color to pure red on the main page and look at the strip:

| You pick red, the strip shows | Set **Color Order** to |
| --- | --- |
| Red | Leave it as it is |
| Green | **RGB** |
| Blue | **BRG** or **BGR**. Try one, then check green too. |

For any other mix, try each **Color Order** in turn until red, green, and blue all match.

## Set the brightness limiter

The MLED-1 is rated for 5V and 3A. That's about 15 watts for the board and your strip together. WLED's automatic brightness limiter estimates how much current your LEDs draw and dims the whole strip only as much as it needs to stay under the limit you set, so the MLED-1 and your power supply never run past their rating.

The limiter starts at **850 mA**, which is safe on almost any USB power supply but makes a long strip look dim.

1\. Open **Config → LED & Hardware**.

2\. Make sure **Enable automatic brightness limiter** is ticked.

3\. Set **Maximum PSU Current** to what your power supply delivers, up to **3000** mA. If your supply is rated 2A, enter 2000.

4\. Leave **mA/LED** at **55mA (typ. 5V WS281x)** for WS2812B and similar strips.

5\. Click **Save**.

![The automatic brightness limiter section with Enable automatic brightness limiter ticked, Maximum PSU Current set to 3000 mA, and mA/LED set to 55mA](/assets/mled-1-abl-settings.png)

!!! warning "Keep Maximum PSU Current at 3000 mA or lower"

    The MLED-1's rating is 3A, even if your power supply delivers more. Setting a higher limit, or turning the limiter off, lets a long strip at full white draw more current than the board is built for.

### What 5V 3A means for your strip

Each WS2812B LED draws up to about 55 mA at full white. At 3000 mA, that's about 50 LEDs at full white brightness. A longer strip still works: WLED dims it as a whole when you ask for bright white, and most colors and effects draw far less than full white, so they look the same.

The **Recommended power supply for brightest white** line at the top of **LED & Hardware** shows what your strip would need with no limit at all.

!!! tip "Check the current in Home Assistant"

    The **Estimated current** sensor on the MLED-1's device page shows what WLED thinks the strip is drawing. If it sits at your limit, the limiter is dimming the strip. See [Home Assistant](../examples/home-assistant.md).

## Choose what happens at power-up

By default, the MLED-1 turns the strip on at half brightness every time it gets power. Under **Config → LED & Hardware → Power up**, you can change that:

- Untick **Turn LEDs on after power up/reset** to keep the strip off until you turn it on.
- Set **Bootup brightness** to the brightness you want (1 to 255).
- Pick a preset under **Apply preset** to start with a saved look. See [presets and playlists](../examples/presets-and-playlists.md).

Click **Save** when you're done.

!!! success "Next step: pick colors and effects"

    Your strip is set up. Now make it yours with colors, effects, and palettes.

    [Colors, effects, and palettes](../examples/colors-and-effects.md){ .md-button .md-button--primary }

[Join our Discord if you need more help! :simple-discord:](https://link.apolloautomation.com/discord){ .md-button }
