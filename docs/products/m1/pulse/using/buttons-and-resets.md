---
title: The boot button and resets (Apollo Automation Pulse)
description: "What a press or a hold of the controller's button does, and what Reset Wi-Fi and Factory reset keep and clear."
---
# The boot button and resets (Apollo Automation Pulse)

The controller's boot button (on an Apollo M-1, the left button) is the one this page is about. A quick press turns the panel on or off. Holding it shows the panel's address, resets its Wi-Fi, or erases everything, so you can get back in without the device page.

## Presses and holds

Nothing resets while you hold the button. The screen says what letting go will do, and letting go does it. Hold it and watch the screen:

| Hold | The screen says | Let go then and |
| --- | --- | --- |
| About 2 seconds | **To control it, open**, the panel's IP address, and **or scan the code**, with a QR code that opens the device page, when it's on Wi-Fi (on one 64x64 panel, **TO CONTROL IT, / SCAN OR OPEN** and the IP address). A panel with no team yet says **To set it up, open** (**TO SET IT UP,** on one 64x64 panel). | nothing is reset. The address stays up for 20 seconds, then the panel goes back to the board. |
| 5 to 10 seconds | **Keep holding / Wi-Fi reset / in 5s**, counting down, with a bar filling | nothing is reset. |
| 10 to 20 seconds | **Release to / reset Wi-Fi / Hold 10s to / erase all**, counting down | the panel says **Wi-Fi reset / restarting** and resets Wi-Fi. See [Reset Wi-Fi](#reset-wi-fi). |
| 20 to 30 seconds | **Release to / erase all / Hold 10s to / cancel**, counting down | the panel says **Erasing all / restarting** and does a factory reset. See [Factory reset](#factory-reset). |
| Past 30 seconds | **Release to / cancel** | nothing is reset. |

![The address shown while the button is pressed](/assets/m1-pulse-button-address-128x64.webp)

*The address after a short hold, 128x64. Drawn by the panel's software.*

Holding the button on a panel that is off turns it on, so you can see the countdown.

The address hold is the quickest way to find the panel again, and to read its new address if your router changed it. See [The address can change](../wifi/#the-address-can-change).

## Reset Wi-Fi

Reset Wi-Fi is for a new router, a new Wi-Fi password, or moving the panel to another network. Start it by letting go of the button between 10 and 20 seconds, or with **Reset Wi-Fi** in the Device card on the device page. The page asks you to confirm first.

The panel keeps the Wi-Fi networks it has saved and restarts into setup for 15 minutes. It starts its own hotspot and shows the setup steps: **1 Join Wi-Fi / Apollo Pulse 2f6a70 / 2 Open 192.168.4.1 / or scan the code**. Join the hotspot from your phone's Wi-Fi list and pick the new network on the page that opens; see [Connect your panel to Wi-Fi](../../get-started/connect-to-wifi/). The new network goes to the top of the saved list.

![Setup screen: join the hotspot, then open 192.168.4.1](/assets/m1-pulse-setup-qr-128x64.webp)

*The setup steps, 128x64.*

The setup screen also takes a 5 second turn, after every 13 seconds of the steps, saying **Unplug it to / rejoin / saved Wi-Fi**. Unplug the panel and plug it back in, and it goes back to the networks it already knows. It does that by itself after the 15 minutes too, or up to 10 minutes later if you're still on its hotspot.

![Unplug it to rejoin saved Wi-Fi](/assets/m1-pulse-unplug-rejoin-128x64.webp)

*The setup screen's turn to say Unplug it to rejoin saved Wi-Fi, 128x64.*

Your team, favorites, and every other setting stay as they were. To clear the saved networks, use [Factory reset](#factory-reset). To drop one network, use **Forget** on the device page; see [Wi-Fi](../wifi/#saved-networks).

## Factory reset

Factory reset erases everything: the saved Wi-Fi networks, your team, your favorites, and every setting, including a paired WizMote and the panel layout. The panel restarts into setup the way it came out of the box, with the layout its firmware starts on. Do this before you sell or give the panel away.

Start it from **Factory reset** in the Device card on the device page. The page asks you to confirm first.

Without the device page, hold the boot button until the screen says **Release to / erase all**, at 20 seconds, then let go. The panel says **Erasing all / restarting**. If you change your mind, keep holding past 30 seconds, until it says **Release to / cancel**, then let go.

## What each reset keeps

| | Reset Wi-Fi | Factory reset |
| --- | --- | --- |
| Saved Wi-Fi networks | Kept | Cleared |
| Team, mode, and favorites | Kept | Cleared |
| Settings (ticker, brightness, timezone, and the rest) | Kept | Cleared |
| WizMote pairing | Kept | Cleared |
| Panel layout | Kept | Back to the firmware's starting layout |
| Firmware version | Kept | Kept |

If the panel won't start at all, a reset can't help. See [Troubleshooting](../../help/troubleshooting/).
