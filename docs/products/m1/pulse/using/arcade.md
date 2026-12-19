---
title: Can it run DOOM? (Apollo Automation Pulse)
description: "Start Pulse Arcade on your M-1 from its device page or Home Assistant, play the Doom engine with Freedoom on an Xbox controller, and go back to the scoreboard."
---
# Can it run DOOM? (Apollo Automation Pulse)

Yes, it can. Pulse Arcade is a separate, open-source firmware that runs the Doom engine on the panel, with the free [Freedoom](https://freedoom.github.io) game. A button on the panel's device page or in Home Assistant starts it, and the panel goes back to Apollo Automation Pulse whenever you want.

## What you need

- Your Apollo M-1, on your Wi-Fi. To start the arcade from Home Assistant, the panel added to it too. See [Home Assistant (optional)](../home-assistant/).
- The panel's IP address, like `192.168.1.50`. The panel shows it each time Pulse starts, and your router and Home Assistant's **IP** entity list it. Note it before you start: the panel's `.local` name doesn't work while the arcade runs. See [The panel's address](../wifi/#the-panels-address).
- An Xbox Wireless Controller, if you want to play. See [Which controllers](#which-controllers). Without one, the arcade plays the game's title screen and demo.

## Start the arcade

Start it from Home Assistant, as below, or from the panel's own device page. See [From the device page](#from-the-device-page).

1. In Home Assistant, open the panel's device page.
2. In the **Configuration** card, press **Can it run DOOM?** once.

The first time, the panel downloads the arcade, about 5 MB, from the Pulse Arcade site, checks that it arrived whole, then restarts into it. This can take a minute or so, and the panel may pause while it downloads. Press the button once and wait: pressing it again doesn't start a second download. After that, a press starts the arcade at once, since the panel keeps the download.

A Pulse firmware update uses the same space on the panel as the arcade, so the first press after an update downloads it again.

### From the device page

You can start the arcade from the panel's own [device page](../device-page/), with or without Home Assistant:

1. Open the device page, at the panel's address.
2. Open the **Device** card. Under **Pulse Arcade**, beside **Can it run DOOM?**, press **Start**.
3. The page asks you to confirm. It reminds you that the panel leaves Apollo Pulse and the page stops working until you hold **View** or **Share** on the controller for 2 seconds, or unplug the panel and plug it back in, that the first start downloads about 5 MB and can take a minute, and it shows the panel's address to note. Press **OK** to start, or **Cancel** to leave everything as it is.

The button then says **Starting** and can't be pressed again, and the top of the page says the arcade is starting. Once the panel restarts into the arcade, the page tells you how to go back, with the panel's `/arcade/back` address, and it comes back by itself when Pulse does.

It's the same start as the button in Home Assistant: the same download and check, and only one at a time. If Home Assistant has already started it, the page says so and follows that start. If a Pulse update is installing or has just installed, the page says so and doesn't start the arcade. If the download fails, the page says the arcade didn't start, and Pulse keeps running.

![Can it run DOOM? in the Device card](/assets/m1-pulse-page-arcade-start.png)

*Pulse Arcade in the Device card.*

While the arcade runs, the panel shows no scores, and Home Assistant lists it as unavailable until the panel is back on Pulse. The device page isn't there while the arcade runs.

## Which controllers

Only Xbox controllers are supported:

- The Xbox Wireless Controller for Xbox Series X|S, the Xbox One controller with Bluetooth, or the Elite Series 2.
- The controller needs firmware that supports Bluetooth LE. A controller on older firmware never shows up. Update it first with the Xbox Accessories app on Windows or on an Xbox console.

PlayStation and Nintendo controllers can't work: they use Bluetooth Classic, and the panel only has Bluetooth LE. Other gamepads aren't supported either, and the panel ignores them.

## Pair the controller

The panel never remembers a controller, so pair it again every time you start the arcade:

1. Start the arcade. The panel shows the title screen, and about 8 seconds later **HOLD PAIR BUTTON** and, below it, **ON CONTROLLER** (on one 64x64 panel, **HOLD PAIR** and **ON PAD**).
2. Turn the controller on with the Xbox button.
3. Hold the small pair button on the controller's top edge, next to the USB port, until the Xbox logo flashes fast, about 3 seconds, then let go.
4. The panel shows **PAIRING**, then **CONTROLLER CONNECTED** for 2 seconds. The Xbox logo stays lit.
5. Press any button, or pull a trigger, to start a new game on the first map.

If pairing fails, the panel tries that controller again after 5 seconds. Hold the pair button again if the logo has stopped flashing.

Pairing with the panel can replace the controller's pairing with a phone or a computer. Pair it with that one again afterwards. Its pairing with an Xbox console isn't affected.

If the link drops, because the controller went to sleep, its batteries ran out, or it went out of range, the panel shows **CONTROLLER LOST** and keeps looking for it. Press the Xbox button to wake it, and it connects again by itself.

## Controls

| Button | In the game | In the menus |
| --- | --- | --- |
| Left stick | Walk forward and back, and step sideways. Push further to go faster. | |
| Right stick left and right | Turn to aim | |
| Right trigger | Fire | |
| A | Use: open doors, press switches | Select |
| B | | Back, close the menu, answer no |
| Y | Next picture setting | Answer yes |
| X | Next view | |
| LB, RB | Previous and next weapon | |
| Menu (three lines) | Open the game's menu | Close the menu |
| D-pad | Walk and turn | Move the selection |
| View (two squares) or Share, held 2 seconds | Back to Apollo Automation Pulse | Back to Apollo Automation Pulse |

Holding **View** or **Share** shows **HOLD TO QUIT** and a bar at the bottom of the panel. Let go before the bar fills to keep playing.

When the game asks a question, like whether to quit, the panel shows a short prompt at the top with the buttons to answer it, such as **QUIT GAME?** with **Y=YES B=NO**.

### Picture and view

The panel isn't shaped like a TV, so the views fit the game to it in different ways. While you play, **Y** steps through the picture settings and **X** through the views. The new name shows at the top of the panel for a moment.

- Picture settings: **NATURAL**, **PUNCHY**, **VIVID**, **DEEP**, **SHARP+DEEP**, **ORIGINAL**, then **NATURAL** again.
- Views: **LETTERBOX**, **FILL**, **TALL**, **CROP**, then **LETTERBOX** again. **TALL** and **CROP** hide the status bar with your health and ammo; **FILL** and **LETTERBOX** keep it.

Each start picks the picture and view for your panel layout: **FILL** on two rows of two, **CROP** on other layouts, and **NATURAL** everywhere. Your choices aren't saved, so the next start begins there again.

While one of the game's menus is open, the picture zooms in on the menu so you can read it, and goes back to your view when the menu closes. On two rows of two panels, the main menu shows nearly full size and the other menus at about half to two-thirds size. On three or four panels in a row, most menus show at full size, a few rows at a time. On a single 64x64 panel, the menus stay hard to read.

## Go back to Pulse

Any of these restarts the panel into Apollo Automation Pulse:

- Hold the controller's **View** or **Share** button for 2 seconds.
- Answer yes to **Quit Game** in the game's menu (**Y** answers yes).
- Press and release the panel's boot button (on an Apollo M-1, the left button), not a button on the Xbox controller. See [The boot button and resets](../buttons-and-resets/).
- Open `http://192.168.1.50/arcade/back` in a browser on the same Wi-Fi, with your panel's IP address in place of `192.168.1.50`.
- Unplug the panel and plug it back in. Any restart goes back to Pulse.

Home Assistant finds the panel again a few moments after Pulse starts.

## Good to know

- **It goes back by itself.** After 10 minutes without touching the controller, once one has connected. After 20 minutes if no controller connects. After 3 hours in any case. And when the arcade can't join your Wi-Fi within 90 seconds, or loses it for 90 seconds.
- **No Bluetooth, no game.** If Bluetooth can't start, the panel shows **NO BLUETOOTH** for 10 seconds and goes back to Pulse.
- **No sound.**
- **Two maps.** The arcade has two of Freedoom's maps. Finishing the first leads to the second, and finishing the second leads back to the first.
- **No saved games.** Saving a game ends the arcade and the panel goes back to Pulse.
- **The web page.** The arcade's own page at the panel's address is only a list of addresses for developers. There's no back button on it; use the `/arcade/back` address above.

## Your settings and updates

The arcade never changes your settings. Your team, favorites, Wi-Fi, and everything else are as you left them when Pulse comes back. While it runs, the arcade uses your panel layout, and your Brightness up to a limit.

The button doesn't start the arcade while a Pulse update is installing, or in the minute or so after one, until Pulse has started up properly on the new version. If a download fails, Pulse keeps running as it was.

## Troubleshooting

### Pressing the button does nothing

The device page's **Start** button says why it didn't start: an update installing or just installed, the arcade already starting, or a failed download.

- A Pulse update is installing, or just installed. Wait a few minutes and press it again. See [Firmware updates](../updates/).
- The first download is still running. Give it a minute or so.
- The download failed, so Pulse kept running. Check that the panel is on your Wi-Fi and the internet is working, then press it again.

### The controller won't pair

- Check that it's one of the controllers under [Which controllers](#which-controllers), and that its firmware is up to date. A PlayStation or Nintendo controller can't pair.
- Wait for the **HOLD PAIR BUTTON** prompt, then hold the pair button until the Xbox logo flashes fast, not slowly.
- After every start of the arcade, pair it again, even if it paired last time.

### I can't open the arcade's address

Use the panel's IP address, not its `.local` name, which doesn't work while the arcade runs. The arcade usually gets the same IP address Pulse had.

## About Pulse Arcade

Pulse Arcade is open source under the GPL, at [github.com/ApolloAutomation/pulse-arcade](https://github.com/ApolloAutomation/pulse-arcade). It ships Freedoom's free game data, not the original game's.

DOOM is a trademark of id Software. Pulse Arcade is not affiliated with or endorsed by id Software or ZeniMax.
