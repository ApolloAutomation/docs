---
title: Use the MLED-1 without Wi-Fi
description: Run and control your Apollo MLED-1 with no Wi-Fi network at all, using its own hotspot, and put a password on that hotspot.
---
# Use the MLED-1 without Wi-Fi

Your Apollo MLED-1 doesn't need a Wi-Fi network. Until you give it one, it makes its own, the **Apollo MLED-1 Hotspot**, and you control your strip straight from your phone. Nothing goes through the internet, which is what you want in a camper, on a boat, at a market stall, or in a workshop with no network.

## Connect to the MLED-1's hotspot

1\. Plug in your MLED-1. The board has no status LED, so give it a few seconds.

2\. On your phone or laptop, open the Wi-Fi list and join **Apollo MLED-1 Hotspot**. It's an open network out of the box, so there's no password to type. You can [set one](#put-a-password-on-the-hotspot) once you're up and running. (1)
{ .annotate }

1.  Your phone may warn that the network has no internet and ask whether to stay connected. Choose to stay connected. Apps that need the internet may stall until you leave the network again.

3\. Open <a href="http://4.3.2.1/" target="_blank" rel="noopener">http://4.3.2.1/</a> in a browser, or wait for the **Welcome to WLED** page to open on its own, then select **TO THE CONTROLS!**.

![The Welcome to WLED page on the MLED-1, with the WIFI SETTINGS and TO THE CONTROLS! buttons](/assets/mled-1-welcome.png){ .phone-media }

From here you get everything the WLED page offers: colors, effects, palettes, segments, presets, playlists, and the timer, all without the MLED-1 ever touching a network. The [colors, effects, and palettes guide](../examples/colors-and-effects.md) is a good place to start.

!!! tip "Use a real browser if a control is missing"

    Your phone may open the WLED page in a small sign-in window by itself. Most of WLED works there, but if a control is missing or does nothing, open <a href="http://4.3.2.1/" target="_blank" rel="noopener">http://4.3.2.1/</a> in your regular browser instead.

## Put a password on the hotspot

The hotspot ships open so first setup is quick, which also means anyone in range can join it and change your lights. (1) If the MLED-1 lives somewhere public, set a password once you're up and running.
{ .annotate }

1.  Someone who joins can't reach the rest of your home network, since the MLED-1's hotspot isn't connected to anything. What they can do is change your colors, effects, presets, and settings.

1\. With your phone or computer joined to **Apollo MLED-1 Hotspot**, open <a href="http://4.3.2.1/" target="_blank" rel="noopener">http://4.3.2.1/</a>.

2\. Click **Config**, then **WiFi & Network**.

3\. Scroll to **Configure Access Point**.

4\. Type a password of 8 to 63 characters in **AP password**. Leave **AP SSID** as **Apollo MLED-1 Hotspot** and **AP opens** as **No connection after boot**.

![The Configure Access Point section on the MLED-1, with AP SSID set to Apollo MLED-1 Hotspot, an empty AP password box, Access Point WiFi channel 6, and AP opens set to No connection after boot](/assets/mled-1-access-point.png)

5\. Click **Save & Connect**. The hotspot restarts with your password.

6\. Join **Apollo MLED-1 Hotspot** again, typing the password this time.

!!! warning "Write the password down"

    You need it every time you join the hotspot. If you forget it, [reach the button](../examples/button-and-factory-reset.md#reach-the-button) inside the MLED-1's case, hold it for 5 to 10 seconds, and let go. Until the MLED-1 restarts, the hotspot opens as **Apollo MLED-1 Hotspot** with no password, even if you renamed it. Join it and set a new password. If you changed **AP SSID**, type your own name back in at the same time, before you click **Save & Connect**. See [the button](../examples/button-and-factory-reset.md#get-back-in-with-the-hotspot).

The button trick works for anyone who can open the case, so a password keeps out people in range of the hotspot, not people who can reach the board.

## Good to know

- **The hotspot is also your fallback.** Once the MLED-1 is on a Wi-Fi network, the hotspot goes away. If it starts up and can't reach that network, the hotspot opens again and <a href="http://4.3.2.1/" target="_blank" rel="noopener">http://4.3.2.1/</a> works as above. That's another reason to set a hotspot password, even if the MLED-1 normally lives on your Wi-Fi.
- **One hotspot name for every MLED-1.** Every MLED-1 without Wi-Fi broadcasts **Apollo MLED-1 Hotspot**. If you run several, change **AP SSID** on each one to tell them apart, such as `Apollo MLED-1 Kitchen`.
- **Home Assistant needs a network.** Home Assistant reaches the MLED-1 over your Wi-Fi, so it can't control a strip that's only on its own hotspot. When you're ready, [put it on your Wi-Fi](getting-started.md#connect-to-your-network).

!!! success "Next step: save your favorite looks"

    Without Wi-Fi, presets are the quickest way back to a look you like. Save a few and bring each one back with one tap or at power-up.

    [Presets and playlists](../examples/presets-and-playlists.md){ .md-button .md-button--primary }

[Join our Discord if you need more help! :simple-discord:](https://link.apolloautomation.com/discord){ .md-button }
