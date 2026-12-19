---
title: Brightness, panel on and off, and the clock (Apollo Automation Pulse)
description: "Set the panel's brightness, turn it off and on, dim it for the night, switch between the scoreboard and the clock, and make the clock and the ticker bigger."
---
# Brightness, panel on and off, and the clock (Apollo Automation Pulse)

**Panel on** and **Brightness** are in the Quick settings card at the top of the device page, right under the board. The Panel card under it holds the rest of the settings for the screen itself: **Ticker speed**, **Showing**, **Clock size**, **Text size**, **Game board** with its **Try it** (see [Field view](../football/#field-view)), **Standing next to pro teams** (see [Ranks and standings](../ticker/#ranks-and-standings)), and **Night hours**. Home Assistant has **Panel on**, **Brightness**, and **Ticker speed** too, as **Power**, **Brightness**, and **Scroll Speed**, and **Showing**'s choice between the scoreboard and the clock page, but not the other displays. See [Showing](#showing-the-scoreboard-the-clock-or-another-display). See [Settings](../device-page/#settings).

## Brightness

**Brightness** runs from 1 (dimmest) to 255 (brightest). A new panel starts at 128. The panel keeps your setting through restarts. It can run dimmer than your setting when it's too warm or its power supply is too weak; see [Heat and power protection](#heat-and-power-protection).

![Quick settings](/assets/m1-pulse-page-quick-settings.png)

*Panel on and Brightness in Quick settings on the device page.*

A WizMote remote's brightness buttons move the same setting, a tenth of full at a time, and **NIGHT** dims the panel right down to a night level, about 8% of full. See [WizMote remote](../remote/).

## Turning the panel off and on

**Panel on** turns the panel's lights off and on. While it's off, the panel keeps following the game, so the board is up to date the moment it comes back on.

You can also turn it off and on with:

- a quick press of the boot button on the controller
- **ON** and **OFF** on a WizMote
- **Power** in Home Assistant

A few things turn a dark panel back on by themselves, since they mean someone wants to look at it: picking a team or a mode on the device page or in Home Assistant, a numbered button or **NIGHT** on the remote, and the brighter button on the remote, which brings back the brightness the panel had.

A panel you turned off stays off through a restart, an update (an overnight one included), or a crash. Plugging it in, or the power coming back after a cut, still turns it on. A panel that restarts into setup, after **Reset Wi-Fi** or with no saved network, turns on so you can see the setup screens, and so does one that can't get back on your Wi-Fi within about 30 seconds of starting, so you can see the Wi-Fi screens. Coming back from Pulse Arcade turns it on too. The update that first installs version 2026.12.6 still turns a dark panel on once.

With the **Idle display** set to **Off or dim**, the panel also goes dark, or down to its **Dim to** level, while none of the games it follows is on, and lights up again by itself when one starts. That isn't the same as **Panel on**: the switch stays on, Home Assistant still sees the panel as on, and your Brightness setting doesn't change. Pressing **ON** on the remote doesn't light a panel that's dark this way; pick another idle display, or turn **Off or dim** back off, to see it. The remote's brighter and dimmer buttons do nothing while the panel is dark or dimmed this way, so they can't change your Brightness without you seeing it; **NIGHT** still sets your Brightness to the night level. The panel stays lit while it isn't on Wi-Fi, so you can see its screens about getting connected. See [When nothing is on: the idle display](../modes/#when-nothing-is-on-the-idle-display).

With a display on the main board, that display decides what lights the panel: an F1 session, a market you listed opening, a plane nearby, or a National Weather Service warning or watch for Weather, or a NASCAR race on for NASCAR. Golf and [Creator Stats](../creator-stats/) never light it. See [F1](../f1/), [Stocks & Crypto](../markets/), [Flight Tracker](../flights/), and [Weather](../weather/).

With a [second area](../panel-sizes/#the-second-area), **Off or dim** darkens or dims the whole panel, and the panel lights up for the second area too while its team's game is on or its final is still up, or while a big play has it. What the board shows stays as the idle display says. Today's scores aren't read while the panel is dark or dimmed this way.

## Night hours

Turn on **Night hours** in the Panel card on the device page, and set **From**, **To**, and a **Night brightness**. A panel starts with 10 PM to 7 AM and a night brightness of 20, the level the remote's **NIGHT** button uses. The hours can run past midnight. During them:

- The panel runs at the night brightness.
- It shows the idle display, with the clock in place of **Next game**, **Scores**, and **Team logo**. **Clock**, **My team today**, and **Off or dim** stay as they are. See [When nothing is on: the idle display](../modes/#when-nothing-is-on-the-idle-display).
- A game you follow still shows when it's on, at the night brightness, and the panel goes back to the idle display after its final.
- A big play in another game still shows for its stay, at the night brightness, unless **Switch to big plays in other games** is off. See [Big plays in other games](../modes/#big-plays-in-other-games).
- On two rows of two, or three or four panels in a row, the [second area](../panel-sizes/#the-second-area) shows the clock in place of today's scores and the rotation of live games. A second team's game that's on, and a big play there, still show.

If you change the brightness during the night hours, on the device page, in Home Assistant, or with the remote's brightness buttons or **NIGHT**, your change holds until the hours end, and the next night starts at the night brightness again. The night hours never change your Brightness setting itself, and **Off or dim** stays darker than the night brightness when its level is lower. The panel needs the time of day for them, so after a power cut they start once its clock is set. A restart keeps the clock, so a restart in the night hours, like an automatic update's, comes back at the night brightness, or dark with **Off or dim**. Picking a new team or mode at night doesn't end your brightness change either.

## Showing: the scoreboard, the clock, or another display

**Showing** picks what the panel shows: the **Scoreboard**, a **Clock** page, or another display, [F1](../f1/), [Stocks & Crypto](../markets/), [Flight Tracker](../flights/), [Weather](../weather/), [Golf](../golf/#the-golf-display), [NASCAR](../racing/#the-nascar-display), or [Creator Stats](../creator-stats/). The scoreboard is the page that follows your games; the clock page is a plain clock for when you want one. Home Assistant has the choice between the scoreboard and the clock page as **Select Page**.

With **Rotate displays** on, under **On the panel** in Quick settings, the main board moves from one display to the next by itself. The night hours and **Off or dim** still decide what shows: at night a display gets its turn only while it has something on, like an F1 session, and the clock shows otherwise; with **Off or dim**, only a display that lights the panel gets a turn, and with none the panel goes dark or dims as before. Home Assistant's **Showing** says which display the main board shows, changing with each turn, and picking one there puts it up; it shows on the panel while **Select Page** is **Scoreboard**. See [Rotate displays](../device-page/#rotate-displays).

### The off-season clock

Separate from the Clock page, the scoreboard shows a clock of its own when there's no game to follow, so the panel isn't stuck on "No upcoming game" for months between seasons:

- **In My team**, between seasons, the clock is in your team's colors. Under the time is your team's next game once it's on the schedule, like "Next: at PHI Mar 26 7:05 PM", or the date until then. Football teams get it only when ESPN lists no game at all, so a bye week never shows it; other leagues get it once the next game is more than 10 days away.
- **In My team with a golf tour or a racing series**, the clock is green for golf and red for racing. Golf gets it once the tour's next event is more than 10 days away, and racing once the next race is more than 45 days away, or after the season's last race when ESPN has no next one listed. Under the time is "Next:" and the event or race once it's on the schedule, or the date until then. See [Golf](../golf/) and [Racing](../racing/).
- **In Favorite teams**, when none of your favorites has a game scheduled, the clock is in your first favorite's colors.
- **In Live games** with no team picked, when there has been no game in the last week and none is coming, the clock is gray.

On a single 64x64 panel the date goes under the time, and the next game goes in the ticker. See [Show: My team, Favorite teams, Live games](../modes/#when-your-team-has-no-game-coming).

<div class="grid" markdown>

<figure markdown="span">
![Clock with the date on one 64x64 panel](/assets/m1-pulse-clock-card-64x64.webp)
<figcaption>One panel, 64x64</figcaption>
</figure>

<figure markdown="span">
![Clock with the next game on a 128x64 panel](/assets/m1-pulse-clock-card-128x64.webp)
<figcaption>Wide, 128x64</figcaption>
</figure>

</div>

*The clock with the next game. Between seasons the date shows in place of the day. Drawn by the panel's software.*

The same clock can stand in whenever nothing you follow is on, in season too: set the **Idle display** to **Clock**. See [When nothing is on: the idle display](../modes/#when-nothing-is-on-the-idle-display).

## Clock size and text size

**Clock size** and **Text size** in the Panel card on the device page make the clock and the ticker bigger. Each is **Normal**, where a panel starts, or **Large**, and a change shows at once, with no restart.

![The Panel card](/assets/m1-pulse-page-panel-card.png)

*The Panel card on the device page. Night hours read 22:00 and 07:00 here, and 10:00 PM and 7:00 AM in a browser set to 12-hour time.*

**Clock size** sets the game clock on the scoreboard and the time wherever the panel shows a clock: the off-season clock, the idle display's **Clock**, the second area's **Clock and date** on two rows of two or three or four panels in a row, and the **Clock** page under **Showing**. **Large** makes each bigger where it fits.

For the off-season clock, the idle display's **Clock**, and the second area's **Clock and date**, **Large** has bigger digits:

- On a 128x64 board, and in the second area on two rows of two or the right two panels of four wide, the time is half again as tall, like "12:45 PM".
- On three or four panels in a row, with the board across the whole row, its clock is twice as tall.
- On a single 64x64 panel, and in the right panel of three wide, the digits are half again as tall and **AM** or **PM** goes on a small line of its own under them.

The date and the line with your next game stay as they are.

On the **Clock** page, **Large** makes the time as big as fits across the panel: four times as tall on 128x64, on three or four panels in a row, and on two rows of two, where "09:41 PM" spans 128 columns, and twice as tall on a single 64x64 panel. The date under it, like "Mon, Nov 09", is twice as tall on 128 wide and wider, and stays as it is on a single panel, where a bigger one wouldn't fit on one line.

On the scoreboard, **Clock size** sets the game clock: the time and period during a game, like "5:21 3rd", words like "Halftime", "End of 2nd", or "Top 5th", and the countdown to the start in **My team today**. With **Large**:

- On a 128x64 board, on three or four panels in a row, and in both halves of two rows of two, the game clock is a third taller, and the logos and the records under them sit four rows higher to make room. A game in the second area gets the same.
- On a single 64x64 panel, and in the right panel of three wide, the game clock is half again as tall, where the abbreviations go.

The bigger clock never covers anything else on the board. A clock that would run into the records, the logos, the scores, the situation row, or the bases stays at the normal size until it fits again. On a 128x64 board the records slide toward the edges when that makes room. There a clock like "9:59 2nd" or "Halftime" is bigger beside records of up to 6 characters, like a hockey team's "10-3-1", and a longer one like "12:04 2nd" or "End of 2nd" is bigger beside shorter records, like "15-3". On three or four panels in a row the longer ones fit beside any record. A ranked team's rank shows in front of its record when it still fits beside the bigger clock, and your team's seed or place gets shorter to let the bigger clock fit, like "1st" for "1st NFCE". On a single panel with **Text size** set to **Large**, baseball's inning stays at the normal size all game, since the tail of the p in "Top" has no room above the scores. A golf or racing leaderboard doesn't change. See [Panel sizes and layouts](../panel-sizes/#what-each-layout-shows) for where each part goes.

**Text size** sets the ticker; see [Text size](../ticker/#text-size).

## Heat and power protection

The panel holds its brightness down by itself when it gets too warm or its power supply can't keep up, and says so on the screen.

**Too warm.** If the controller's chip reaches 75 C, in a sunny window or a closed cabinet for example, the panel dims itself a step at a time: to 70%, then 45%, then 25% of your brightness, one step every two minutes while it stays hot. At 85 C it goes straight to 25%. A small thermometer pulses slowly in the top right corner, and every two minutes the bottom line says **Too warm, dimming** in orange for 15 seconds. Once the chip is back under 70 C, the panel steps back up every five minutes until it's at your brightness again. Keep it out of direct sun and give it some air behind it.

**Weak power supply.** If the panel restarts twice in a row because its power dipped, as on a phone charger or a supply too weak for it, it holds its brightness at no more than about a quarter of full so it stays on. It keeps that cap through restarts until you clear it. A small plug pulses slowly in the top right corner, and every two minutes the bottom line says **Check power supply** in red for 15 seconds. Use the power supply that came with the panel, not a phone charger or a USB port, then press **Clear** in the notice on the device page.

If both happen at once, the panel shows the power warning.

The device page says the same in a notice under the board, **Too warm, dimming** or **Check the power supply**. Under **Diagnostics** in the Device card it shows the chip temperature and how many times a power dip has restarted the panel. See [The device page](../device-page/#diagnostics).
