---
title: Troubleshooting (Apollo Automation Pulse)
description: "Fixes for the common Apollo Automation Pulse problems, each starting from what you see on the panel or the device page."
---
# Troubleshooting (Apollo Automation Pulse)

Find what you're seeing, then try the fix. Each entry ends with why it happens, in case the fix doesn't take.

## The installer can't find the controller

You clicked **Connect & Install** and the browser's list of ports is empty, or the Apollo M-1 isn't in it.

1. Use Chrome or Edge on a computer. Safari, Firefox, and phones can't install over USB.
2. Try another USB-C cable. Many charging cables carry power only.
3. Plug straight into the computer, not a hub, dock, or monitor.
4. Close any other tab with an installer open, then try again.
5. On Linux, add your user to the `dialout` group with `sudo usermod -a -G dialout $USER`, then log out and back in.
6. Still nothing? Start the controller in [boot mode](../../../troubleshooting/m1-boot-mode/): unplug the USB cable from the controller, hold the boot button on the controller (on the M-1, the left button), plug the cable back in while you hold it, then let go. Click **Connect & Install** again.

After a boot-mode install, the controller may not restart by itself. Unplug the cable and plug it back in, into the computer or the panel's own power supply, and it starts. See [Troubleshooting the install](../../get-started/install/#troubleshooting-the-install).

**Why:** a charge-only cable never shows the computer a port. A controller that's busy running its firmware doesn't always answer the installer until it starts in boot mode.

## The install fails or stops

The installer says **Failed to initialize**, sits at **Preparing installation**, or ends with **Installation failed**.

1. Close the installer's window, unplug the controller, and plug it back in.
2. Start it in boot mode, as in [The installer can't find the controller](#the-installer-cant-find-the-controller), and install again.
3. Keep the installer's tab in front while it works.

A failed install doesn't harm the controller. Run it again until it says **Installation complete!**

**Why:** the installer talks to the controller's chip directly over USB, and a busy controller, a loose cable, or a tab in the background can break that conversation part way.

## No Wi-Fi step after installing

The install finished, but the installer never asked for your Wi-Fi.

1. Close the installer.
2. If the panel doesn't restart by itself, unplug the cable and plug it back in, into the computer or the panel's own power supply. The panel shows the setup steps and a QR code.
3. Put it on Wi-Fi from its hotspot. See [Use the panel's hotspot](../../get-started/connect-to-wifi/#use-the-panels-hotspot).

**Why:** the installer only offers Wi-Fi when the new firmware answers it in time after the install, which often doesn't happen after a boot-mode install. The panel's own hotspot does the same job.

## My phone won't join the panel's hotspot, or the QR code does nothing

- Join the hotspot first, from your phone's Wi-Fi settings: the network named **Apollo Pulse** and your panel's six characters, the name the panel shows in step 1. The hotspot has no password. Your phone may say it isn't secure or has no internet. That's expected, and it only runs while the panel is being set up. The QR code doesn't join it for you.
- Then scan the code, or open `192.168.4.1` in your browser, if the setup page didn't open by itself. On an iPhone, tap the banner the Camera shows when it reads the code. On Android, use the camera or the QR scanner in your quick settings.
- Don't see the network? The hotspot only runs while the panel is off your Wi-Fi and shows the setup steps, on their own or under **Wi-Fi lost** or **Can't join**. If it says **Wi-Fi / lost / reconnecting**, wait: the hotspot comes up by itself about 90 seconds after you plug the panel in, or about 3 minutes after it lost its Wi-Fi. To start it straight away, use [Reset Wi-Fi](../../using/buttons-and-resets/#reset-wi-fi).

Joined, but no page opened? See [The setup page doesn't open](#the-setup-page-doesnt-open).

**Why:** the code opens `192.168.4.1`, the setup page, which only answers once your phone is on the panel's hotspot.

## The device page won't open

Point your phone's camera at the QR code the panel shows each time it starts lit. It opens the device page by IP address, which works on phones that won't open `.local` names. Your phone has to be on the same Wi-Fi network as the panel. Or type its IP address into a browser, like `192.168.1.50`, or its name with `http://` in front, like `http://gameday-2f6a70.local`. If you don't have either, hold the button on the controller for about 2 seconds and the panel shows its address and the code for 20 seconds.

![The address shown while the button is pressed](/assets/m1-pulse-button-address-128x64.webp)

*The address after holding the button, 128x64. Drawn by the panel's software.*

A bookmark that worked before and doesn't now? Your router may have given the panel a new address. Hold the button to see the current one, and see [The address can change](../../using/wifi/#the-address-can-change) to keep it the same.

Typed the name and got search results? Type `http://` in front of it. Still nothing? Use the IP address instead: some phones and computers can't open `.local` names at all.

A panel that shows the setup steps isn't on your Wi-Fi yet. Join its hotspot first. See [Connect your panel to Wi-Fi](../../get-started/connect-to-wifi/).

**Why:** a guest network, or a phone on mobile data, can keep the phone and the panel apart. Some phones won't open `.local` names, and the IP address works there. Routers can hand the panel a different IP address after a restart.

## The setup page doesn't open

You joined the panel's **Apollo Pulse** hotspot and no page opened.

- Look for a notification to sign in to the network and tap it. Many Android phones post one instead of opening the page.
- If your phone says the network has no internet, choose to stay connected, or to use the network as it is.
- Open `192.168.4.1` in your browser.
- Still nothing? Turn off mobile data while you set the panel up, then open `192.168.4.1` again.

`192.168.4.1` opens the setup page on every panel: a new one, one that lost its Wi-Fi, and one you gave a [Reset Wi-Fi](../../using/buttons-and-resets/#reset-wi-fi).

**Why:** a phone that joins a network checks for internet by opening a plain `http://` web address it knows. On the panel's hotspot every `http://` address is the setup page, and getting that instead of what it expected is what makes the phone offer the page. Some phones don't open it by themselves, and a phone that decides the hotspot has no internet can send your browser over mobile data, where the panel isn't. Secure `https://` sites, which is most of them, show an error on the hotspot instead of the setup page, so open `192.168.4.1` rather than a site you know.

## The panel won't join my Wi-Fi

- Pick the 2.4 GHz network. If your router has separate names for 2.4 GHz and 5 GHz, the panel can only use the 2.4 GHz one. One name for both bands works too.
- Your network isn't in the setup page's list? It may be 5 GHz only (turn on 2.4 GHz in your router's settings), or the panel may be too far from the router: move it closer for setup.
- Check the password.
- Use your main network, not a guest network.

While it joins a network from the hotspot's setup page or the installer, the panel shows **JOINING** and the network's name, so a wrong pick shows up there. After about 30 seconds without getting on, a new panel says **Can't join**, and once its hotspot is back, the setup steps under it: check the name and the password, join the hotspot again, and give them again.

![Can't join the Wi-Fi, with the setup steps](/assets/m1-pulse-cant-join-128x64.webp)

*Can't join, with the setup steps, 128x64.*

If the panel joins but then says **Wi-Fi needs / sign-in / use home or / a hotspot** (on one 64x64 panel, **WI-FI NEEDS / A SIGN-IN PAGE**), with a QR code, the network wants you to sign in on a web page, like many bar, hotel, and dorm networks. The panel can't sign in to those pages. Set it up on a home network or a phone hotspot instead: [Reset Wi-Fi](../../using/buttons-and-resets/#reset-wi-fi) puts it back into setup so you can. The QR code opens the panel's device page by IP address: from a phone on the same Wi-Fi, scan it and tap **Reset Wi-Fi** in the Device card. If the page won't open, the network keeps devices apart: hold the boot button on the controller until the screen says **Release to / reset Wi-Fi**, about 10 seconds, then let go. Once it's on the new network, you can forget the sign-in network under **Wi-Fi networks** on the device page so the panel doesn't go back to it. The message goes away by itself once scores come through.

![Wi-Fi needs a sign-in](/assets/m1-pulse-wifi-sign-in-128x64.webp)

*Wi-Fi needs a sign-in, 128x64.*

**Why:** the panel's Wi-Fi only works on 2.4 GHz. A guest network can let the panel join but keep your phone from reaching it afterward. A network with a sign-in page lets the panel join, then holds back everything else until someone signs in on that page.

## The panel says Wi-Fi lost

The panel says **Wi-Fi / lost / reconnecting** while it tries to get back on. If your router restarted or the internet dropped, wait. The panel rejoins by itself when the network comes back and the score returns.

![Wi-Fi lost, reconnecting](/assets/m1-pulse-wifi-lost-128x64.webp)

*Wi-Fi lost, 128x64.*

If you changed your router or your Wi-Fi password, wait for the panel's **Apollo Pulse** hotspot to come up, about 3 minutes after the Wi-Fi went away. The panel then shows the setup steps under **Wi-Fi lost**: join `Apollo Pulse 2f6a70`, with your panel's six characters, from your phone's Wi-Fi list, and give the panel the new network or password on the page that opens, or at `192.168.4.1`. See [New router or Wi-Fi password](../../get-started/connect-to-wifi/#new-router-or-wi-fi-password).

![Wi-Fi lost, with the setup steps](/assets/m1-pulse-wifi-lost-fix-128x64.webp)

*Wi-Fi lost, with the setup steps, 128x64.*

**Why:** the panel says so when it has been off its network for more than about 10 seconds. It restarts itself once, a minute into the outage.

## The panel says Can't reach ESPN

Check that other devices on the same network can get online. The panel keeps trying by itself and waits a little longer after each failed try. Once the internet is back, tap **Refresh scores** on the device page to try right away.

**Why:** the panel is on your Wi-Fi but can't get an answer from ESPN, where the scores come from. That's usually the internet connection, and sometimes ESPN itself.

For a minor league baseball team the panel says **Can't reach MLB** instead, since those scores come from MLB's stats service, and for an AHL or ECHL team **Can't reach HockeyTech**, since those come from HockeyTech. The same steps apply. If only one of them is out, your other teams and leagues keep updating.

## The panel says Getting ready for a long time

Check that other devices on the same network can get online. If they can, try another network, like your home Wi-Fi or a phone hotspot.

**Why:** the panel needs the time before it can read any scores. It asks a time server on the internet. Some guest, office, and school networks block time servers, and then the panel sets its clock from ESPN instead, a few seconds after it joins. So **Getting ready** that lasts means the panel can reach neither. If it says **Wi-Fi needs / sign-in / use home or / a hotspot** instead, see [The panel won't join my Wi-Fi](#the-panel-wont-join-my-wi-fi).

## Half the board is blank, or the picture shows twice

Open the device page and find **Matrix** in the Setup card (tap **Setup** if it's folded). Click the picture that matches your panel:

| Your panel | Pick |
| --- | --- |
| One 128x64 panel, or two 64x64 panels side by side | **One 128x64 panel** |
| A single 64x64 panel | **One 64x64 panel** |
| Three or four 64x64 panels side by side | **Three wide** or **Four wide** |
| Four 64x64 panels in two rows of two | **Two rows of two** |

![The Matrix pictures in the Setup card](/assets/m1-pulse-page-setup-matrix.png)

*The Matrix pictures in the Setup card.*

The page asks before it restarts the panel with the new layout. For more panels, and a two rows of two board that shows partly upside down, see [Wrong size?](../../using/panel-sizes/#wrong-size).

**Why:** the panel's layout setting doesn't match the panel, so it draws the board for a different size. A 128x64 panel set to **One 64x64 panel**, for one, draws the picture twice side by side. See [Panel sizes](../../using/panel-sizes/).

## Lines on the panel, or the wrong colors

1. Unplug the panel's power for 10 seconds and plug it back in. **Reboot** on the device page doesn't cut the power, so it won't clear this.
2. If the lines or colors come back, unplug the power and reseat the connection between the controller and the panel's input: the ribbon cable, or the controller itself where it plugs onto the panel. Push it in firmly and straight, then plug the power back in.
3. If they still come back, contact Apollo Automation support for the hardware. See [Get support](../support/).

**Why:** this is almost always the connection between the controller and the panel, not the firmware. A HUB75 panel gets its top half and its bottom half over separate data lines. When a problem starts or stops exactly at the middle row, it follows that split. Colors tell you which line: text that should be white but shows purple is missing its green, since purple is red and blue without the green.

## The panel keeps losing Wi-Fi

Open the device page and find **Signal** under Diagnostics in the Device card. It's in dBm, and the closer the number is to zero, the stronger the signal. Under it, a graph shows the signal over the last day, or since the panel last started if that's more recent, with a dashed line at -75 dBm. When the signal has been below that line for most of the last half hour, the page says **Weak signal**. Move the panel closer to the router, or the router closer to the panel.

![Diagnostics with the Signal graph](/assets/m1-pulse-page-diagnostics.png)

*Diagnostics in the Device card, with values from a sample panel.*

**Wi-Fi drops** counts how often the panel lost its network in that time, and says what caused the last drop and how long ago it was.

**Why:** a drop marked **signal lost** means the panel and the router stopped hearing each other, which is what a weak signal does. One marked **dropped by the router** means the router sent the panel away or restarted.

## I need to reset Wi-Fi

Use **Reset Wi-Fi** in the Device card on the device page, or the button on the controller if you can't reach the page. Nothing resets while you hold the button. Letting go does what the screen says:

| Hold for | The panel says | Let go and |
| --- | --- | --- |
| About 2 seconds | Its address and IP address | Nothing resets |
| 5 seconds | **Keep holding, Wi-Fi reset in 5s**, counting down, with a bar filling | Nothing resets |
| 10 seconds | **Release to reset Wi-Fi**, with a countdown to erase all | Wi-Fi resets. The panel says **Wi-Fi reset, restarting** |
| 20 seconds | **Release to erase all**, with a countdown to cancel | Factory reset |
| 30 seconds | **Release to cancel** | Nothing resets |

Holding the button on a panel that's switched off turns it on, so you can see the countdown.

**Why:** a Wi-Fi reset restarts the panel into setup for 15 minutes, so you can put it on a new network from its hotspot. Join the hotspot named on the setup screen from your phone's Wi-Fi list and give the panel the new network. It keeps its saved networks, and the setup screen says **Unplug it to rejoin saved Wi-Fi**. Unplug it and plug it back in and it rejoins the Wi-Fi it already knows. It does that by itself after the 15 minutes too, or a little later if you're still setting it up. Your team, favorites, and other settings stay as they were. See [Buttons and resets](../../using/buttons-and-resets/).

## Start over from scratch

Use **Factory reset** in the Device card on the device page. It erases everything: Wi-Fi, team, favorites, and settings. The panel restarts into setup the way it came out of the box. Do this before you sell or give the panel away.

No device page? Hold the button on the controller. At 20 seconds the panel says **Release to erase all**. Let go then for a factory reset. Changed your mind? Keep holding to 30 seconds, until it says **Release to cancel**, and let go.

A [USB install](../../get-started/install/) erases everything too.

## The panel won't start

If it stays dark or keeps restarting, check that it's on the power supply that came with it. If that doesn't help, reinstall the firmware over USB from Chrome or Edge on a computer. That erases its settings, so set it up again afterward. See [Install Apollo Automation Pulse on your M-1](../../get-started/install/). If the reinstall won't start, see [The installer can't find the controller](#the-installer-cant-find-the-controller).

**Why:** a USB install replaces everything on the controller, so it brings back a panel that can't start the firmware it has.

## The panel is dim, or shows a thermometer or plug in the corner

A small icon pulsing slowly in the top right corner means the panel is holding its brightness down to protect itself. Every two minutes the bottom line says why, for 15 seconds.

**An orange thermometer, and Too warm, dimming:** the panel is running hot. Keep it out of direct sun and give it some air behind it. It goes back to your brightness by itself as it cools.

**A red plug, and Check power supply:** the panel restarted twice in a row because its power dipped, so it keeps its brightness low to stay on. Use the power supply that came with it, not a phone charger or a USB port. Then press **Clear** on the device page. The icon stays until you do.

**Why:** at a reading of 75 C or more from the controller's chip, the panel steps its brightness down, a step every two minutes while it stays hot, as far as a quarter of your setting. Once the chip reads under 70 C, it comes back a step at a time. A power supply too weak for the panel makes it restart when it lights up, and a lower brightness draws less power. The device page says the same under the board, and shows the chip temperature under Diagnostics. See [Heat and power protection](../../using/brightness-and-clock/#heat-and-power-protection).

## The device page says an update didn't take

The Firmware box on the device page says **The update to** the new version **didn't take and the panel went back to** the version it's running, with **Install tries it again.** under it. With **Install updates automatically** on, it adds **It won't install this one on its own.**

Nothing needs doing. The panel is running the version it had before, and it works as it did.

If you want to try the update again, press **Install**. A newer version installs as normal.

**Why:** when a new version crashes as it starts, the panel goes back to the firmware it had. It remembers that version and doesn't install it on its own again, so it doesn't restart into the same bad update every night. See [Updates](../../using/updates/#an-update-that-didnt-take).

## The device page says an update didn't install

The Firmware box says **The update to** the new version **didn't install**, with **The panel is still on** the version it runs **. Install tries again.** under it. The download didn't start, or failed before the panel restarted, and the panel kept running what it had.

Press **Install** to try again. The panel has already checked for the newest version, so the next try takes the latest one. If it keeps failing, look at the Wi-Fi signal under **Diagnostics**, or wait a few minutes: right after a new version comes out, the update site can take a few minutes to settle.
