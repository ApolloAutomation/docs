---
title: Connect your panel to Wi-Fi (Apollo Automation Pulse)
description: "Put the panel on your Wi-Fi from the installer, from its own hotspot with an iPhone or Android phone, or from Home Assistant over Bluetooth, then open its device page."
---
# Connect your panel to Wi-Fi (Apollo Automation Pulse)

Once Apollo Automation Pulse is on the panel, it needs your Wi-Fi to get the scores. There are three ways to put it on. Try them in this order. You need your Wi-Fi name and password, and a phone or computer with a web browser. It takes a few minutes.

!!! note "Still seeing WLED?"

    A new Apollo M-1 comes with WLED. Install Apollo Automation Pulse on it first: see [Install Apollo Automation Pulse on your M-1](../install/).

## Use 2.4 GHz Wi-Fi

The panel only joins 2.4 GHz networks. Most routers and mesh systems use one name for both 2.4 and 5 GHz, and that works: the panel uses the 2.4 GHz part. If your router has separate names for 2.4 GHz and 5 GHz, pick the 2.4 GHz one. If your network isn't in the list, it may be 5 GHz only (turn on 2.4 GHz in your router's settings), or the panel may be too far from the router: move it closer for setup.

Use your main network, not a guest network. A guest network can let the panel join but keep your phone from reaching it afterward.

Type the password carefully: capital letters count. With a wrong password the panel says **Can't join** after about 30 seconds, and you can give it the network again.

Some bar, hotel, and dorm Wi-Fi lets the panel join and then wants a sign-in on a web page before anything else gets through. The panel can't sign in to those pages. On a network like that it says **Wi-Fi needs / sign-in / use home or / a hotspot** (on one 64x64 panel, **WI-FI NEEDS / A SIGN-IN PAGE / TO CHANGE WI-FI / SCAN OR OPEN** and its IP address), with a QR code that opens the panel's device page by its IP address. Set it up on a home network or a phone hotspot instead. [Reset Wi-Fi](../../using/buttons-and-resets/#reset-wi-fi) puts it back into setup so you can: scan the QR code from a phone on the same Wi-Fi and tap **Reset Wi-Fi** in the Device card. Some of these networks keep devices from reaching each other, and then the page won't open; hold the button on the controller and let go between 10 and 20 seconds to reset Wi-Fi instead. The message goes away by itself once scores come through.

![Wi-Fi needs a sign-in](/assets/m1-pulse-wifi-sign-in-128x64.webp)

*Wi-Fi needs a sign-in, 128x64. Drawn by the panel's software.*

## Put it on Wi-Fi from the installer

If you installed the firmware from your browser, the installer offers to put the panel on your Wi-Fi as soon as the install finishes.

1. At **Installation complete!**, click **Next**.
2. Under **Configure Wi-Fi**, pick your network under **Network** and type its **Password**.
3. Click **Connect**. The panel says **JOINING** and your network's name.
4. When the installer says **Device connected to the network!**, click **Visit Device**. The panel's device page opens in a new tab. Bookmark it, then [pick your team](../pick-your-team/).

Closed the installer, or it never asked for Wi-Fi? That's fine. Power the panel as usual and use its hotspot, below. The step-by-step install is in [Install Apollo Automation Pulse on your M-1](../install/).

## Use the panel's hotspot

When it starts, the panel shows its start-up screen: black, with **APOLLO PULSE** in light blue and Apollo, the Apollo Automation dog, beside the words, and **Starting** under them. The full name is Apollo Automation Pulse; the panel, its hotspot, and the device page's browser tab shorten it to Apollo Pulse. On a single 64x64 panel, Apollo and the words take turns, about 4 seconds each.

<div class="grid" markdown>

<figure markdown="span">
![Start-up on one 64x64 panel](/assets/m1-pulse-startup-64x64.gif)
<figcaption>Start-up on one panel, 64x64</figcaption>
</figure>

<figure markdown="span">
![Start-up screen with Apollo and the progress bar](/assets/m1-pulse-startup-128x64.webp)
<figcaption>Start-up, 128x64</figcaption>
</figure>

</div>

*The start-up screen, with Apollo and the bar. Drawn by the panel's software.*

A panel that isn't on Wi-Fi yet then starts its own Wi-Fi hotspot, named **Apollo Pulse** plus six letters and numbers, like `Apollo Pulse 2f6a70`. The hotspot has no password. Your phone may say it isn't secure or has no internet. That's expected, and it only runs while the panel is being set up. Two panels in one house each get their own name. In the moment before the hotspot is up, it says **SETUP / Starting / hotspot**. Then it shows two numbered steps and a small QR code:

1. **Join Wi-Fi Apollo Pulse 2f6a70**: join the panel's hotspot, with your panel's own six characters, from your phone's Wi-Fi list.
2. **Open 192.168.4.1, or scan the code**: the panel's setup page. It usually opens by itself once you've joined; if not, scan the code with your phone's camera or type `192.168.4.1` into a browser.

On a single 64x64 panel it's one card in small capital letters, **1 JOIN WI-FI / APOLLO PULSE / 2F6A70 / 2 SCAN OR OPEN / 192.168.4.1**, with the code at the bottom. Only after **Reset Wi-Fi** does it take turns, with **Unplug it to / rejoin / saved Wi-Fi**.

<div class="grid" markdown>

<figure markdown="span">
![Setup card on one 64x64 panel](/assets/m1-pulse-setup-64x64.webp)
<figcaption>Setup on one panel, 64x64</figcaption>
</figure>

<figure markdown="span">
![Setup starting the hotspot](/assets/m1-pulse-setup-starting-128x64.webp)
<figcaption>Starting the hotspot, 128x64</figcaption>
</figure>

<figure markdown="span">
![Setup screen: join the hotspot, then open 192.168.4.1](/assets/m1-pulse-setup-qr-128x64.webp)
<figcaption>The setup steps, 128x64</figcaption>
</figure>

</div>

*The setup screens. Your panel shows its own six characters in place of 2f6a70.*

The code only opens the setup page; it doesn't join the hotspot for you. Join the hotspot first, from your phone's Wi-Fi list. Your phone's camera and browser are all you need, with nothing to install.

### On an iPhone

1. Open **Settings → Wi-Fi** and tap the network named **Apollo Pulse** and your panel's six characters.
2. A setup page opens by itself. If it doesn't, go back to the panel and point the **Camera** at its QR code, then tap the banner. Or open Safari and type `192.168.4.1` in the address bar.
3. Tap your Wi-Fi network in the list. Its name fills the **SSID** box. Type its password under **Password** and tap **Save**. A network that isn't listed can be typed into **SSID** by hand. Leave the **OTA Update** part at the bottom alone.
4. The panel says **JOINING** and your network's name. Once it's on, its hotspot switches off and the setup page closes by itself. If it stays open, close it.
5. Check that your iPhone is back on your home Wi-Fi in **Settings → Wi-Fi**. The panel now shows its own IP address, like `192.168.1.50`, and a new QR code: scan the code, or type the address into Safari, to open the device page. Missed it? Hold the button on the controller for about 2 seconds and let go to see it again. Until you pick a team it also comes back for 13 seconds every 3 minutes, and the ticker shows the address after **Pick a team at**.

### On an Android phone

1. Open your Wi-Fi settings and tap the network named **Apollo Pulse** and your panel's six characters.
2. A setup page opens, or a notification asks you to sign in to the network: tap it. No page? Scan the QR code on the panel with your camera, or with the QR scanner in your quick settings, and tap the link. Or open your browser and type `192.168.4.1` in the address bar.
3. If the phone says the network has no internet, choose to stay connected. If the page still won't load, turn off mobile data for a minute while you set the panel up, then open `192.168.4.1` again. Turn mobile data back on afterward.
4. Tap your Wi-Fi network in the list. Its name fills the **SSID** box. Type its password under **Password** and tap **Save**. A network that isn't listed can be typed into **SSID** by hand. Leave the **OTA Update** part at the bottom alone.
5. The panel says **JOINING** and your network's name. Once it's on, its hotspot switches off.
6. Check that your phone is back on your home Wi-Fi, not mobile data. The panel now shows its own IP address, like `192.168.1.50`, and a new QR code: scan the code, or type the address into your browser, to open the device page. Missed it? Hold the button on the controller for about 2 seconds and let go to see it again. Until you pick a team it also comes back for 13 seconds every 3 minutes, and the ticker shows the address after **Pick a team at**.

### On a laptop

Join the network named **Apollo Pulse** and your panel's six characters from your Wi-Fi list. The setup page opens, or open `192.168.4.1` in a browser. Click your network in the list so its name fills the **SSID** box, type its password under **Password**, and click **Save**. A network that isn't listed can be typed into **SSID** by hand. Leave the **OTA Update** part at the bottom alone. Then rejoin your home Wi-Fi and type the IP address the panel shows into your browser.

While your phone or laptop is on the panel's hotspot, `192.168.4.1` shows the setup page, and so does the check for internet a phone makes as it joins, which is what makes the page open by itself. Open `192.168.4.1` rather than a site you know: most sites start with `https://`, and those show an error on the hotspot instead of the setup page. Still stuck? See [The setup page doesn't open](../../help/troubleshooting/#the-setup-page-doesnt-open) and [My phone won't join the panel's hotspot](../../help/troubleshooting/#my-phone-wont-join-the-panels-hotspot-or-the-qr-code-does-nothing).

While it joins, the panel says **JOINING** and the name of the network you picked. If it says **Can't join** after about 30 seconds, check the password, join the hotspot again, and give it the network once more. Once the hotspot is back, the panel shows the setup steps under **Can't join**.

<div class="grid" markdown>

<figure markdown="span">
![Joining the home Wi-Fi](/assets/m1-pulse-joining-128x64.webp)
<figcaption>Joining, 128x64</figcaption>
</figure>

<figure markdown="span">
![Can't join the Wi-Fi, with the setup steps](/assets/m1-pulse-cant-join-128x64.webp)
<figcaption>Can't join, 128x64</figcaption>
</figure>

</div>

*JOINING while it joins, then Can't join if it doesn't get on.*

## Or set it up from Home Assistant over Bluetooth

If you run Home Assistant and it has Bluetooth, built in or through a Bluetooth proxy near the panel, it can put the panel on your Wi-Fi with no hotspot to join.

1. While the panel shows its setup steps, open **Settings → Devices & services** in Home Assistant.

    [![Open your Home Assistant instance and show your integrations.](https://my.home-assistant.io/badges/integrations.svg)](https://my.home-assistant.io/redirect/integrations/)

2. Under **Discovered**, **Improv via BLE** lists the panel. Click **Add** (or **Configure**).
3. Type your Wi-Fi network's name exactly as it appears, and its password, and submit.
4. The panel says **JOINING** and the network's name. Once it's on, Home Assistant finds it as a new **ESPHome** device, which you can add. See [Home Assistant](../../using/home-assistant/).

Bluetooth setup is there while the panel shows its setup steps, and about 30 seconds after it loses its Wi-Fi. With three or four panels it's off, so use the installer or the hotspot. See [Adding a network](../../using/wifi/#adding-a-network).

## Open the device page

Once the panel is on your Wi-Fi, its own web page, the device page, holds every setting. Your phone or computer has to be on the same Wi-Fi. Any of these opens it:

- **The QR code on the panel.** Every time it starts, the panel shows its IP address and a QR code that opens the device page at that address. Point your phone's camera at it and tap the link.
- **The IP address the panel shows.** Type it into a browser, like `192.168.1.50`. Until you pick a team, the ticker says **Pick a team at** and the address.
- **The panel's name.** Type `http://` and the panel's name, like `http://gameday-2f6a70.local`, with your panel's six characters. The device page's Device card shows it under **Name**, and four panels in a row or two rows of two show it under the IP address. Type the `http://` too: without it, many phone browsers run a search instead. Some phones can't open `.local` names at all; use the IP address there.
- **Home Assistant.** Once the panel is added, **Visit** on its device page in Home Assistant opens the panel's device page.
- **The installer.** Right after the install, **Visit Device** opens it.

Lost the address? Hold the button on the controller for about 2 seconds and let go. The panel shows its IP address and the QR code for 20 seconds. More on the button in [Buttons and resets](../../using/buttons-and-resets/). Your router can give the panel a new address now and then; see [The address can change](../../using/wifi/#the-address-can-change).

![The address shown while the button is pressed](/assets/m1-pulse-button-address-128x64.webp)

*The address after holding the button, 128x64.*

Then [pick your team](../pick-your-team/).

If you run Home Assistant, it finds the panel as a new ESPHome device, and picking a team or a mode there sets the panel up too. Home Assistant lists it as **Apollo Automation Pulse** and its six characters, like `Apollo Automation Pulse 2f6a70`, so look for that name. You can rename it in Home Assistant. See [Home Assistant](../../using/home-assistant/).

!!! note "Bigger than one 64x64 panel?"

    An Apollo M-1 starts set up for one 64x64 panel. On a 128x64 panel, or two to four panels, the setup screen shows twice side by side, or on only part of the board, until you change it. That's expected, and either code works. Once you're on the device page, open the **Setup** card, find **Matrix**, and click the picture that matches your panels. The panel restarts with that layout. See [Panel sizes](../../using/panel-sizes/).

## What the panel shows once it's online

Right after it joins your Wi-Fi, and after every restart, the panel shows its own address: **To control it, open** and its IP address, like `192.168.1.50`, then **or scan the code**, with a QR code that opens the same address. A new panel says **To set it up, open**. On the 128x64 panel the code sits at the left edge, with **APOLLO PULSE** and the words beside it. Once the panel is on Wi-Fi and not busy, a thin orange line under the name stands in for the green bar. On a single 64x64 panel it's one card, **APOLLO PULSE / TO CONTROL IT, / SCAN OR OPEN** and the IP address, with the code at the bottom.

<div class="grid" markdown>

<figure markdown="span">
![To set it up, open the panel's address or scan the code](/assets/m1-pulse-device-page-qr-128x64.webp)
<figcaption>A new panel's address, 128x64</figcaption>
</figure>

<figure markdown="span">
![The panel's address on one 64x64 panel](/assets/m1-pulse-connected-64x64.webp)
<figcaption>The address on one panel, 64x64</figcaption>
</figure>

</div>

*Scan the code on your panel, not these samples.*

On four panels in a row, or two rows of two, the panel's name shows under the IP address too, like **or gameday-2f6a70.local**. Type it into a browser with `http://` in front. The six characters are the same ones in the hotspot's name.

![The panel's address across four panels](/assets/m1-pulse-connected-256x64.webp)

*The address and the name, 256x64.*

![The device page on a phone](/assets/m1-pulse-page-home-phone.png){ .phone-media }

*The device page on a phone. Team logos are left out here.*

A new panel keeps its address up for 45 seconds, or until you pick a team. Missed it while your phone switched networks? Until you pick a team, it comes back over the board for 13 seconds every 3 minutes. A panel that already has a team shows it for about 15 seconds every time it starts. Then it says **Looking up scores** while the first scoreboard loads, for up to 10 seconds. If a game is live when a panel that already has a team joins Wi-Fi, the scoreboard comes up as soon as it's ready instead.

![Looking up scores](/assets/m1-pulse-looking-up-scores-128x64.webp)

*Looking up scores, 128x64.*

Once the address goes, or straight away over a live game, the ticker starts with the panel's IP address and `.local` name for 30 seconds, like **Open 192.168.1.50 | gameday-2f6a70.local**. Both open the device page from a phone or computer on the same Wi-Fi; use the IP address if your phone won't open the `.local` one.

Your router hands out the IP address, and it can change. The panel shows the one it has each time it starts lit, or when you hold its button for about 2 seconds. See [The address can change](../../using/wifi/#the-address-can-change).

!!! tip

    To skip the address when the panel starts, turn off **Show the address when the panel starts** in the Setup card on the device page. A panel that has a team then goes straight to the scoreboard, and the ticker doesn't start with the address, except once after its address has changed. A new panel still shows it, so you can pick a team.

## New router or Wi-Fi password

When the panel loses its Wi-Fi for more than about 10 seconds, it covers the score and says **Wi-Fi / lost / reconnecting**, with no QR code, while it tries to get back on. A shorter drop, like a mesh system moving the panel to another access point, never covers the score. If the router was only down, there's nothing to do: the panel rejoins by itself once it's back.

![Wi-Fi lost, reconnecting](/assets/m1-pulse-wifi-lost-128x64.webp)

*Wi-Fi lost, 128x64.*

For a new router or password, use the panel's **Apollo Pulse** hotspot. It comes up about 3 minutes after the panel loses Wi-Fi, after one restart along the way. Then the panel shows the setup steps under **Wi-Fi lost** (**WI-FI LOST** on one 64x64 panel): join `Apollo Pulse 2f6a70` from your phone's Wi-Fi list, as above, then give the panel the new network or password on the page that opens, or at `192.168.4.1`.

![Wi-Fi lost, with the setup steps](/assets/m1-pulse-wifi-lost-fix-128x64.webp)

*Wi-Fi lost, with the setup steps, 128x64.*

A panel that can't get back on its Wi-Fi restarts itself once, a minute into the outage. It waits while Home Assistant is setting it up over Bluetooth.

After **Reset Wi-Fi** or **Factory reset** on the device page, the page's message tells you to join the panel's `Apollo Pulse 2f6a70` Wi-Fi, with your panel's six characters.

## The panel remembers up to five networks

Every network you set up is added to a list of up to five. Set the panel up on a phone hotspot for a tailgate, and it still knows your home network when it gets back. When it starts, it joins whichever saved network it can see, trying the last one that worked first.

The Device card on the device page lists the saved networks under **Wi-Fi networks**. **Connected** marks the one in use, and **Tried first** marks the one it tries first. **Forget** takes a network off the list.

![Saved Wi-Fi networks](/assets/m1-pulse-page-wifi-networks.png)

*Saved Wi-Fi networks in the Device card.*

[Reset Wi-Fi](../../using/buttons-and-resets/#reset-wi-fi) keeps the saved networks. The panel restarts into setup for 15 minutes so you can give it a new network. While it's in setup, the panel takes a 5 second turn saying **Unplug it to / rejoin / saved Wi-Fi** after every 13 seconds of the setup steps. If you unplug it and plug it back in, or the 15 minutes run out, it goes back to the networks it already knows. Only [Factory reset](../../using/buttons-and-resets/#factory-reset) clears the list, along with everything else. See [Wi-Fi](../../using/wifi/) for more.

![Unplug it to rejoin saved Wi-Fi](/assets/m1-pulse-unplug-rejoin-128x64.webp)

*In setup after Reset Wi-Fi, 128x64.*

!!! success "Next step: pick your team"

    With the panel on your Wi-Fi, choose the team it follows on its device page, from any phone or computer on the same network.

    [Pick your team](../pick-your-team/){ .md-button .md-button--primary }
