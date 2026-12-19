---
title: FAQ (Apollo Automation Pulse)
description: "Common questions about Apollo Automation Pulse: its old name, replacing WLED and going back, the offseason, using it outside, Home Assistant, how often it checks scores, running costs, favorites, the remote, updates, golf and NASCAR, Creator Stats, DOOM, and where to get support."
---
# FAQ (Apollo Automation Pulse)

## Is Apollo Automation Pulse the Game Day Scoreboard?

Yes. Apollo Automation Pulse used to be called Game Day Scoreboard. It's the same firmware, with the same settings, and it updates the same way. In the Apollo installer it's the choice **Apollo Automation Pulse (formerly Game Day Scoreboard, Rev6 only)**. Its address is still `gameday-2f6a70.local`, with your panel's six characters, and Home Assistant and the small line under the device page's heading list it as **Apollo Automation Pulse** with those six characters, like `Apollo Automation Pulse 2f6a70`. When a panel updates from the old name, Home Assistant renames it unless you renamed it yourself, and its entity ids stay the same, so your automations and dashboards keep working. A panel that hasn't updated yet still shows `Game Day Scoreboard 2f6a70` until it updates.

The panel, its hotspot, and the device page's browser tab shorten the name to Apollo Pulse: the start-up and setup screens say **APOLLO PULSE**, the hotspot is `Apollo Pulse 2f6a70`, and the tab says `Apollo Pulse 2f6a70`. The device page's heading says **Apollo Automation Pulse**.

![Start-up screen with Apollo and the progress bar](/assets/m1-pulse-startup-128x64.webp)

*The start-up screen, 128x64. Drawn by the panel's software.*

## Does it replace WLED?

Yes. Installing Apollo Automation Pulse on an Apollo M-1 replaces WLED and erases its presets and settings. It takes about five minutes from Chrome or Edge on a computer. See [Install Apollo Automation Pulse on your M-1](../../get-started/install/).

## Can I go back to WLED?

Yes, any time, from the same Apollo installer over USB. Going back erases Apollo Automation Pulse and its settings, and you can switch to Apollo Automation Pulse again the same way later. See [Going back to WLED](../../get-started/back-to-wled/).

## What does a USB install erase?

Everything on the controller: the firmware that was on it and all of its settings, so you set the panel up again afterward, with Wi-Fi, team, and settings. A normal update over Wi-Fi is different and keeps your team, favorites, Wi-Fi, and every other setting. See [Updates](../../using/updates/).

## My team's season is over. What does the panel show?

A clock in your team's colors. Under the time is your team's next game once it's on the schedule, like **Next: at PHI Mar 26 7:05 PM**, or the date until then. Nothing is wrong with the panel, and it picks the next season up by itself.

![Clock with the next game on a 128x64 panel](/assets/m1-pulse-clock-card-128x64.webp)

*The clock with the next game, 128x64. Between seasons the date shows in place of the day.*

Outside football, the clock comes up once the next game is more than 10 days away. In football it comes up only when ESPN lists no next game, so a bye week never shows it.

To keep the board busy, switch to **Favorite teams** with teams from leagues that are in season, or to **Live games** for whatever is on right now. See [Modes](../../using/modes/).

## Does it work during the offseason?

Yes. Between seasons it shows the clock above, with your team's next game when ESPN has one. You can also show the clock page any time: set **Showing** in the Panel card on the device page. See [Brightness and the clock](../../using/brightness-and-clock/).

## Can I use it outside?

The panel is made for indoor use. Keep it, its controller, and its power supply out of rain and damp. On a covered patio, put it somewhere out of the wind. It's light, and a gust can knock it over.

## What do I need to set it up?

A phone. Its Wi-Fi settings, camera, and browser do all of it, with nothing to install. While the panel shows its setup steps, join its own hotspot from your phone's Wi-Fi list, by the name the panel shows, like `Apollo Pulse 2f6a70`. A setup page opens; if it doesn't, point the camera at the panel's QR code, or open `192.168.4.1` in a browser. Pick your Wi-Fi network there, enter the password, and save.

![Setup screen: join the hotspot, then open 192.168.4.1](/assets/m1-pulse-setup-qr-128x64.webp)

*The setup steps, 128x64.*

Once the panel is on your Wi-Fi, it shows its IP address and a QR code that opens the device page, where you pick your team and change every setting. You can also type the address into a browser. See [Connect your panel to Wi-Fi](../../get-started/connect-to-wifi/).

## Why did the panel's address change?

Your router hands out the panel's IP address, and most routers can give it a different one, usually after a power cut or a router restart. The panel shows its current address each time it starts, and when you hold its button for about 2 seconds. To keep it the same, reserve the address for the panel in your router's settings. See [The address can change](../../using/wifi/#the-address-can-change).

## Does it need Home Assistant?

No. The panel runs on its own and gets its scores by itself, from ESPN, and from MLB and HockeyTech for minor league baseball, the AHL, and the ECHL. If you use Home Assistant, it finds the panel on your network, listed as **Apollo Automation Pulse** and its six characters, and you can automate the team, mode, power, brightness, and more. See [Home Assistant](../../using/home-assistant/).

## How often does it check scores?

| When | How often |
| --- | --- |
| During a game | Every 10 seconds, about as often as ESPN updates |
| In the hour before the start | Every minute |
| Further from the start | Every 15 minutes |
| After the final | Every minute for half an hour, ten minutes for baseball, then it looks up the next game |

In Live games with nothing on, the panel waits for the next start time instead of checking every few minutes. When a read fails, it waits longer before the next try. With **Switch to big plays in other games** on, it also checks other live games about every 45 seconds, between its own reads.

A golf tour or a racing series has its own schedule, like every minute during a round of golf and every 30 seconds during a race. See [Golf](../../using/golf/#how-often-it-updates) and [Racing](../../using/racing/#how-often-it-updates).

## What does it cost to run?

Nothing beyond the panel and its electricity. There's no subscription and no account. The scores come from ESPN's public feed, and the panel reads them itself over your Wi-Fi. Minor league baseball scores come from MLB's public stats service, and AHL and ECHL scores from HockeyTech, the stats service the two leagues use for their own websites, both free too.

If your internet plan has a data cap, **Data used** in the Device card on the device page shows how much the panel has downloaded from all three since it started, along with what F1, Stocks & Crypto, the Flight Tracker, and Weather read. **Switch to big plays in other games**, in the Celebrations card, can add the most; turn it off to save data. See [Big plays in other games](../../using/modes/#big-plays-in-other-games).

## Can I follow more than one team?

Yes. **Favorite teams** holds up to 16 teams from any league, in priority order. Turn on **Only today's games** to cycle through only the favorites playing today. When two favorites play at once, the panel sticks with the higher one, or alternates between them if you choose **Alternate**. See [Favorite teams](../../using/favorites/).

A golf tour or a racing series can't be a favorite yet. Follow it in **My team**. See [Golf](../../using/golf/) and [Racing](../../using/racing/).

## Where are the golf and NASCAR settings?

Golf and NASCAR have displays of their own, which can fill the panel without changing your team. On the device page, tap **Golf** or **NASCAR** under **On the panel** at the top of Quick settings, and tap **Golf card** or **NASCAR card** under the row for their settings: the tour, and up to four golfers or drivers you follow, found by name. See [The Golf display](../../using/golf/#the-golf-display) and [The NASCAR display](../../using/racing/#the-nascar-display).

## Can the panel switch displays by itself?

Yes. Turn on **Rotate displays** under **On the panel** in Quick settings, and the main board moves from one display to the next, like Weather, then F1, then the Scoreboard, 15 seconds to 5 minutes each. Every display starts ticked; one with nothing to show is skipped, a game you follow takes the panel until it's over, and tapping a display holds it for 5 minutes. Home Assistant has it as **Rotate Displays**. See [Rotate displays](../../using/device-page/#rotate-displays).

## Can it show my YouTube subscribers or followers?

Yes, with Creator Stats: up to six of your own YouTube, Bluesky, Mastodon, and GitHub accounts, one at a time, with their subscribers, followers, or stars. On the device page, tap **Creator Stats** under **On the panel** in Quick settings, then add your accounts in the **Creator Stats** card. Bluesky, Mastodon, and GitHub need nothing to sign up for; YouTube needs a free key of your own from Google, which the card walks you through. See [Creator Stats](../../using/creator-stats/).

## Can I use a remote?

Yes, a WiZ WizMote, the small battery remote sold for WiZ smart bulbs. It talks to the panel directly, with no hub. To pair it, open the Remote card on the device page, turn on **Discovery**, then press any button on the remote.

- **ON** and **OFF** turn the panel on and off.
- The brightness buttons make it brighter or dimmer, and the night button dims it right down.
- Buttons **1** to **4** jump to your first four favorite teams.

See [Remote](../../using/remote/).

## Will it update itself?

It checks for a new release every six hours, and the device page says so, with an **Install** button, when one is out. If you turn on **Install updates automatically** in the Device card, the panel installs a new release on its own between 3 and 5 AM, never while a game it follows is live. That switch is off unless you turn it on.

![The Firmware box with an update ready](/assets/m1-pulse-page-firmware.png)

*The Firmware box with an update ready. The release notes are a sample.*

Your team and settings stay through an update. See [Updates](../../using/updates/).

## Can it run DOOM?

On an Apollo M-1, yes. The **Can it run DOOM?** button in Home Assistant, or **Start** under **Pulse Arcade** in the device page's **Device** card, starts Pulse Arcade, which plays the free Freedoom game on the panel with an Xbox controller. Holding the controller's **View** button for 2 seconds, or unplugging the panel, goes back to the scoreboard, with your settings as they were. See [Can it run DOOM?](../../using/arcade/).

The device page needs no Home Assistant. See [From the device page](../../using/arcade/#from-the-device-page).

## Where do I get support?

For your Apollo M-1 itself, like a hardware fault, a missing part, or an order, contact Apollo Automation: email [support@apolloautomation.com](mailto:support@apolloautomation.com), or ask in Apollo Automation's [Discord community](https://link.apolloautomation.com/discord) or [forum](https://forum.apolloautomation.com/). For a bug in the firmware, [open an issue on GitHub](https://github.com/ApolloAutomation/gameday-scoreboard-main/issues). See [Get support](../support/) for what to include.
