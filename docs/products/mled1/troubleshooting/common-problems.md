---
title: Fix common MLED-1 problems
description: Fix the most common Apollo MLED-1 problems, from wrong colors and a dim or partly dark strip to a missing hotspot and Unavailable entities in Home Assistant.
---
# Fix common MLED-1 problems

Most problems with an Apollo MLED-1 come down to a setting that doesn't match your strip, or the MLED-1 being on a different network than you expect. Find your problem below for the fix.

## The strip

| Problem | Fix |
| --- | --- |
| Nothing lights up | Check that the data wire goes to the strip's input end (the arrows point away from the MLED-1), and that each wire sits firmly in its WAGO terminal. Check that the strip is a 5V addressable strip. See [set up your LED strip](../setup/led-strip.md#wire-it-up). |
| A wire won't go in, or won't stay in | Press the wire's push button down lightly, push the wire all the way in, and let go. The push buttons only press down, so never pry one up. If one is broken or loose, reach out so we can help. See [wire it up](../setup/led-strip.md#wire-it-up). |
| Only the first 30 LEDs light up | WLED starts out set for 30 LEDs. Set **Length** to your strip's LED count under **Config → LED & Hardware**. See [set the LED count, type, and color order](../setup/led-strip.md#set-the-led-count-type-and-color-order). |
| The colors are wrong (red shows as green, for example) | Change **Color Order** under **Config → LED & Hardware**. See [fix swapped colors](../setup/led-strip.md#fix-swapped-colors). |
| Random colors or flicker on every LED | The LED type is wrong. Pick your strip's chip under **Config → LED & Hardware**. If it's right, check the ground wire is firmly connected. |
| The strip looks dim, or bright white looks yellowish | The brightness limiter is holding it back. Raise **Maximum PSU Current** to match your power supply, up to 3000 mA. See [set the brightness limiter](../setup/led-strip.md#set-the-brightness-limiter). |
| The strip comes on by itself after a power cut | That's the default. Untick **Turn LEDs on after power up/reset** under **Config → LED & Hardware → Power up**. |
| The board itself stays dark | That's normal. The MLED-1 has no status LED. Check it's working by joining its hotspot or opening its WLED page. |

## Wi-Fi and finding the MLED-1

| Problem | Fix |
| --- | --- |
| I can't see **Apollo MLED-1 Hotspot** | The hotspot only opens when the MLED-1 isn't connected to Wi-Fi after it starts up. If it's already on your Wi-Fi, [find its address](find-ip-address-and-hostname.md) instead. To open the hotspot anyway, [reach the button](../examples/button-and-factory-reset.md#reach-the-button) inside the case, hold it for 5 to 10 seconds, and let go. |
| The setup page doesn't open after I join the hotspot | Open <a href="http://4.3.2.1/" target="_blank" rel="noopener">http://4.3.2.1/</a> in a browser. If your phone warns that the network has no internet, choose to stay connected. |
| The MLED-1 doesn't join my Wi-Fi | Check the network name and password; passwords are case sensitive. The MLED-1 needs a 2.4 GHz network. When it can't connect, the hotspot comes back, so you can try again. |
| `http://4.3.2.1/` stopped working | That address only works while you're connected to the MLED-1's hotspot. On your Wi-Fi, use its IP address or hostname. See [find the IP address and hostname](find-ip-address-and-hostname.md). |
| I changed my Wi-Fi and now it's gone | Unplug the MLED-1 and plug it back in. It can't reach the old network, so the hotspot opens. Join it and enter your new Wi-Fi details. |
| I forgot the hotspot password I set | [Reach the button](../examples/button-and-factory-reset.md#reach-the-button) inside the case, hold it for 5 to 10 seconds, and let go. Until the MLED-1 restarts, the hotspot opens as **Apollo MLED-1 Hotspot** with no password, even if you renamed it. Set a new password, and type your own **AP SSID** back in if you changed it, before you click **Save & Connect**. See [use the MLED-1 without Wi-Fi](../setup/use-without-wifi.md#put-a-password-on-the-hotspot). |

## Home Assistant

| Problem | Fix |
| --- | --- |
| Home Assistant didn't discover the MLED-1 | Add it by hand with the WLED integration and the MLED-1's IP address. See [add the MLED-1](../examples/home-assistant.md#add-the-mled-1). |
| **Preset** and **Playlist** show **Unavailable** | That's normal until you save a preset (or playlist) on the MLED-1. See [presets and playlists](../examples/presets-and-playlists.md). |
| The device shows **Unavailable** | The MLED-1 is off the network or its IP address changed. Open its WLED page to check it's online. Giving it a fixed IP address in your router keeps it in the same place. |

## Firmware

| Problem | Fix |
| --- | --- |
| WLED's **Auto update** button doesn't work | On firmware 16.0.1 it can't fetch MLED-1 builds. Update once with the Apollo installer, a manual upload, or Home Assistant; from 16.0.2 on, the button works. See [update or reflash the MLED-1](reflash.md). |
| A manual upload is refused | The MLED-1 only accepts files built for it, named like `WLED_16.0.2_Apollo_MLED-1.bin`. Download the file from the [MLED-1 releases](https://github.com/ApolloAutomation/MLED-1/releases). |
| An update says **Client is not on local subnet** | The MLED-1 only accepts updates from its own network by default, and Home Assistant or your computer is on a different subnet or VLAN. Untick **Only allow update from same network/WiFi** under **Config → Security & Updates**, click **Save**, and update again. See [update or reflash the MLED-1](reflash.md#know-when-an-update-is-out). |
| The installer can't find a serial port | Use a USB cable that carries data, not only power, and close any other browser tab or app that's connected to the MLED-1. If it still can't connect, [start the MLED-1 in boot mode](reflash.md#if-the-installer-cant-connect). |

Still stuck? Reach out on [Discord](https://link.apolloautomation.com/discord) or at support@apolloautomation.com so we can help.
