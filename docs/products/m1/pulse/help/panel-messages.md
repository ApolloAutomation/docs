---
title: What the panel is telling you (Apollo Automation Pulse)
description: "Every message and icon the Apollo Automation Pulse panel shows when it needs you or something is wrong, what each means, and what to do."
---
# What the panel is telling you (Apollo Automation Pulse)

The panel says what's going on in words on the screen, or in the ticker along the bottom. Find the words you see below. Your panel's own six characters, like `2f6a70`, and its own IP address stand in for the examples here.

## While it starts and sets up

These show on the start-up screen, under **APOLLO PULSE** in light blue on black, with Apollo, the Apollo Automation dog, beside the words, and a green bar under the name while the panel is busy. The full name is Apollo Automation Pulse. The panel, its hotspot, and the device page's browser tab shorten it to Apollo Pulse.

![Start-up screen with Apollo and the progress bar](/assets/m1-pulse-startup-128x64.webp)

*The start-up screen, 128x64. Drawn by the panel's software.*

When the panel has an address for you, it shows it as a card, like the Apollo M-1's setup card in WLED: numbered steps or a short line saying what to do, the address in numbers, and a small QR code that opens the same address. Your phone's camera reads the code, with nothing to install. Off Wi-Fi the address is the panel's setup page on its own hotspot, `192.168.4.1`. On Wi-Fi it's the panel's device page, at its IP address, like `192.168.1.50`. The words are dimmer than the code, so the code stands out. While the setup card or the address after a restart or a button hold is up, the panel turns its brightness up, unless the night hours, idle dimming, or the heat and power protection are holding it down. **WI-FI LOST** and the sign-in card keep your brightness, since they can stay up for hours.

On a single 64x64 panel the whole card fits on one screen, in small capital letters, with the code at the bottom. Only after **Reset Wi-Fi** does it take turns, with **Unplug it to / rejoin / saved Wi-Fi**. The screens without a card take turns with Apollo, about 4 seconds each: **Starting**, **Connecting**, **Looking up scores**, **JOINING**, **SETUP / Starting / hotspot**, **Wi-Fi / lost / reconnecting**, and **Can't join / retrying**. With three lines of words or fewer, the name is in two lines above them.

<div class="grid" markdown>

<figure markdown="span">
![Start-up on one 64x64 panel](/assets/m1-pulse-startup-64x64.gif)
<figcaption>Start-up, 64x64</figcaption>
</figure>

<figure markdown="span">
![Setup card on one 64x64 panel](/assets/m1-pulse-setup-64x64.webp)
<figcaption>Setup, 64x64</figcaption>
</figure>

<figure markdown="span">
![The panel's address on one 64x64 panel](/assets/m1-pulse-connected-64x64.webp)
<figcaption>Online, 64x64</figcaption>
</figure>

</div>

*On one panel, Apollo takes turns with the words; a card shows whole.*

On 128x64, Apollo has the left half when there's no card, with **APOLLO / PULSE** in two lines beside him and the words under it, as short as on a 64x64 panel: **Connecting** and the network's name, and **Looking up / scores**. With a card, the code sits at the left edge, with the name and the words beside it. The button's countdown and **Updating** keep the whole width, with no Apollo.

<div class="grid" markdown>

<figure markdown="span">
![Connecting to the home Wi-Fi](/assets/m1-pulse-connecting-128x64.webp)
<figcaption>Connecting, 128x64</figcaption>
</figure>

<figure markdown="span">
![Looking up scores](/assets/m1-pulse-looking-up-scores-128x64.webp)
<figcaption>Looking up scores, 128x64</figcaption>
</figure>

<figure markdown="span">
![Setup screen: join the hotspot, then open 192.168.4.1](/assets/m1-pulse-setup-qr-128x64.webp)
<figcaption>Setup with the code, 128x64</figcaption>
</figure>

</div>

*On 128x64 the code takes Apollo's place.*

On three or four panels in a row, Apollo sits at the left end and the code beside him. On two rows of two, Apollo or the code sits in the middle of the top half, with the words under it. Four panels in a row and two rows of two also show the panel's `.local` name under its IP address.

<div class="grid" markdown>

<figure markdown="span">
![Start-up screen on a 2x2 panel](/assets/m1-pulse-startup-128x128.webp)
<figcaption>Two rows of two, 128x128</figcaption>
</figure>

<figure markdown="span">
![Start-up screen across four panels](/assets/m1-pulse-startup-256x64.webp)
<figcaption>Four panels, 256x64</figcaption>
</figure>

<figure markdown="span">
![Setup screen across four panels](/assets/m1-pulse-setup-qr-256x64.webp)
<figcaption>Setup on four panels, 256x64</figcaption>
</figure>

</div>

*Apollo in the middle of the top half, and at the left end beside the code.*

The screens where the panel isn't busy, like the address cards and **Updating**, show a thin orange line under the name instead of the green bar.

![To set it up, open the panel's address or scan the code](/assets/m1-pulse-device-page-qr-128x64.webp)

*The panel's address, with the orange line, 128x64.*

| The panel says | What it means | What to do |
| --- | --- | --- |
| **Starting** | The panel has power and is starting up. | Wait a few seconds. |
| **SETUP / Starting / hotspot** | The panel has no Wi-Fi network yet, or you reset its Wi-Fi, and its hotspot is starting. | Wait a moment. |
| **1 Join Wi-Fi / Apollo Pulse 2f6a70 / 2 Open 192.168.4.1 / or scan the code**, with a QR code (on one 64x64 panel: **1 JOIN WI-FI / APOLLO PULSE / 2F6A70 / 2 SCAN OR OPEN / 192.168.4.1**) | The panel has no Wi-Fi network yet, or you reset its Wi-Fi, and its hotspot, `Apollo Pulse 2f6a70`, is up. The code opens the setup page at `192.168.4.1`. | Join `Apollo Pulse 2f6a70` from your phone's Wi-Fi list. The setup page usually opens by itself; if not, scan the code or open `192.168.4.1` in a browser. Pick your network on it. Or use the installer's Wi-Fi dialog. See [Connect your panel to Wi-Fi](../../get-started/connect-to-wifi/). |
| **Unplug it to / rejoin / saved Wi-Fi** | The panel is in setup after a Wi-Fi reset and still knows its saved networks. It takes a 5 second turn after every 13 seconds of the setup steps. | Set it up on a new network, or unplug it and plug it back in to go back to the networks it knows. It goes back by itself after 15 minutes, or up to 10 minutes later if you're still on its hotspot. See [Reset Wi-Fi](../../using/buttons-and-resets/#reset-wi-fi). |
| **Connecting** and a network name (**Connecting to** on three or four panels, or two rows of two) | The panel is joining a network it already knows. | Wait. |
| **JOINING** and a network name | The panel is joining a network you gave it, from the hotspot's setup page, the installer, or Home Assistant over Bluetooth. | Wait. If the name is wrong, give it the network again. |
| **Can't join** and a network name, with **retrying** | The panel couldn't get on the network you gave it and is trying again. Its hotspot isn't up yet. | Wait a moment: the setup steps under **Can't join** follow. Then check the password, and give it the network again. |
| **Can't join. 1 Join** and the setup steps (on one 64x64 panel: **CAN'T JOIN** over the steps) | The panel couldn't get on the network you gave it, and its hotspot is up again. It keeps trying that network. | Join `Apollo Pulse 2f6a70` again, open `192.168.4.1` or scan the code, check the password, and give it the network again. |
| **APOLLO PULSE / To control it, open** and an IP address, **or scan the code** (on one 64x64 panel: **TO CONTROL IT, / SCAN OR OPEN** and the IP address) | The panel is on your Wi-Fi. This shows for about 15 seconds after every restart, and while you hold the button. The code opens the device page by IP address. | Scan the code with your phone's camera, or type the IP address into a browser, on the same Wi-Fi. |
| **To set it up, open** and an IP address (on one 64x64 panel: **TO SET IT UP,**) | The same, on a panel with no team yet. It stays up for 45 seconds, or until you pick a team. | Scan the code or open the address, and pick your team. |
| **or gameday-2f6a70.local** under the IP address | The panel's name, on four panels in a row or two rows of two. It doesn't change when the IP address does. | Type it into a browser with `http://` in front, like `http://gameday-2f6a70.local`. Some phones can't open `.local` names; use the IP address there. |
| **Looking up scores** | The panel is loading its first scoreboard, at start-up or after you change the team. It shows for up to 10 seconds. | Wait. |

<div class="grid" markdown>

<figure markdown="span">
![Setup starting the hotspot](/assets/m1-pulse-setup-starting-128x64.webp)
<figcaption>Starting the hotspot, 128x64</figcaption>
</figure>

<figure markdown="span">
![Unplug it to rejoin saved Wi-Fi](/assets/m1-pulse-unplug-rejoin-128x64.webp)
<figcaption>After Reset Wi-Fi, 128x64</figcaption>
</figure>

</div>

*Your panel shows its own six characters in place of 2f6a70.*

A panel joining Wi-Fi for the first time, from the hotspot's setup page or the installer's Wi-Fi dialog, says **JOINING** and the network's name. If it still isn't on after about 30 seconds, it says **Can't join** with the setup steps and the code once its hotspot is up again. It keeps trying that network. If you mistyped the password or picked the wrong network, join the hotspot again and give it the network on the setup page. See [The panel won't join my Wi-Fi](../troubleshooting/#the-panel-wont-join-my-wi-fi).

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

## When the Wi-Fi is the problem

| The panel says | What it means | What to do |
| --- | --- | --- |
| **Wi-Fi / lost / reconnecting** | The panel has been off its Wi-Fi for more than about 10 seconds and is trying to get back on. | If the router or internet is down, wait: the panel rejoins by itself. If you changed your router or Wi-Fi password, wait a few minutes: the panel brings up its hotspot and shows the setup steps (next row). |
| **Wi-Fi lost. 1 Join** and the setup steps, with a QR code (on one 64x64 panel: **WI-FI LOST** over the steps) | The panel is still off its Wi-Fi and its hotspot is up. It keeps trying its saved networks. The code opens the setup page at `192.168.4.1`. | If you changed the router or the password, join `Apollo Pulse 2f6a70` from your phone's Wi-Fi list and give the panel the new one on the page that opens, or open `192.168.4.1`. If the router is only down, wait. See [New router or Wi-Fi password](../../get-started/connect-to-wifi/#new-router-or-wi-fi-password). |
| **Wi-Fi needs / sign-in / use home or / a hotspot**, with a QR code (on one 64x64 panel: **WI-FI NEEDS / A SIGN-IN PAGE / TO CHANGE WI-FI / SCAN OR OPEN** and the IP address) | The panel joined the network, but the network wants a sign-in on a web page, like many bar, hotel, and dorm networks. The panel can't sign in. The code opens the panel's device page by IP address. | Set it up on a home network or a phone hotspot. From a phone on the same Wi-Fi, scan the code and tap **Reset Wi-Fi** in the Device card to put the panel back into setup. If the page won't open, use the button's [Reset Wi-Fi](../../using/buttons-and-resets/#reset-wi-fi). The message goes by itself once scores come through. |

<div class="grid" markdown>

<figure markdown="span">
![Wi-Fi lost, reconnecting](/assets/m1-pulse-wifi-lost-128x64.webp)
<figcaption>Reconnecting, 128x64</figcaption>
</figure>

<figure markdown="span">
![Wi-Fi lost, with the setup steps](/assets/m1-pulse-wifi-lost-fix-128x64.webp)
<figcaption>The setup steps, 128x64</figcaption>
</figure>

<figure markdown="span">
![Wi-Fi needs a sign-in](/assets/m1-pulse-wifi-sign-in-128x64.webp)
<figcaption>Needs a sign-in, 128x64</figcaption>
</figure>

</div>

*The Wi-Fi messages.*

## On the scoreboard

These show on the board or in the ticker.

| The panel says | What it means | What to do |
| --- | --- | --- |
| **Pick a team at** and an IP address | Nobody has picked a team or a mode yet. | Open that address, the device page, in a browser on the same Wi-Fi and pick one. See [Pick your team](../../get-started/pick-your-team/). |
| **Getting ready** | The panel is on Wi-Fi but hasn't set its clock yet. It can't read scores before it has. | Wait a few seconds. If it lasts, see [Troubleshooting](../troubleshooting/#the-panel-says-getting-ready-for-a-long-time). |
| **Can't reach ESPN** | The panel is on Wi-Fi but gets no answer from ESPN, where the scores come from. | Check the internet connection. The panel keeps trying. |
| **Can't reach MLB** | The same, for a minor league baseball team, whose scores come from MLB's stats service. | Check the internet connection. The panel keeps trying, and your other teams and leagues keep updating. See [Baseball: minor leagues](../../using/minor-league-baseball/). |
| **Can't reach HockeyTech** | The same, for an AHL or ECHL team, whose scores come from HockeyTech, the leagues' own stats service. | Check the internet connection. The panel keeps trying, and your other teams and leagues keep updating. See [Hockey: AHL and ECHL](../../using/minor-league-hockey/). |
| **no update yet** at the end of the ticker | Three reads from ESPN in a row failed, and none has worked since the panel started. | Check the internet connection. |
| **no update for 12 min** at the end of the ticker | Three reads in a row failed. The score on the board is from that many minutes ago. | Check the internet connection. The board catches up once a read works. |
| **No upcoming game** | ESPN lists no next game for your team. | Nothing. Between seasons the panel shows a clock instead, below. |
| **No upcoming event** | Your team is a golf tour, and ESPN lists no tournament for it, now or ahead. | Nothing. The panel checks again every hour. See [Golf](../../using/golf/). |
| **No upcoming race** | Your team is a racing series, and ESPN lists no race for it, now or ahead. | Nothing. The panel checks again every hour. See [Racing](../../using/racing/). |
| **Looking for a live game** | In Live games, the panel is checking what's on. With one league picked, it names it, like **Looking for a live NHL game**. | Wait. |
| **No live games right now** | In Live games, nothing is being played in the leagues you picked. | Nothing. The panel shows today's later games and recent final scores, and picks up the next game when it starts. |
| **No live NFL games, showing CHI** | In Live games with nothing on, the panel shows your own team until a game starts. | Nothing. |
| **Favorites: add teams at** and an IP address, or **Favorites: add teams on the device page** | The panel is in Favorite teams with no favorites. | Add favorites on the device page, at that address, or switch to My team. See [Favorite teams](../../using/favorites/). |
| **Later today** | A card before the games still to come today, each with both logos, the start time, and the TV channel. | Nothing. |
| **Yesterday's NHL scores**, or another day and league | A card before that day's final scores. | Nothing. |
| **Next: BOS at NYR Thu 6:00 PM** | No game is left today. This is the next one. | Nothing. |
| A clock, with **Next:** and a date, or only the date | Your team is between seasons. The clock is in your team's colors, or gray with no team picked. A golf tour's clock is green and a racing series' is red. Under it is the next game, event, or race once it's on the schedule. | Nothing. See [Brightness and the clock](../../using/brightness-and-clock/). |
| A clock, with **No upcoming PGA Tour event**, **No upcoming LPGA Tour event**, **No upcoming Formula 1 race**, or **No upcoming NASCAR Cup Series race** in the ticker | Your team is a golf tour or a racing series, its season is over, and ESPN hasn't listed the next event or race yet. | Nothing. See [Golf](../../using/golf/) and [Racing](../../using/racing/). |
| **Postponed**, **Canceled**, or **Suspended** | The game ended without being played out. A canceled or postponed golf tournament or race shows its name and **Canceled** or **Postponed**. | Nothing. |
| **Sat TBD** | ESPN hasn't set the game's start time yet. | Nothing. The time shows once ESPN has it. |
| **Today TBD** for a minor league team | Game 2 of a minor league doubleheader, which has no start time until it starts. | Nothing. See [Baseball: minor leagues](../../using/minor-league-baseball/). |
| **Open 192.168.1.50 \| gameday-2f6a70.local** at the start of the ticker | The panel started or joined Wi-Fi, and these are its IP address and `.local` name. It goes after 30 seconds. It also runs under a message that fills the board, like **Getting ready** or **Can't reach ESPN**, which otherwise has no ticker. | To open the device page, type either one into a browser on the same Wi-Fi, the `.local` one with `http://` in front; use the IP address if your phone won't open the `.local` one. |

![Clock with the next game on a 128x64 panel](/assets/m1-pulse-clock-card-128x64.webp)

*The clock with the next game, 128x64. Between seasons the date shows in place of the day.*

With a golf tour or a racing series as your team, a tournament or a race weekend before it starts shows its name and its days, or for a race weekend the next session, in place of a matchup. See [Golf](../../using/golf/) and [Racing](../../using/racing/).

A panel with no team picked also brings the QR code that opens its device page back over the board for 13 seconds every 3 minutes, until you pick one.

An AHL or ECHL team with no small logo shows its abbreviation in a box in the logo's place. See [Hockey: AHL and ECHL](../../using/minor-league-hockey/).

## On the other displays and the second area

These show on Weather, the Flight Tracker, Stocks & Crypto, F1, or Creator Stats, on the main board or in the second area, or in the second area's ticker.

| The panel says | What it means | What to do |
| --- | --- | --- |
| **Set your home on the device page** | Weather has no home to show the weather for. | Set a home in the Weather card or the Flight Tracker card on the device page; the two share it. See [Weather](../../using/weather/). |
| **Can't reach weather data** | Weather's reads keep failing, and it has no forecast to show. | Check the internet connection. The panel keeps trying. |
| **Set your location on the device page** | The Flight Tracker has no home to look for planes around. | Set a home in the Flight Tracker card on the device page. See [Flight Tracker](../../using/flights/). |
| **Can't reach flight data** | Three reads in a row failed, and the panel has no planes from the last 3 minutes. | Check the internet connection. The panel keeps trying. |
| **Can't reach Yahoo Finance**, or **Can't reach Yahoo Finance, Kraken or Nasdaq**, in the ticker | Stocks & Crypto has no prices yet, because its reads keep failing: from Yahoo Finance, or from its backups too. | Check the internet connection. The panel keeps trying. See [Stocks & Crypto](../../using/markets/). |
| **Can't reach the F1 schedule** in the ticker | F1 can't read the season's schedule, so it has nothing to show yet. | Check the internet connection. The panel keeps trying. See [F1](../../using/f1/). |
| **Loading weather** or **Loading radar** | Weather's first forecast or radar picture is on its way. | Wait. |
| **No planes nearby**, with **Checked out to** and a distance | The Flight Tracker found nothing flying within that distance of your home. | Nothing. See [Flight Tracker](../../using/flights/). |
| **No F1 races scheduled** in the ticker | F1 read the schedule, and the next season isn't listed yet. | Nothing. See [F1](../../using/f1/). |
| **Add channels on the device page** | Creator Stats has no accounts to show. | Add your accounts in the Creator Stats card on the device page. See [Creator Stats](../../using/creator-stats/#adding-your-accounts). |
| On Creator Stats, an amber line in place of the counts, like **Needs a key**, **Key not accepted**, **Daily quota used up**, **Not found**, or **Can't reach** | That account can't be read right now. | See [When something's wrong](../../using/creator-stats/#when-somethings-wrong) for each one. |
| **Pick the second team on the device page** in the second area | The second area is set to **A second team's game**, with no team picked. | Pick one under **Shows** in the Quick settings card. See [The second area](../../using/panel-sizes/#the-second-area). |

![Set your location on the device page](/assets/m1-pulse-flights-no-location-128x64.webp)

*The Flight Tracker with no home set, 128x64.*

## When you hold the button

The button on the controller shows the panel's address and resets it. Nothing resets until you let go, and the screen says what letting go will do. See [Buttons and resets](../../using/buttons-and-resets/).

| The panel says | What it means |
| --- | --- |
| **To control it, open** and the IP address, **or scan the code**, with a QR code (on one 64x64 panel: **TO CONTROL IT, / SCAN OR OPEN** and the IP address) | You held the button for about 2 seconds. The panel's address and its code show for 20 seconds. A panel with no team yet says **To set it up, open**. |
| **Keep holding / Wi-Fi reset / in 5s**, counting down, with a bar filling | You've held it for 5 seconds. Let go now and nothing resets. |
| **Release to / reset Wi-Fi / Hold 10s to / erase all**, counting down | You've held it for 10 seconds. Let go now to reset Wi-Fi. |
| **Release to / erase all / Hold 10s to / cancel**, counting down | You've held it for 20 seconds. Let go now for a factory reset, which erases everything. |
| **Release to / cancel** | You've held it for 30 seconds. Let go now and nothing resets. |
| **Wi-Fi reset / restarting** | You let go to reset Wi-Fi. The panel restarts into setup and keeps its saved networks. |
| **Erasing all / restarting** | You let go for a factory reset. The panel erases everything and restarts into setup. |

![The address shown while the button is pressed](/assets/m1-pulse-button-address-128x64.webp)

*Held for about 2 seconds, 128x64.*

## Icons in the corner

A small icon pulsing slowly in the top right corner means the panel is holding its brightness down. Every two minutes the bottom line says why, for 15 seconds.

| You see | What it means | What to do |
| --- | --- | --- |
| An orange thermometer and **Too warm, dimming** | The panel is running hot and has dimmed itself. | Keep it out of direct sun and give it air behind it. It goes back to your brightness as it cools. |
| A red plug and **Check power supply** | The panel restarted twice in a row because its power dipped, so it keeps its brightness low. | Use the power supply that came with it, not a phone charger or a USB port. Then press **Clear** on the device page. |

More in [Troubleshooting](../troubleshooting/#the-panel-is-dim-or-shows-a-thermometer-or-plug-in-the-corner).

## Red, green, blue, and white screens

If the whole panel lights red, green, blue, and white in turn, then a white line runs down it and a screen of details ends with **Press button**, the panel is running its factory check. Press the button on the controller once. The panel says **Button OK** and goes back to normal.

## During an update

While an update installs, the panel says **Updating**, **Keep it plugged in**, and **Back in a minute** (on a single 64x64 panel, **Updating**, **Keep it plugged in**). Leave it powered. It restarts on the new version and comes back on its start-up screen (it stays dark if you turned it off with **Panel on**), or goes back to what it was showing if the install doesn't go through. The device page shows how the update is going, and a bar at its top with **Install** whenever an update is out. See [Updates](../../using/updates/).

<div class="grid" markdown>

<figure markdown="span">
![Updating on one 64x64 panel](/assets/m1-pulse-updating-64x64.webp)
<figcaption>One panel, 64x64</figcaption>
</figure>

<figure markdown="span">
![Updating: keep it plugged in](/assets/m1-pulse-updating-128x64.webp)
<figcaption>Wide, 128x64</figcaption>
</figure>

</div>

*Updating, with the words across the whole screen.*

On three or four panels in a row, Apollo, the Apollo Automation dog, sits at the left end, beside the words, while it updates. On two rows of two he sits in the middle of the top half, with the words under him. On 128x64 and 64x64 panels the words keep the whole screen, as above.

<div class="grid" markdown>

<figure markdown="span">
![Updating on a 2x2 panel](/assets/m1-pulse-updating-128x128.webp)
<figcaption>Two rows of two, 128x128</figcaption>
</figure>

<figure markdown="span">
![Updating across four panels](/assets/m1-pulse-updating-256x64.webp)
<figcaption>Four panels, 256x64</figcaption>
</figure>

</div>

*Updating with Apollo above or beside the words.*

| The device page says | What it means |
| --- | --- |
| **Update available** and a version | A newer release is out, or a newer beta with **Follow beta** on. Press **Install** to install it. |
| **Installing** and a version | The update is running. Keep the panel powered. The page reconnects when the panel is back. |
| **You're up to date** | The panel has the latest release, or the latest beta with **Follow beta** on. |
| **You're ahead of the latest release** and a version | The panel runs a newer version than the latest release, like a beta. Nothing to install. Once the next release is out, the page offers it. |
| **You're ahead of the latest beta** and a version | With **Follow beta** on, the panel runs a newer version than the latest beta, like a release that came out after that beta. It waits for a beta of the next release. Nothing to install. |
| **The update to** a version **didn't take and the panel went back to** another | The new version crashed as it started, so the panel went back to the one it had. It won't install that version on its own again. **Install** tries it again. See [Troubleshooting](../troubleshooting/#the-device-page-says-an-update-didnt-take). |
| **Could not reach the update server. Try again in a minute.** | After you tap **Check for updates**, the check didn't get an answer. |
| **Not checked yet** | The panel hasn't checked for updates since it started. It checks a few seconds after its clock is set, or tap **Check for updates**. |

![The Firmware box with an update ready](/assets/m1-pulse-page-firmware.png)

*The Firmware box with an update ready. The release notes are a sample.*
