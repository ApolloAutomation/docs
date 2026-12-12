---
title: Getting started (Apollo Automation Pulse)
description: Install Apollo Automation Pulse on your M-1 from your browser, put the panel on your Wi-Fi, and pick the team it follows.
---
# Getting started (Apollo Automation Pulse)

!!! tip "Running WLED instead?"

    M-1 units ship with WLED. If you want to keep it, the [Getting Started page](/products/m1/setup/getting-started-m1.md) covers it. You can come back to Apollo Automation Pulse any time, and go back to WLED the same way.

Apollo Automation Pulse (formerly Game Day Scoreboard) turns your Apollo M-1 LED Matrix into a live scoreboard for your team. It shows the next game, the live score and clock, and a splash in your team's color when they score, and it reads the scores by itself, with no hub or account to set up. The panel and its hotspot shorten the name to **Apollo Pulse**.

This page gets you from WLED to your team on the board in about ten minutes. The [Apollo Automation Pulse docs](https://apolloautomation.github.io/gameday-scoreboard-main/docs/) cover every step in more detail, with pictures of each screen.

!!! note "Before you start"

    - An M-1 with a **Rev6** controller. The revision is printed on the back of the controller. A Rev4 controller can't run Apollo Automation Pulse.
    - A Windows, Mac, Linux, or ChromeOS computer with Chrome or Edge. A phone or tablet can't do the install, and neither can Safari or Firefox.
    - A USB-C cable that carries data. Many cables only charge, and then the computer never sees the M-1.
    - Your Wi-Fi name and password. The panel joins 2.4 GHz networks only. A router or mesh system with one name for both 2.4 and 5 GHz works.
    - A phone, to join the panel's hotspot if you need it and scan its codes. There's no app to install.

!!! warning "Installing replaces WLED"

    The install erases WLED, with its presets and settings. You can [go back to WLED](#go-back-to-wled) any time.

## Attach the M-1 controller

Your M-1 LED Matrix and M-1 controller ship separately to keep them safe in transit. Gently press the controller onto the back of the panel, as shown below. Skip this if your M-1 is already together.

![Hands pressing the M-1 controller onto the back of the M-1 LED Matrix panel](/assets/m1-matrix-attach-controller.webp)

## Install Apollo Automation Pulse

You install the firmware once, from the Apollo installer in your browser, with nothing to install on your computer. After that, the panel updates itself over Wi-Fi. The M-1's controller has one USB-C port, for both power and data.

1. Unplug the M-1 from its power supply and plug it into the computer with a USB-C cable that carries data, straight into the computer, not a hub, dock, or monitor. The computer powers the panel while you install.
2. Open the [Apollo M-1 installer](https://install.apolloautomation.com/#/m-1) in Chrome or Edge.
3. Under **Choose your firmware**, click **Apollo Automation Pulse (formerly Game Day Scoreboard, Rev6 only)**. WLED is picked when the page opens, so check that Apollo Automation Pulse is the highlighted choice.
4. Click **Connect & Install**. Pick the M-1 in the list of ports and click **Connect**.
5. Click **Install Apollo Automation Pulse**. If the installer first lists choices like **Visit Device** and **Change Wi-Fi**, those belong to WLED, so skip them.
6. On the **Confirm Installation** screen, click **Install**. It says all data on the device will be erased: that's WLED being replaced.
7. Wait about two minutes. Keep the installer's tab in front and the cable plugged in until it says **Installation complete!**, then click **Next**.
8. Under **Configure Wi-Fi**, pick your network, type its password, and click **Connect**.
9. When the installer says **Device connected to the network!**, click **Visit Device**. The panel's own web page, the device page, opens in a new tab. Bookmark it.

Meanwhile, the panel starts up, running from the computer, and shows **APOLLO PULSE** and **Starting**. Once it's on your Wi-Fi, it says **To control it, open** and its IP address, like `192.168.1.50`, with a code that opens the device page. When you're done, unplug the M-1 from the computer and plug it back into its own power supply. Your Wi-Fi and team stay.

!!! tip "The installer can't find your M-1?"

    Try another USB-C cable, and a USB port on the computer itself. Close any other tab with an installer open. Still nothing? Unplug the USB-C cable, press and hold the boot button (the left button), plug the cable back in while you hold it, then let go. Click **Connect & Install** again. See [M-1 Boot Mode](/products/m1/troubleshooting/m1-boot-mode.md). More fixes are in [Troubleshooting the install](https://apolloautomation.github.io/gameday-scoreboard-main/docs/get-started/install-firmware/#troubleshooting-the-install).

    After an install in boot mode, the M-1 may not restart by itself, and the Wi-Fi step may not appear. Once the installer says **Installation complete!**, unplug the USB-C cable and plug it back in, then put the panel on your Wi-Fi from its hotspot, as below.

## Connect to Wi-Fi from the panel's hotspot

Skipped the installer's Wi-Fi step, or it never appeared? That's fine. Plug the M-1 back into its own power supply. A panel that isn't on Wi-Fi yet starts its own Wi-Fi hotspot and shows two steps: **1 Join Wi-Fi**, with the hotspot's name, **Apollo Pulse** plus six letters and numbers, like **Apollo Pulse 2f6a70**, and **2 Open 192.168.4.1**, with a small QR code.

1. On your phone, open the Wi-Fi list and join the **Apollo Pulse** network.
2. A setup page usually opens by itself. If it doesn't, open `192.168.4.1` in your browser, or scan the code on the panel. If your phone says the network has no internet, choose to stay connected.
3. Pick your Wi-Fi network, type its password, and tap **Save**.

The panel says **JOINING** and your network's name, then **To control it, open** and its IP address. If it says **Can't join**, check the password, join the **Apollo Pulse** hotspot again from your Wi-Fi list, and give it the network once more. Use your main network, not a guest network: a guest network can let the panel join but keep your phone from reaching it. More help, including setup from Home Assistant over Bluetooth, is in [Connect your panel to Wi-Fi](https://apolloautomation.github.io/gameday-scoreboard-main/docs/get-started/setup/).

## Pick your team

1. Open the device page: with your phone on the same Wi-Fi, type the IP address the panel shows, like `http://192.168.1.50`, into a browser, or scan the code beside it. The panel shows it for 15 seconds after every restart, and until you pick a team on a new panel. The name `http://gameday-2f6a70.local` (your panel's own six characters) works too on most computers. Your router can change the address; reserving it in the router keeps it the same.
2. Tap **Change team**.
3. Pick a league tab and tap a logo, or type in **Search teams** to find a team in any league.

The page says **Now following the** and the team's name, and the panel switches to them. Lost the address? Hold the boot button on the controller for about 2 seconds and let go. The panel shows its IP address and a code that opens the device page for 20 seconds. See [Pick your team](https://apolloautomation.github.io/gameday-scoreboard-main/docs/get-started/pick-your-team/) for every league.

!!! tip "More than one 64x64 panel?"

    The M-1 starts set up for one 64x64 panel. On two to four panels, the picture shows twice or on only part of the board until you change it. On the device page, open the **Setup** card and click the picture under **Matrix** that matches your panels. The [Bigger boards guide](/products/m1/setup/game-day-bigger-boards.md) covers wiring, power, and the layout choice.

!!! success "Next step: make the scoreboard yours"

    Your team is on the board. Now choose how the panel spends its day: follow several teams or every live game, catch big plays in other games, make the clock bigger, dim it at night, and track your favorite players and bets.

    [Use your scoreboard every day](/products/m1/setup/game-day-everyday-use.md){ .md-button .md-button--primary }

## Add it to Home Assistant

Nothing about the scoreboard needs Home Assistant, but it's an ordinary ESPHome device. Home Assistant discovers it under **Settings → Devices & services** as **Apollo Automation Pulse** and its six characters, with no encryption key to enter. A panel that hasn't updated since the name changed still shows up with its old name, like **Game Day Scoreboard 2f6a70**. See [Home Assistant](https://apolloautomation.github.io/gameday-scoreboard-main/docs/using/home-assistant/) for the entities and how to add it by its address.

!!! success "Next step: celebrate scores with your lights"

    Make your room join in when your team scores: the step-by-step guide sets up an automation that flashes your lights on every score.

    [Flash your lights when your team scores](/products/m1/examples/game-day-score-lights.md){ .md-button .md-button--primary }

## Go back to WLED

You can put WLED back any time from the same installer, over USB the same way. It erases Apollo Automation Pulse and its settings.

1. Plug the M-1 into the computer and open the [Apollo M-1 installer](https://install.apolloautomation.com/#/m-1).
2. Under **Choose your firmware**, leave **WLED 16.0.1 (Rev6 only)** picked.
3. Click **Connect & Install**, pick the M-1, and click **Connect**.
4. Click **Install Apollo M-1**, tick **Erase device**, and click **Next**.
5. Click **Install** and wait for **Installation complete!**

From there, WLED's own setup takes over, starting from the [Getting Started page](/products/m1/setup/getting-started-m1.md). The [Factory re-flash M-1](/products/m1/troubleshooting/m1-reflash.md) page shows the same install with pictures. [Going back to WLED](https://apolloautomation.github.io/gameday-scoreboard-main/docs/get-started/back-to-wled/) in the Apollo Automation Pulse docs has more detail, including how to switch back later.

## Learn more

- [Everyday use](/products/m1/setup/game-day-everyday-use.md) covers the modes, big plays, the idle display, night hours, favorite players, bets, and the ticker.
- [Bigger boards](/products/m1/setup/game-day-bigger-boards.md) covers three and four panels in a row, two rows of two, and the second area.
- The [Apollo Automation Pulse docs](https://apolloautomation.github.io/gameday-scoreboard-main/docs/) cover every setting, each sport's board, updates, the button's holds and resets, and [fixes for the things that go wrong](https://apolloautomation.github.io/gameday-scoreboard-main/docs/help/troubleshooting/).

A problem with the M-1 hardware or an order? [Contact Apollo Automation support](/products/general/contact-us/contact-us-support.md). Found a bug in the firmware? [Open an issue on GitHub](https://github.com/ApolloAutomation/gameday-scoreboard-main/issues).
