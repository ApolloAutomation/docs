---
title: Wi-Fi (Apollo Automation Pulse)
description: "The networks the panel joins, the up to five it remembers, its setup hotspot, what it does when Wi-Fi drops, and its .local address."
---
# Wi-Fi (Apollo Automation Pulse)

The panel needs Wi-Fi to read scores from ESPN. Once it's on your network, it needs nothing else running.

## Use 2.4 GHz

The panel only joins 2.4 GHz networks. Most routers and mesh systems use one name for both 2.4 and 5 GHz, and that works: the panel uses the 2.4 GHz part. If your router has separate names, pick the 2.4 GHz one. If your network isn't in the setup page's list, it may be 5 GHz only (turn on 2.4 GHz in your router's settings), or the panel may be too far from the router: move it closer for setup.

Use your main network, not a guest network. A guest network can let the panel join but keep your phone from reaching it afterward, so the device page won't open.

Some bar, hotel, and dorm Wi-Fi lets the panel join and then wants you to sign in on a web page before anything else gets through. The panel can't sign in to those pages. On a network like that it covers the board with **Wi-Fi needs / sign-in / use home or / a hotspot** (on one 64x64 panel, **WI-FI NEEDS / A SIGN-IN PAGE / TO CHANGE WI-FI / SCAN OR OPEN** and the IP address) and a QR code, and the device page says **Wi-Fi needs a sign-in**. Put the panel on a home network or a phone hotspot instead. [Reset Wi-Fi](../buttons-and-resets/#reset-wi-fi) puts it back into setup so you can. Scan the QR code from a phone on the same Wi-Fi: it opens the panel's device page by its IP address, where **Reset Wi-Fi** in the Device card does that. Some of these networks keep devices from reaching each other, and then the page won't open. Hold the boot button on the controller until the screen says **Release to / reset Wi-Fi**, about 10 seconds, then let go. See [Reset Wi-Fi](../buttons-and-resets/#reset-wi-fi). The message goes away by itself once scores come through.

![Wi-Fi needs a sign-in](/assets/m1-pulse-wifi-sign-in-128x64.webp)

*The sign-in message with its QR code, 128x64. Drawn by the panel's software.*

## Saved networks

The panel remembers up to five Wi-Fi networks, like your home, a phone hotspot, and a friend's house. At start-up it joins whichever saved network it can see, trying the last one that worked first. Set it up on a phone hotspot for a tailgate and it still knows your home network when you get back.

The Device card on the device page lists the saved networks under **Wi-Fi networks**, in the order the panel tries them, with **Connected** beside the one it's on, or **Tried first** beside the top one. **Forget** takes a network off the list. If the panel is on that network now, it stays connected until that connection drops or the panel restarts, and after that it doesn't join that network again, unless it was the only one on the list (see below).

![Saved Wi-Fi networks](/assets/m1-pulse-page-wifi-networks.png)

*Wi-Fi networks in the Device card on the device page.*

When the list is full, adding a sixth network drops the one at the bottom. The panel always keeps one network to join, so forgetting the last one doesn't take it off Wi-Fi: the panel keeps joining that network and puts it back on the list the next time it connects. Only [Factory reset](../buttons-and-resets/#factory-reset) clears them all.

[Reset Wi-Fi](../buttons-and-resets/#reset-wi-fi) keeps the saved networks. The panel restarts into setup for 15 minutes so you can add a network, and takes a 5 second turn saying **Unplug it to / rejoin / saved Wi-Fi** after every 13 seconds of the setup steps. Unplug it and plug it back in, or let the 15 minutes run out, and it goes back to the saved networks. If you're still connected to its hotspot when the time is up, it waits a little longer.

## Adding a network

Every network you set the panel up on is added to the top of the list. There are three ways:

- **The panel's hotspot.** Off Wi-Fi, the panel starts its own Wi-Fi network named **Apollo Pulse** and six letters and numbers, like **Apollo Pulse 2f6a70**. The full name is Apollo Automation Pulse. The panel, its hotspot, and the device page's browser tab shorten it to Apollo Pulse. Once the hotspot is up, the screen shows two steps: **1 Join Wi-Fi / Apollo Pulse 2f6a70**, then **2 Open 192.168.4.1 / or scan the code**, with a QR code that opens the setup page. Join the hotspot from your phone's or laptop's Wi-Fi list; the setup page usually opens by itself, or scan the code, or open `192.168.4.1`. Pick your Wi-Fi network, enter the password, and save. While it joins, the panel says **JOINING** and the network's name. If it isn't on after about 30 seconds, it says **Can't join** over the same two steps, and it keeps trying that network: join the hotspot again and give it the network again if the password was wrong.
- **The installer.** Right after you install the firmware from your browser, the installer offers to put the panel on your Wi-Fi. Enter your network name and password there. The panel says **JOINING** and, if it isn't on after about 30 seconds, **Can't join**, the same way. See [Connect your panel to Wi-Fi](../../get-started/connect-to-wifi/#put-it-on-wi-fi-from-the-installer).
- **Bluetooth, from Home Assistant.** While the panel shows its setup steps, or about 30 seconds after it loses Wi-Fi, Home Assistant's Improv via BLE integration finds it nearby and asks for the network and password. The panel says **JOINING** and the network's name while it joins. With three or four panels, Bluetooth setup is off, so use the hotspot.

<div class="grid" markdown>

<figure markdown="span">
![Setup screen: join the hotspot, then open 192.168.4.1](/assets/m1-pulse-setup-qr-128x64.webp)
<figcaption>Setup</figcaption>
</figure>

<figure markdown="span">
![Joining the home Wi-Fi](/assets/m1-pulse-joining-128x64.webp)
<figcaption>Joining</figcaption>
</figure>

<figure markdown="span">
![Can't join the Wi-Fi, with the setup steps](/assets/m1-pulse-cant-join-128x64.webp)
<figcaption>Can't join</figcaption>
</figure>

</div>

*The setup screens, 128x64.*

The six characters are the same as in the panel's address, so you can tell two panels in one house apart. See [Connect your panel to Wi-Fi](../../get-started/connect-to-wifi/).

Taking the panel somewhere new? When it can't find any saved network, it says **Wi-Fi lost** and, about 90 seconds after you plug it in, brings up its hotspot, as below, so you can give it the new network there. To put it into setup straight away, use [Reset Wi-Fi](../buttons-and-resets/#reset-wi-fi).

## When Wi-Fi drops

A short drop, like a mesh system moving the panel to another access point, doesn't show. After 10 seconds without Wi-Fi the panel covers the board with **Wi-Fi / lost / reconnecting**, with no code, so a stale score isn't left up. It keeps trying its saved networks the whole time.

![Wi-Fi lost, reconnecting](/assets/m1-pulse-wifi-lost-128x64.webp)

*Wi-Fi lost, reconnecting, 128x64.*

- About 3 minutes after the Wi-Fi went away, after one restart along the way, the panel's **Apollo Pulse** hotspot comes up, and the screen shows the setup steps under **Wi-Fi lost** (**WI-FI LOST** on one 64x64 panel). Join the hotspot from your phone's Wi-Fi list, then give the panel the new network or password on the page that opens, or at `192.168.4.1`. A changed router password is the common case.
- After a minute without its network, a panel that was on it earlier restarts itself once, to recover. It waits while Home Assistant is setting it up over Bluetooth.

![Wi-Fi lost, with the setup steps](/assets/m1-pulse-wifi-lost-fix-128x64.webp)

*Wi-Fi lost with the setup steps, 128x64.*

When the network comes back, the panel rejoins and the board comes back by itself.

To see how often it happens, look under **Diagnostics** in the Device card on the device page. Under **Signal** the page draws the last day of Wi-Fi signal, says when the signal is weak, and counts the **Wi-Fi drops** of the last day with the cause of the last one. See [Diagnostics](../device-page/#diagnostics).

## The panel's address

The panel's device page is at its IP address, a number your router gives it, like `192.168.1.50`. The panel shows it each time it starts lit, with a QR code that opens it, and again when you hold the boot button for about 2 seconds, which also turns a dark panel on. The device page shows it in the Device card under **Address**.

Every panel also has a name on your network that opens the same page, like `http://gameday-2f6a70.local` (with your panel's own six characters). Type the `http://` in front too: without it, many phone browsers run a search instead. The name never changes and is different on every panel, so two panels in one house never get mixed up. Some phones can't open `.local` addresses: use the IP address there. The device page shows the name under **Name**, and four panels in a row or two rows of two show it under the IP address.

<div class="grid" markdown>

<figure markdown="span">
![The panel's address across four panels](/assets/m1-pulse-connected-256x64.webp)
<figcaption>After a restart, 256x64</figcaption>
</figure>

<figure markdown="span">
![The address shown while the button is pressed](/assets/m1-pulse-button-address-128x64.webp)
<figcaption>While you hold the boot button, 128x64</figcaption>
</figure>

</div>

*The address on the panel.*

To find the IP address:

- **The panel** shows it, with a QR code that opens it, for about 15 seconds every time it starts, or until you pick a team on a new panel. It follows **Show the address when the panel starts** in the Setup card on the device page. See [What the panel shows once it's online](../../get-started/connect-to-wifi/#what-the-panel-shows-once-its-online).
- **The boot button**: hold it for about 2 seconds and the panel shows its IP address and the code for 20 seconds.
- **The ticker** starts with the IP address and the `.local` name for 30 seconds after the panel starts, like **Open 192.168.1.50 | gameday-2f6a70.local**, once the address goes, or straight away when a game is live. Until you pick a team, it also says **Pick a team at** and the IP address.
- **The device page** shows it in the Device card under **Address**, with the `.local` name under **Name**.
- **Home Assistant**: **Visit** on the panel's device page in Home Assistant opens the panel's own device page, and the panel's **IP** entity shows the address. Your router's list of connected devices shows the address too, with the panel listed by its name, like `gameday-2f6a70`.

![To set it up, open the panel's address or scan the code](/assets/m1-pulse-device-page-qr-128x64.webp)

*The address and its QR code on a new panel, 128x64.*

### The address can change

Most routers hand out addresses that can change, usually after a power cut or a router restart, so a bookmark to `http://192.168.1.50` can stop working one day. The panel shows its current address each time it starts lit and whenever you hold its button for about 2 seconds, so you can always read the new one. If you turned off **Show the address when the panel starts**, the panel still shows its address once after a restart when it has changed.

A panel you turned off with **Panel on** stays dark when it restarts, so it shows no address then. A changed address waits and shows the next time the panel starts lit. To see it now, hold the button for about 2 seconds, which turns the panel on.

To keep the address the same, reserve it for the panel in your router's settings. Routers call this an address reservation, a DHCP reservation, or a fixed IP; look for the panel listed by its name, like `gameday-2f6a70`. The `.local` name never changes, on phones and computers that can open it.

The panel treats your home network as trusted. Anyone on your Wi-Fi can open its device page and change its settings, and it isn't designed to be reached from the internet, so don't forward a port to it.
