---
title: Flash Luxio on your MLED-1
description: Install Luxio, open source firmware for Wi-Fi LED strips, on your Apollo MLED-1 from your browser with Luxio Studio, then set it up for your strip and Wi-Fi.
---
# Flash Luxio on your MLED-1

Your Apollo MLED-1 ships with Apollo's build of WLED, and it can run [Luxio](https://luxio.lighting/) instead. Luxio is open source firmware for Wi-Fi LED strips, created by Emile Nijssen, who also founded Homey. It gives your strip colors, gradients, and animations you can write yourself, and it works with the Luxio apps, Homey, Home Assistant, and Matter. The MLED-1 is on Luxio's list of recommended controllers, and you flash it from your browser in a few minutes.

![Luxio's Recommended Controllers list, with the Apollo Automation MLED-1 row: ESP32, 5V, no relay, no button, and a check for Matter](/assets/mled-1-luxio-recommended.png)

!!! tip "Who supports what"

    Luxio is a third-party project. Help with Luxio itself, its apps, and its integrations comes from the [Luxio project on GitHub](https://github.com/luxio-lighting). Apollo supports the MLED-1 hardware and its WLED firmware, so if you want to go back to WLED, we're here to help on [Discord](https://link.apolloautomation.com/discord).

## What changes when you switch

Luxio replaces WLED on the MLED-1. Here's what that means before you start:

- **Your WLED setup doesn't carry over.** WLED's settings, presets, and playlists stay behind, and so does the WLED page. To keep a copy, open the MLED-1's WLED page, go to **Config → Security & Updates**, and use **Backup & Restore** before you flash.
- **You add it again in your apps.** The WLED app, the WLED integration in Home Assistant, and the Apollo MLED-1 device in Homey's Apollo Automation app stop reaching the MLED-1. Luxio has its own apps, a Luxio app for Homey, and a Luxio integration for Home Assistant. [Use Luxio](../use-luxio/) shows how to add it again.
- **The button stops controlling your strip.** On WLED, the button turns the strip on and off, brings the hotspot back, and factory resets the MLED-1. Under Luxio it still works for boot mode when you plug in USB.
- **Setup happens over USB.** Luxio Studio installs the firmware, puts the MLED-1 on your Wi-Fi, and sets up your strip over the same USB cable, so the **Apollo MLED-1 Hotspot** goes away.
- **You can switch back anytime.** The Apollo installer puts WLED back in a few minutes. See [go back to WLED](../use-luxio/#go-back-to-wled).

!!! warning "Keep your strip within 3A"

    WLED on the MLED-1 limits current to 850 mA out of the box. Luxio doesn't have that limiter, so on a long strip, keep the brightness down and use a power supply that matches your strip. The MLED-1 is rated for 5V and 3A.

## What you need

!!! note "Before you start"

    - A computer with Google Chrome or Microsoft Edge. Luxio Studio flashes over USB from the browser, which Firefox and Safari can't do.
    - A USB cable that carries data, not only power.
    - A 5V addressable LED strip wired to the MLED-1's WAGO connector. See [wire up your LED strip](../../setup/getting-started/#wire-up-your-led-strip).
    - Your Wi-Fi network name and password. The MLED-1 joins 2.4 GHz networks.

Luxio supports WS2811, WS2812, WS2812B, WS2813, WS2815, WS2814, SK6812, and WS2805 strips. The MLED-1 is a 5V controller, so use a 5V strip such as WS2812B, WS2813, SK6812, or a 5V WS2811. WS2805, WS2814, and WS2815 strips usually run on 12V or 24V and need a different controller.

## Flash Luxio with Luxio Studio

Luxio Studio is Luxio's web app. It downloads the latest Luxio firmware, checks it, and installs it on the MLED-1 over USB, then walks you straight into setup.

1\. Plug the MLED-1 into your computer with a USB data cable. Leave your strip connected, so you can see it light up during setup.

2\. Open [Luxio Studio](https://studio.luxio.lighting/) in Chrome or Edge.

3\. Click **Flash my ESP32**. If Studio already lists other Luxio lights, click **+** (**Add Device**) at the top of the sidebar instead.

![Luxio Studio's Set up Luxio window, with the 1 Connect, 2 Install, and 3 Configure steps along the top and the Connect ESP32 button](/assets/mled-1-luxio-setup-window.png){ .phone-media }

4\. In the **Set up Luxio** window, click **Connect ESP32**. Pick the MLED-1's serial port in the browser popup and click **Connect**.

5\. Studio detects the MLED-1, downloads Luxio, and installs it. Keep the MLED-1 plugged in and the tab open while the progress bar fills.

<!-- TODO(video): mled-1-luxio-flash.mp4, Luxio Studio in Chrome with an MLED-1 on USB: Flash my ESP32, Connect ESP32, the serial port picked in the browser popup, the progress bar filling, and Studio reconnecting over USB. Needs an MLED-1 on USB that can be flashed; blank the serial port name if it includes a serial number. -->

6\. When the install finishes, the MLED-1 restarts and Studio connects to it over USB on its own. This can take up to a minute.

If Studio shows **Luxio is installed** but doesn't connect, unplug the MLED-1, plug it back in, click **Connect to Luxio**, and pick its serial port again.

## Set it up for your MLED-1

Right after it connects, Studio opens setup: first Wi-Fi, then your LED strip. The strip step is where the MLED-1 needs one change from Luxio's starting values.

### Connect to Wi-Fi

1\. Under **Connect to Wi-Fi**, pick your network from **SSID**. If it isn't listed, choose **Other secured network…** and type its name.

2\. Type your Wi-Fi **Password** and click **Connect**.

<!-- TODO(image): mled-1-luxio-wifi-step.png, Studio's Connect to Wi-Fi step for a freshly flashed MLED-1, with the SSID list open. Needs an MLED-1 on USB; blank every network name and the password. -->

Once the MLED-1 joins, Studio shows **Connected to** your network name and moves on to the LED strip. **Skip** leaves Wi-Fi for later; you can still control the MLED-1 over USB or Bluetooth.

### Set up your LED strip

!!! warning "Set Data Pin to 13"

    The MLED-1 drives your strip from GPIO 13. Luxio starts with a different pin, so your strip stays dark until you change **Data Pin** to `13`.

1\. Under **LED Strip**, set each value for the MLED-1:

| Setting | Set it to |
| --- | --- |
| **Type** | Your strip's LED chip. For a WS2812B strip, pick **WS2812**. |
| **LED Count** | The number of LEDs on your strip. Luxio starts at 1, so only the first LED lights until you change it. |
| **Data Pin** | `13` |
| **Enable Relay** | Off. The MLED-1 has no relay. |
| **Enable Button** | Off, as on Luxio's recommended controller list. |

Changes show up on your strip right away, so you can count along as you raise **LED Count**.

<!-- TODO(image): mled-1-luxio-strip-step.png, Studio's LED Strip step on an MLED-1, with Type WS2812, LED Count set to the strip's length, and Data Pin 13. Needs an MLED-1 on USB with a strip connected. -->

2\. Click **Save**.

Your whole strip now lights up, and the MLED-1 opens in Studio under the name **Luxio**.

## Test it

Before you mount the MLED-1, give it a quick check from Studio:

1\. Flip the power switch at the top of the page off and on, and drag the brightness slider.

2\. On the **Color** tab, pick a color on the wheel. Every LED on the strip turns that color.

3\. To give the MLED-1 its own name, click **⋯** (**Luxio settings**) at the top of the page, edit **Name**, and click **Save**.

<!-- TODO(video): mled-1-luxio-first-test.mp4, an LED strip on the MLED-1 changing color as a color is picked in Luxio Studio, then a gradient and an animation. Needs an MLED-1 running Luxio with a strip. -->

If every LED follows along, your MLED-1 is running Luxio.

## Troubleshooting

### No serial port shows up

- Use Chrome or Edge on a computer. In other browsers, Studio says **Flashing requires Google Chrome on a computer with USB**.
- Try a different USB cable. Many cables only carry power.
- Close anything else using the MLED-1's serial port, such as an Apollo installer tab, another Studio tab, the ESPHome Device Builder, or a serial monitor. Only one page or app can open a serial port at a time.
- On Linux, click **No devices showing up on Linux?** in the **Set up Luxio** window and follow the steps it shows.

### The install stops with an error

Click **Installation log** in the **Set up Luxio** window to see where it stopped. Then close the window, start the MLED-1 in boot mode, which makes it wait for new firmware, and flash again from step 3:

1\. Unplug the MLED-1 from USB.

2\. Press and hold the MLED-1's button.

3\. While still holding the button, plug the USB cable back in, then let go.

The same steps are in [update or reflash the MLED-1](../../troubleshooting/reflash/#if-the-installer-cant-connect). Once the install finishes, unplug the MLED-1 and plug it back in so it starts up normally, then click **Connect to Luxio**.

### The strip stays dark, or only some LEDs light

Click **⋯** (**Luxio settings**) and check the values under **LED STRIP**. **Data Pin** must be `13`, and **LED Count** must match your strip. Click **Save** after any change.

### The colors are wrong

Luxio sets the color order from the strip **Type**. If red and green look swapped, try **WS2811** in place of **WS2812**, or the other way round. A strip with a white channel needs **SK6812**.

Still stuck? For Luxio itself, see the [Luxio project on GitHub](https://github.com/luxio-lighting). For the MLED-1 hardware, or to go back to WLED, reach out on [Discord](https://link.apolloautomation.com/discord) or at support@apolloautomation.com.

!!! success "Next step: use Luxio"

    Your MLED-1 is running Luxio. Now control it from your phone, add it to your smart home, and play your first animation.

    [Use Luxio](../use-luxio/){ .md-button .md-button--primary }
