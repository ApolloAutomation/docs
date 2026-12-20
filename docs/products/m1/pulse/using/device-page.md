---
title: The device page (Apollo Automation Pulse)
description: "The web page your panel serves: a live copy of the board, quick settings, the team chooser, every setting, favorite players, bets and props, the other displays' cards, and firmware updates."
---
# The device page (Apollo Automation Pulse)

Every panel serves its own web page. Open it in a browser on any phone or computer on the same Wi-Fi, at the IP address the panel shows when it starts, like `192.168.1.50`, or point your phone's camera at the QR code beside it. The panel's name works too, typed with `http://` in front (your panel's six characters, like `http://gameday-2f6a70.local`), on phones and computers that open `.local` names. Hold the button on the controller for about 2 seconds and the panel shows them again. See [Wi-Fi](../wifi/) for more on the address.

The page's heading says **Apollo Automation Pulse**, with an **AP** mark, and the browser tab says **Apollo Pulse** and the panel's six characters, like `Apollo Pulse 2f6a70`, so you can tell two panels' tabs apart. Under the heading, in small type, is the panel's name, like `Apollo Automation Pulse 2f6a70`.

![The device page on a computer](/assets/m1-pulse-page-home-desktop.webp){ .wide-media }

*The device page on a computer. Team logos are left out here.*

![The device page on a phone](/assets/m1-pulse-page-home-phone.png){ .phone-media }

*The same page on a phone.*

The page is plain HTML built into the firmware, so there is nothing to install and no account. It works with no internet connection except for what your browser reads itself: the team logos, from ESPN and, for minor league, AHL, and ECHL teams, from MLB and HockeyTech; the **On now** list, from ESPN and MLB; a team's roster when you add a favorite player or a player prop, from ESPN; a town or a ZIP code you look up for the home the [Flight Tracker](../flights/) and [Weather](../weather/) share, from Open-Meteo's place search; and the photo of the plane on the panel's card that the Flight Tracker card shows, with the photographer's name and a link to the photo's page, from Planespotters.net (api.planespotters.net and t.plnspttrs.net). The panel itself draws each plane and shows no photos; only this page's card does.

The line at the foot of the page has a **Help** link that opens the [Apollo Automation Pulse docs](https://apolloautomation.github.io/gameday-scoreboard-main/docs/), and a **Source code** link to the project on GitHub.

Your browser also reads the map landmarks under the radar from the Apollo Automation Pulse project's website, once each time you set the home or tap **Add landmarks**: a small file for each 4-degree square (about 440 km, 275 miles, across) around the square the home is in. Every home in a square reads the same files, so only which square the home is in leaves your browser.

## The live board

The top of the page mirrors the panel: both logos, the score, the game clock, down and distance or the count and outs, timeout pips, the ticker line, and the last play. A label above it says **UPCOMING**, **LIVE**, **FINAL**, or **NO GAME**, and bowl and playoff games show their name, like "Rose Bowl", under the score. When the panel splashes a score, the page shows the same words for a few seconds.

![The live board on the device page](/assets/m1-pulse-page-live-board.png)

*The live board at the top of the page. Team logos are left out here.*

Before the game the page's board leaves the score out and shows the day and start time, as the panel does.

While a golf tour is your team, the board shows its tournament's leaderboard in place of the two teams: the round, then up to 10 rows with the place, the name, the score to par (red under par, blue over), and the holes played. Before a tournament it shows the days, and after a final the tour's next event. See [Golf](../golf/).

While a racing series is your team, the board shows the order of the session on track or the latest one: the session, then up to 10 rows with the place, the name, the car number, and the gap. Before and between sessions it shows the next session and when it starts, and after the race the next race weekend. See [Racing](../racing/).

A ranked college team shows its rank in front of its abbreviation on the board, like "#5 OSU", and so do the Favorite teams list and the **On now** list. A college football team's Up next list shows a ranked opponent's rank too, like "@ #17 SMU". On a phone whose screen is too narrow for the rank beside the abbreviation, the board leaves it out. See [Ranks and standings](../ticker/#ranks-and-standings).

A dark team color shows lighter on the page's board, the way the panel draws it, so a black or navy abbreviation, like the Raiders' or the Cowboys', stays readable. On a phone, **UPCOMING** or **LIVE** sits above the logos instead of over the left one.

Under the board are tags for the game on it:

- **Bets**: one for each bet you typed into the **Bets** card that's on that game: the bet before the start, then whether it's **COVERING**, **NOT COVERING**, or a **PUSH**, and after the final **WON**, **LOST**, or **PUSH**. Each player prop on the game gets one too, with the player's number and **ON TRACK**, **OFF TRACK**, **HIT**, or **NOT YET**, then the result. See [Bets](../bets/) and [Player props](../bets/#player-props).
- **Favorite players**: while the game is live, one for each of your favorite players that ESPN lists among its leaders, with their stat line, like **ALLEN 21/34, 241 YDS, 2 TD**: the same line the panel's ticker shows. See [Favorite players](../favorite-players/).

When nothing is on, the board says why. When the panel has a reason of its own, the page shows the same words the panel shows, like **Can't reach ESPN**, **Can't reach MLB**, **Can't reach HockeyTech**, or **Getting ready**. Otherwise it says **No upcoming game for this team**, **No live games right now**, or **None of your favorites has a game coming up**, or, with nothing on the schedule, **No upcoming event for this tour** for a golf tour and **No upcoming race for this series** for a racing series. See [Panel messages](../../help/panel-messages/) for what the panel's own messages mean.

Three warnings can appear on the board:

- **data stale**: the panel has missed three reads from ESPN in a row, so the score may be old.
- **Wi-Fi needs a sign-in**: the panel's Wi-Fi wants a sign-in on a web page, like many hotel and dorm networks, and the panel can't sign in. It shows in place of **data stale**. An empty board says **This Wi-Fi needs a sign-in. Use a home network or a hotspot.**
- **Panel not answering since** and a time: the page can't reach the panel. The board dims until it answers again.

When the panel holds its brightness down by itself, a notice under the board says why: **Too warm, dimming**, or **Check the power supply** with a **Clear** button to press once you've fixed the supply. See [Heat and power protection](../brightness-and-clock/#heat-and-power-protection).

The dot at the top right says **live** while the page is connected to the panel and **offline** when it isn't.

When the connection drops, the page reconnects by itself: after 2 seconds, then waiting twice as long after each try that fails, up to a minute. It reconnects right away when you come back to the page, like when your phone wakes, and when the panel answers again after it couldn't be reached. A page in a tab you aren't looking at waits until you look at it. Each open page keeps one connection to the panel, which leaves the panel room for several phones and computers on the page at once.

## Follow this game

A **Follow this game** switch shows in the Quick settings card under the board while the panel shows a game Live games picked, or a favorite's game in Favorite teams, that hasn't ended. It doesn't show over your team's card or recent finals while Live games has nothing live. Turn it on to keep that game on the panel instead of moving on, and the switch reads **Following this game**. The panel goes back to switching games once the game ends, or to your favorites once its final has been up for **After the final**, or when you turn the switch off. A restart turns it off, since the panel doesn't save it. See [Live games](../modes/#follow-this-game) and [Favorite teams](../favorites/#follow-this-game).

While the panel follows a game it doesn't switch to big plays in other games, or check those games at all, except for the second area's **Rotating live games**, which keeps checking and shows big plays there. When the board is on another game's big play for a moment, the switch still shows, and the line under it says so: turning it on takes the panel straight back to the game it was showing and follows that one, not the other game. If that game has ended in the meantime, the switch doesn't show, since there's nothing left to follow. See [Big plays in other games](../modes/#big-plays-in-other-games).

## Up next

In My team, the **Up next** list shows the next three games after the one on the board, with the opponent, the day and time (in your browser's time), and the TV channel. It appears for football and soccer teams, and for minor league baseball, AHL, and ECHL teams. MLB, NBA, WNBA, men's college basketball, and NHL season schedules are too large for the panel to read, so those teams have no Up next list.

In Favorite teams, the list has one row per favorite: the live score, the final, or the next game's start time and channel. The row the panel is showing now is highlighted. **No game scheduled** means ESPN lists no game for that team. **Not checked yet** means the panel hasn't read that team from ESPN yet, for example after it starts or right after you add a favorite.

![Favorite teams mode with its Up next list](/assets/m1-pulse-page-modes-favorites.png)

*Favorite teams with its Up next list, the live game highlighted. Team logos are left out here.*

## Choosing a team

Tap **Change team** to open the team chooser. It has a search box and a **Close** button at the top, and under them a row of tabs, one per league: **NFL**, **NCAAF** (college football), **MLB**, **MiLB** (minor league baseball), **MLS**, **EPL** (Premier League), **NBA**, **WNBA**, **NCAAM** (men's college basketball), **NHL**, **AHL**, and **ECHL**, then **Golf** (the **PGA Tour** and the **LPGA Tour**) and **Racing** (**Formula 1** and the **NASCAR Cup Series**). The **MiLB** tab lists its teams under a heading for each level, and the **AHL** and **ECHL** tabs show HockeyTech's logos. ESPN has no NASCAR logo, so that tile has none. On a narrow screen the tabs wrap onto more lines, so every league and the **Close** button stay on the screen, even on a small phone. Tap a logo to follow that team, tour, or series. Search looks through every league at once.

The **Golf** tab opens with a line, "Want golf on a page of its own, without changing your team?", and a button, **Open the Golf card**, that closes the chooser and opens the [Golf card](#the-golf-and-nascar-cards). The **Racing** tab has the same for NASCAR, with **Open the NASCAR card**.

<div class="grid" markdown>

<figure markdown="span">
![Choosing a team on a phone](/assets/m1-pulse-page-team-picker-phone.png){ .phone-media }
<figcaption>The team chooser on a phone, open on the NFL. Team logos are left out here</figcaption>
</figure>

<figure markdown="span">
![Searching for a team](/assets/m1-pulse-page-team-picker-search-phone.png){ .phone-media }
<figcaption>A search for eagles finds teams in every league. Team logos are left out here</figcaption>
</figure>

</div>

The first tab, **On now**, lists today's games in every league except golf, racing, the AHL, and the ECHL, under **Live now**, **Later today**, **Final**, and **Postponed or canceled**. Its minor league games come from MLB's stats service. HockeyTech's feed doesn't answer your browser, so AHL and ECHL games aren't in it. Tap the side you want to follow. The chooser opens on **On now** when a game is live, and on your team's league otherwise. It opens within a second, even when ESPN or MLB is slow to answer your browser: if today's games haven't come in by then, it opens on your team's league, and **On now** lists them when they do. A league that hasn't answered in 5 seconds is left out of **On now**.

The same chooser adds favorites: **Add a favorite** in the Favorites card opens it, and a tap adds the team to the end of your list. The **Golf** and **Racing** tabs are hidden there, since a tour or a series can't be a favorite yet. See [Favorite teams](../favorites/). The Favorites card's hint points to the Golf and NASCAR cards instead, where you follow golfers and drivers.

**Pick a team** in the Bets card opens the chooser too, to pick the team for a new bet. The **Golf** and **Racing** tabs are hidden there as well.

**Pick a team** in the Favorite players card opens it to pick the team whose roster to choose a player from, without the **Golf** and **Racing** tabs, or **MiLB**, **AHL**, and **ECHL**, whose rosters ESPN doesn't carry.

## Settings

The page puts what you change most at the top, and folds the rest away. From the top:

1. **Quick settings**, right under the board: the **On the panel** row, **Panel on**, **Brightness**, **Follow this game** while there's a game to follow, the **Idle display**, and on three or four panels in a row or two rows of two, what the second area **Shows**.
2. The mode buttons, **My team**, **Live games**, and **Favorite teams**, with the mode's own bar under them, then the **Up next** list.
3. The cards: **Panel**, **Golf**, **NASCAR**, **Creator Stats**, **Flight Tracker**, **Weather**, **Favorites**, **Favorite players**, **Bets**, and **Stocks & Crypto**, then **Ticker**, **Celebrations**, **Remote**, **Setup**, and **Device**. On a wide screen they sit in two columns, with Ticker to Device on the right.

![Quick settings](/assets/m1-pulse-page-quick-settings.png)

*Quick settings under the board.*

Tapping the words beside a switch flips it too, not only the switch. On a phone, a setting with a description and a list or a slider puts the list or the slider under the words, so the description has the width of the screen.

Every card but Quick settings folds into its name: tap the name to open the card, and tap it again to fold it. **Flight Tracker**, **Weather**, **Ticker**, **Celebrations**, **Remote**, **Setup**, and **Device** start folded, with a few words beside the name saying what's inside, like the place the Flight Tracker watches, or **No location yet**. **Device** opens by itself when an update is out; see [The Device card](#the-device-card). **Panel** starts open, and so do **Golf**, **NASCAR**, and **Creator Stats** until you fold them. **Favorites** and **Favorite players** start open when they hold anything, with how many beside the name, like **3 of 16**, and **Bets** when it holds a bet, like **2 of 8**. Otherwise they start folded, so **Bets** holding only player props starts folded, with how many beside it, like **1 prop**. **Stocks & Crypto** starts open while the main board or the second area shows Stocks & Crypto. See [The Flight Tracker card](#the-flight-tracker-card) and [The Stocks & Crypto card](#the-stocks--crypto-card).

The page remembers which cards you opened or folded, in that browser only, so another phone or computer starts the usual way. A private window starts the usual way every time. Nothing about it is saved on the panel.

The settings, in the order the page shows them:

| Setting | What it does |
| --- | --- |
| **On the panel** (Quick settings) | A button for each display: **Scoreboard**, **F1**, **Stocks & Crypto**, **Flight Tracker**, **Weather**, **Golf**, **NASCAR**, and **Creator Stats**. A tap puts it on the panel, from the Clock page too. **Rotate displays** under it moves the board from one display to the next by itself. See [On the panel](#on-the-panel). |
| **Panel on** (Quick settings) | Turns the panel's lights on or off. |
| **Brightness** (Quick settings) | Panel brightness, 1 to 255. |
| **Follow this game** (Quick settings) | Keeps the game on the board instead of moving on. Shown while there's a game to follow. See [Follow this game](#follow-this-game). |
| **Idle display** (Quick settings) | What the panel shows while none of the games it follows is on: **Next game** (each mode's own board, what a panel starts with), **Clock**, **Scores**, **My team today**, **Off or dim**, or **Team logo** (your team's logo, big, with its name and its next game or last result). The line under it says what the choice does. See [When nothing is on: the idle display](../modes/#when-nothing-is-on-the-idle-display). |
| **Dim to** (Off or dim) | How dim the panel goes, 0 to 255. 0, what it starts at, turns the screen off; **Panel on** stays on. |
| **Shows** (Quick settings, second area) | What the second area shows, on three or four panels in a row or two rows of two. See [The second area](#the-second-area). |
| **My team**, **Live games**, **Favorite teams** | What the panel follows. See [Show: My team, Favorite teams, Live games](../modes/). |
| **Change team** | Opens the team chooser. Shown in My team. |
| Leagues (Live games) | The leagues Live games picks from. Until you pick, it follows the leagues of your team and favorites. **Back to automatic** goes back to that. |
| **Switch every** (Live games) | Moves to another game in progress after this long: **30 s**, or every minute from 1 to 30. A new panel starts at 1 minute. |
| **Take over** (Favorite teams) | How early a favorite's game takes the panel: 5 to 120 minutes before the start of the game. Starts at 15. |
| **After the final** (Favorite teams) | How long a favorite's final stays up before the playlist moves on, 30 seconds to 60 minutes. Starts at 30 seconds. |
| **Two games at once** (Favorite teams) | **Stick with the higher team** in your list, or **Alternate** between them, every 30 seconds or every 1 to 30 minutes, from the list next to it. |
| **Ticker speed** (Panel) | How fast the ticker scrolls, 1 to 10. |
| **Showing** (Panel) | The Scoreboard page, the Clock page, or another display: **F1**, **Stocks & Crypto**, **Flight Tracker**, **Weather**, **Golf**, **NASCAR**, or **Creator Stats**. See below. |
| **Clock size**, **Text size** (Panel) | **Normal**, where a panel starts, or **Large**: bigger digits for the clock, the Clock page, and the game clock during a game, like "5:21 3rd" or "Halftime", wherever they fit without touching the logos, records, scores, or the row under them, and bigger letters in the ticker. A change shows on the panel at once, with no restart. See [Clock size and text size](../brightness-and-clock/#clock-size-and-text-size). |
| **Game board** (Panel) | **Scoreboard**, where a panel starts, or **Field view**, a football game in progress drawn as a field. See below. |
| **Standing next to pro teams** (Panel) | **Record** (where a new panel starts), **Seed**, or **Place**: what your pro team shows where its record goes. See below. |
| **Night hours** (Panel) | Dims the panel overnight and shows the idle display, with the clock in place of **Scores**, **Next game**, or **Team logo**. Off unless you turn it on. |
| **From**, **To** (Night hours) | When the night hours start and end, 10 PM and 7 AM to start with. They can run past midnight. |
| **Night brightness** (Night hours) | The brightness during the night hours, 1 to 255. Starts at 20. A Brightness change during the night hours lasts until they end. See [Night hours](../brightness-and-clock/#night-hours). |
| Golf | **Show now**, the second area, **Tour**, **Animations**, and the golfers you follow. See [The Golf and NASCAR cards](#the-golf-and-nascar-cards). |
| NASCAR | **Show now**, the second area, **Animations**, and the drivers you follow. See [The Golf and NASCAR cards](#the-golf-and-nascar-cards). |
| Creator Stats | **Show now**, the second area, up to six accounts, and the YouTube key. See [The Creator Stats card](#the-creator-stats-card). |
| Flight Tracker | **Home location**, **Within**, and your own receiver. See [The Flight Tracker card](#the-flight-tracker-card). |
| Weather | The same home and **Weather warnings in the ticker**. See [The Weather card](#the-weather-card). |
| **Only today's games** (Favorites) | The Favorite teams playlist skips favorites that aren't playing today. |
| Favorites list | Up to 16 teams in priority order. Move a team up or down, or remove it. The first four are buttons 1 to 4 on a WizMote. |
| Favorite players | Up to 16 players. See [The Favorite players card](#the-favorite-players-card). |
| Bets | Up to eight bets and 16 player props you've placed. See [The Bets card](#the-bets-card). |
| Stocks & Crypto | Up to eight symbols. See [The Stocks & Crypto card](#the-stocks--crypto-card). |
| Ticker: **Down and distance** | Football: the down, yards to go, and where the ball is. |
| Ticker: **Count and at-bat** | Baseball: the count, outs, pitcher, and batter. |
| Ticker: **Match stats** | Soccer: goals, cards, possession, and shots. |
| Ticker: **Last play** | ESPN's latest play in every sport. In soccer, the latest goal or card. |
| Ticker: **Game leaders**, **Live odds**, **Other scores** | During play: the game's top stat lines, ESPN's chance to win or soccer's live line, and other live scores in the same league. See [The switches](../ticker/#the-switches). |
| Ticker: **Pre-game odds and TV** | The line, over/under, and TV channel before the start, when ESPN has them. Golf: the purse before a tournament, and the TV channel during it. Racing: the TV channel. |
| **Opponent scores too** and the celebration switches | Which splashes show. See [Celebrations](#celebrations). |
| **Discovery**, **Unpair remote** | Pairs and unpairs a WizMote remote. See [WizMote remote](../remote/). |
| Timezone (Setup) | Used for game times and the clock. The page sets it from your browser unless you choose one by hand. |
| **Show the address when the panel starts** (Setup) | After every restart: the panel's IP address and a QR code that opens this page, for about 15 seconds (on a new panel, for 45 seconds or until you pick a team), then the address in the ticker for 30 seconds. During a live game the scoreboard comes straight up, with the address in the ticker. Your router can change the address, and this is where you'll see the new one. Turn it off and a panel with a team goes straight to the scoreboard, with no address in the ticker, except once after its address has changed. A new panel still shows it. Hold the button about 2 seconds to see it again any time. |
| Matrix (Setup) | Click the picture that matches your panel: **One 64x64 panel**, **One 128x64 panel** (or two 64x64 side by side), **Three wide**, **Four wide**, or **Two rows of two**. The page asks before it restarts the panel with the new layout. See [Panel sizes and layouts](../panel-sizes/). |
| **How the rows are mounted** (Setup) | On two rows of two only: **Bottom row upside down**, **Top row upside down**, or **All upright**. Changing it restarts the panel too. See [Chain and arrange the panels](../../../setup/game-day-bigger-boards/#chain-and-arrange-the-panels). |
| **Install updates automatically** (Device) | Off unless you turn it on. Installs a new release between 3 and 5 AM, never during a game the panel follows. While it's on, the update bar and the Firmware box say **It installs on its own between 3 and 5 AM.** See [Firmware updates](../updates/). |
| **Follow beta** (Device) | Off unless you turn it on. Offers beta versions, test builds of the next release, instead of releases. See [Follow beta](#follow-beta). |
| Wi-Fi networks (Device) | The networks the panel remembers, in the order it tries them, with **Forget** for each. See [Wi-Fi](../wifi/). |

![The Panel card](/assets/m1-pulse-page-panel-card.png)

*The Panel card. Night hours read 22:00 and 07:00 here, as in a browser set to 24-hour time. One set to 12-hour time shows 10:00 PM and 7:00 AM.*

**Showing** in the Panel card lists the other displays besides the Scoreboard and Clock pages: **F1** (the [F1 display](../f1/)), **Stocks & Crypto** (your stocks and coins, see [Stocks & Crypto](../markets/)), **Flight Tracker** (the planes near your home, see [Flight Tracker](../flights/)), **Weather** (the weather at the home you set, see [Weather](../weather/)), **Golf** and **NASCAR** (see [Golf](../golf/#the-golf-display) and [Racing](../racing/#the-nascar-display)), and **Creator Stats** (your own YouTube, Bluesky, Mastodon, and GitHub accounts, see [Creator Stats](../creator-stats/)). Pick one to put it on the main board in place of the scoreboard, and **Scoreboard** to bring the games back. The board at the top of the page keeps showing your team's game, and Home Assistant keeps following it. F1's one switch is in [The F1 card](#the-f1-card); the others' settings are in [The Stocks & Crypto card](#the-stocks--crypto-card), [The Flight Tracker card](#the-flight-tracker-card), [The Weather card](#the-weather-card), [The Golf and NASCAR cards](#the-golf-and-nascar-cards), and [The Creator Stats card](#the-creator-stats-card).

Under **Idle display** a line says what the panel is doing about it now, like **Showing the clock, in the night hours, until a game you follow starts** or **The panel is dark until a game you follow starts**. The board at the top of the page keeps showing the game the mode follows, such as your team's next game, with that game's ticker under it, while the panel shows the idle display. Each change shows on the page at once and stays there while the panel takes it. With a display on the main board and **Off or dim** dark, the line names what lights the panel instead: **The panel is dark until an F1 session is on** for F1, **until a market you listed opens** for Stocks & Crypto, **until a plane comes near** for the Flight Tracker, **until the National Weather Service has a warning or a watch out for home** for Weather, and **until a NASCAR race is on** for NASCAR. Golf and Creator Stats never light it, and the line says so, like **The panel stays dark while Creator Stats is on the main board: nothing there lights it.**

**Switch every** and the time next to **Alternate** are one setting, so a change in one shows in the other. In Live games 30 seconds uses about twice the data of 1 minute, since each switch reads the leagues' games again. See [Live games](../modes/#live-games) and [Favorite teams](../favorites/#when-a-game-is-on).

Only the ticker switches for sports your panel follows are shown. Hockey, basketball, golf, and racing have no game situation line, so they have no switch of their own.

**Game board**, in the Panel card under **Text size**, is **Scoreboard**, where a panel starts, or **Field view**: a football game in progress drawn as a field, with the ball's spot, the line of scrimmage, the line to gain, the red zone, and the drive, and the scores and the clock above it. Other sports, and football before the kickoff and after the final, keep the scoreboard. A change shows on the panel at once. **Try it** next to it shows the game on the board as the Field view draws it, with its own score, clock, down, and spot, for 15 seconds while a football game is on and the Scoreboard page is up, then the panel goes back to what it showed. With no football game on, it shows a sample marked **SAMPLE** where the clock goes, between two made-up teams, **HOME** and **AWAY**, in blue and orange. A tap says **Showing the Field view on the panel**, or **Set Showing to Scoreboard to try it** while the Clock page or another display, like Weather, is on the main board. Home Assistant has the setting as **Field View**. See [Field view](../football/#field-view).

**Standing next to pro teams** sets what your pro team shows where its record goes, under its logo on a 128x64 board, in the ticker, and on this page's board, like "Seed 4" or "1st NFCE". The other team keeps its record. A minor league team always shows its record, since MLB has no seed or place for it, and so does an AHL or ECHL team, since HockeyTech has none either. It's hidden while your panel follows only college teams, minor league baseball, AHL or ECHL teams, golf, or racing. See [Ranks and standings](../ticker/#ranks-and-standings).

With three or four panels, [Bluetooth setup from Home Assistant](../wifi/#adding-a-network) is off and the panel sets up through its hotspot. The Setup card says so under the pictures.

### On the panel

At the top of Quick settings, **On the panel** has a button for each display the panel has: **Scoreboard**, **F1**, **Stocks & Crypto**, **Flight Tracker**, **Weather**, **Golf**, **NASCAR**, and **Creator Stats**. The one on the main board is lit. A tap puts that display on the board at once, the same as picking it under **Showing**, and moves the panel off its Clock page. The line under the row says what the board shows, like **What the main board shows. Tap one to switch the panel to it.**, **The panel shows its Clock page now. Tap one to put it on the panel instead.**, or **The clock is up for the night hours, and Golf comes back after them.**

Under it, **Golf card**, **NASCAR card**, and **Creator Stats card** open those cards and scroll to them, for who you follow, your accounts, and the rest of their settings.

![The On the panel row in Quick settings](/assets/m1-pulse-page-on-the-panel.png)

*The On the panel row, with Golf on the panel.*

#### Rotate displays

**Rotate displays**, under the row, moves the main board from one display to the next by itself, like Weather, then F1, then the Scoreboard. The first time you turn it on, every display is ticked, so there's nothing to set up: a display with nothing to show is skipped, like the Flight Tracker before you set a home or with no planes near, Weather with no home, Creator Stats with no accounts or only errors, or F1, Stocks & Crypto, Golf, and NASCAR before their first read. A skipped display is read again every few minutes, no more often than it reads on its own, and rejoins once it has something, like planes back overhead or the internet back after an outage. If none of them has anything, the Scoreboard stays up.

With the switch on, a list shows each display with a tick and a time: **15 seconds**, **30 seconds** (where each starts), **1 minute**, or **5 minutes**. Untick one to leave it out of the rotation. A note under a display says why it's left out now, like **Skipped: set your home on the Flight Tracker card.**, **Skipped: nothing to show right now.**, or **Already in the second area.**, or **Read just before its turn.** for one the panel hasn't read yet. An unticked display has no note.

- **A game you follow comes first.** While it's on, and through its final and anything else that keeps the scoreboard up today, like **Follow this game** or a big play in another game, rotation stops on the Scoreboard. It picks up after the game with the display after the one it left. With the second area showing the **Scoreboard**, the game is already on the panel, so the main board keeps rotating.
- **Fresh figures without extra reads.** Each display reads only as often as it does when it's up on its own, starting about 20 seconds before its turn (from the start of a 15-second turn), so its turn starts with fresh figures. One that hasn't read in time waits for the next lap, and displays not read yet take turns reading, so one that can't be reached doesn't hold up the rest.
- **A tap holds a display.** Tapping a display in the row, or picking one under **Showing** or in Home Assistant, puts it up for 5 minutes, then rotation goes on. The line under the row says **Holding Weather until 3:42 PM, then rotating again.**, with **Resume now** to go on at once. A hold doesn't light a dark panel or beat the night hours' clock, and the line says so, like **Weather is picked until 3:42 PM, but the panel stays dark: Off or dim is on.**
- **Celebrations finish.** The next display waits for a celebration or a splash on the panel to end.
- **Night hours and Off or dim still apply.** At night only a display with something on, like an F1 session or a NASCAR race, gets a turn, and with none the clock shows. With **Off or dim**, only a display that lights the panel, like planes overhead or a weather warning, gets a turn, and with none the panel goes dark or dims as usual. The panel keeps checking the others in turn, so planes coming near still light it. **Panel on** off keeps the panel dark either way.
- **The Scoreboard page only.** Rotation waits while the panel shows its Clock page, and for up to 30 seconds after a restart or a team change while the scoreboard reads; the line says **Rotation starts in a moment, once the scoreboard has read.**
- Weather starts at its first screen each turn, so a short time may not reach them all; F1 carries on through its cards by the clock. Give either **1 minute** or **5 minutes** to see more of them.

The line under the row says what the rotation does now, like **Rotating: Weather now, F1 next. Tap one to hold it for 5 minutes.**, **A game you follow is on, so the scoreboard stays up. Rotation picks up after it.**, **Night hours: the clock is up, and rotation picks up after them.**, **Nothing to show on the ticked displays, so the scoreboard is up.**, or, with none ticked, **No display is ticked, so the scoreboard is up.** Home Assistant has the switch as **Rotate Displays**, and what the main board shows as **Showing**. See [What you get in Home Assistant](../home-assistant/#what-you-get-in-home-assistant).

![Rotate displays in Quick settings](/assets/m1-pulse-page-rotate-displays.png)

*Rotate displays on, with NASCAR left out and Weather up.*

### The second area

On two rows of two, and three or four panels in a row, the Quick settings card has a part for the second area under **Idle display**, titled for where it is: **Bottom half**, **Right two panels**, or **Right panel**. One or two panels don't show it.

| Setting | What it does |
| --- | --- |
| **Shows** | **Rotating live games**, **A second team's game**, **Today's scores**, **Clock and date**, **F1**, **Stocks & Crypto**, **Flight Tracker**, **Weather**, **Golf**, **NASCAR**, or **Creator Stats**, and on three and four wide **Nothing: the board fills the row**, where those start. While the main board shows another display, **Scoreboard** puts the scoreboard here. Two rows of two starts on **Clock and date**. The line under it says what the choice does. The panel lays itself out again at once, with no restart. |
| **Second team** (A second team's game) | Opens the team chooser, without its **Golf** and **Racing** tabs; the **MiLB**, **AHL**, and **ECHL** tabs are there. For golf or NASCAR, pick **Golf** or **NASCAR** under **Shows** instead. Your own team is refused with a message. The team is kept when you pick another choice. |

**Game details**, a switch under **Shows** when it's **Rotating live games**, **A second team's game**, **Today's scores**, or **Clock and date** (where two rows of two starts), puts your football game's field in the second area while the game is on, in place of the clock, the date, or the scores. It's off unless you turn it on, and the line under it says **Showing your game's details.** while it shows. See [The second area](../panel-sizes/#the-second-area).

A line under them says what the second area shows now, like **Rotating 3 live games**, **Showing PHI's game**, **No other live games: showing the clock**, **Showing F1.**, or **Showing the scoreboard.** When the main board shows the display you picked here already, it says why the area shows the clock instead, like **The main board shows F1, so this shows the clock.** See [The second area](../panel-sizes/#the-second-area).

![Second-area settings](/assets/m1-pulse-page-second-area.png)

*The second area's settings on four panels in a row, showing today's scores.*

**Full screen**, a switch under **Shows**, appears when the panel has F1, Stocks & Crypto, the Flight Tracker, Weather, Golf, NASCAR, or Creator Stats. With it on, the display picked under **Showing** fills the whole panel, all four panels on two rows of two, instead of sharing it with the second area. **Shows** keeps its choice for when **Showing** is back on the Scoreboard or the night hours' clock is up. While the display fills the panel, the line under the switch says so, like **Flight Tracker fills the panel now: Full screen is on.** It starts off. See [Full screen](../panel-sizes/#the-second-area).

### Celebrations

The panel fills the screen with a splash when someone scores or makes a big play, in the team's color, with its logo. Your team's always show. **Opponent scores too** turns the other side's scores and big plays on or off, in every sport. A red card, overtime, and the final show either way.

The Celebrations card has a switch for each kind of splash, grouped by sport. Like the Ticker card, it shows only the sports your panel follows, and all of them before you pick anything:

| Sport | Switches |
| --- | --- |
| Football | Touchdown, Field goal, Extra point, 2-point conversion, Safety, Interception, Fumble recovery |
| Baseball | Runs, Home run, Grand slam, Walk-off |
| Hockey | Goal |
| Soccer | Goal, Penalty goal, Red card |
| Basketball | Lead change, Buzzer beater, Overtime, Final |
| Favorite players | Scores |

They all start on. The sport pages say what each one shows: [football](../football/), [baseball](../baseball/), [hockey](../hockey/), [soccer](../soccer/), and [basketball](../basketball/). A minor league team counts as baseball here. Its games get **Runs** and **Walk-off** only, since MLB's minor league scores don't say how a run scored. An AHL or ECHL team counts as hockey, and its goals splash under **Goal** like an NHL team's.

**Favorite players: Scores** shows whatever sports you follow, and names a favorite player who scores in place of the team's splash for that play. It works on its own, whatever the sport's switches and **Opponent scores too** say. See [Favorite players](../favorite-players/#the-celebration).

**Play animations**, the first switch in the card, plays a short pixel-art play across the whole panel before a touchdown's, a field goal's, an extra point's, a two-point conversion's, a home run's, or a goal's splash: the quarterback's pass flying into the end zone, the run in, the kick through the uprights, the dive over the pile, the swing and the ball over the fence, or the shot into a soccer or hockey net and a long GOOOAAALLL. The splash follows for its usual 7 seconds. It starts on, and Home Assistant has it too, as **Play Animations**. Each one has a caption across the top that says what happened and the score, like **CHASE 30 YD TD PASS** over **CIN 21 +7**. **Try it** under it plays one on the panel now, in your team's colors, with a sample caption that says what happened, **SAMPLE** in place of your team's abbreviation and score under it, and no splash, while the Scoreboard page is up: **Pass**, **Run**, **Return** (a kick return touchdown), **Field goal**, **Extra point**, **2-pt**, **Home run**, **Goal (soccer)**, or **Goal (hockey)**. Its buttons sit under its description. A tap says **Playing on the panel**. With **Showing** on the Clock page, it says **Set Showing to Scoreboard to try it** and plays nothing. While the panel is dark with **Idle display** on **Off or dim**, it says **The panel is dark now, so there's nothing to see** and plays nothing. See [Play animations](../football/#play-animations), [home runs](../baseball/#runs-home-runs-grand-slams-and-walk-offs), [soccer goals](../soccer/#goal-animation), and [hockey goals](../hockey/#goal-animation). Golf and NASCAR have their own **Animations** switch and **Try it** buttons in their cards, apart from this one. See [The Golf and NASCAR cards](#the-golf-and-nascar-cards).

![Play animations and Try it](/assets/m1-pulse-page-play-animations.png)

*Play animations and Try it in the Celebrations card.*

**Favorite teams only** keeps the big-play splashes in Live games to games with your team or one of your favorites on either side. In My team and Favorite teams the game on the board is always one of yours, so it changes nothing there. The victory splash has no switch and still shows for every game.

Three more controls under it are for big plays in other games:

| Control | What it does | Starts at |
| --- | --- | --- |
| **Switch to big plays in other games** | The panel also checks the other live games it would show, about every 45 seconds, and switches to one for its big play. In Live games that's every game in its leagues (only your team's and favorites' with **Favorite teams only** on); in My team and Favorite teams, your favorites' games. The switches above pick which big plays count, and a sport with all of them off isn't checked. A big play shows over the idle display too. Nothing is checked while you follow a game with **Follow this game**, except for the second area's **Rotating live games**. It uses more data. | On |
| **Stay on a big play** | How long the board stays on the other game before going back: 30 seconds, 1 minute, 90 seconds, 2, 3, or 5 minutes. | 1 minute |
| **Switch from my team** | Lets a favorite's big play take the board from your team's live game. Off, your team's game is never left from its start time on, and a golf tour's or a racing series' leaderboard isn't left while a round or a session is on. | Off |

See [Big plays in other games](../modes/#big-plays-in-other-games) for which games are watched and how much data it takes. With the second area on **Rotating live games**, the line under **Switch to big plays in other games** says big plays show in the second area, and **Switch from my team** is hidden, since the board stays on its game.

A splash fits 10 letters a line on a single 64x64 panel and 16 on a 128x64 panel, so the longer ones take two or three lines, like "FUMBLE" over "RECOVERY" on a single panel. See [Splashes](../panel-sizes/#splashes) for where the logo, the words, and the points go on each layout.

### Timezone

The Time line in the Setup card names the panel's timezone. While it follows your browser, opening the page from a browser in another zone moves the panel to that zone. Tap **choose manually** to pick one from the list instead; the page then leaves it alone until you tap **follow this browser**. The list covers the US zones (Eastern, Central, Mountain, Arizona, Pacific, Alaska, and Hawaii), Canada Atlantic and Newfoundland, Mexico City, UK and Ireland, Central Europe, Australia Eastern, and UTC, then Canada Pacific, Canada Mountain, Canada Central, and Canada Eastern. A new panel starts on US Central.

British Columbia, Alberta, and Manitoba no longer turn their clocks back in November, so Canada Pacific stays 7 hours behind UTC all year, Canada Mountain 6, and Canada Central 5, while Canada Eastern changes for summer like US Eastern. A panel following a browser in Canada moves to the Canadian zone with the same clock the next time the device page is opened there, and with it Weather, F1, and the Flight Tracker switch to Celsius, km/h, and kilometers. Saskatchewan's clock matches Canada Mountain all year and Yukon's Canada Pacific, so the Time line names those. Cambridge Bay, Rankin Inlet, Resolute, and Blanc-Sablon have no zone with their clock in the list, so pick one by hand there. A zone picked by hand stays until you change it.

## The Golf and NASCAR cards

The **Golf** and **NASCAR** cards come after the Panel card. They start open until you fold one, and the words beside the name say what's going on, like **LPGA Tour · following 2 · on the panel**. Each card has:

| Setting | What it does |
| --- | --- |
| The line under the description | What the panel has: the event and where it stands, like **TOTO Japan Classic: Round 3. On the panel now.**, the next event, like **Nothing on this week. Next: Charles Schwab Cup Championship, Nov 12.**, or **Can't reach the golf scores right now. The panel keeps trying.** Before the panel has read anything: **Nothing read yet: the panel reads golf while Golf is on it.** |
| **Show now** | Puts the display on the main board, and the panel back on its Scoreboard page if it's on another one. While it's there, **Back to Scoreboard** takes its place. With the **Idle display** on **Off or dim**, the line says so when the panel stays dark: golf never lights it, and NASCAR lights it while a race is on. |
| **Second area**: **Show there** | On two rows of two, and three or four panels in a row: puts the display in the second area while the main board shows something else. The second area is part of the Scoreboard page, so the panel goes back to that page if it's on another one. |
| **Tour** (Golf) | **PGA Tour** or **LPGA Tour**. |
| **Animations** | A short scene across the panel when the lead changes, when a golfer you follow makes a birdie or better, for the winner, where NASCAR's car does donuts in tire smoke, and for NASCAR's yellow flag under caution and its green and red flags, and a small green or the race's track where the cards leave room. It starts on, and the hint says what it plays. **Try it** under it plays each one now on the Scoreboard page, its name line marked **SAMPLE**: **New leader**, **Birdie** (Golf), **Winner**, and **Yellow flag**, **Green flag** and **Red flag** (NASCAR). A tap says **Playing on the panel**, and plays whether the switch is on or off. With **Showing** on the Clock page it says **Set Showing to Scoreboard to try it**, and while the panel is dark, **The panel is dark now, so there's nothing to see**; neither plays anything. See [Golf](../golf/#animations) and [Racing](../racing/#animations). |
| **Golfers you follow**, **Drivers you follow** | Up to four, each with where they stand while they're in the current event, like **Chanettee Wannasaen T15 -8 thru 14** or **#10 Ty Dillon P22 +2 laps**. The × stops following them. |
| **Find a golfer**, **Find a driver** | Type part of a name, or for NASCAR a car number like **#24**, and tap a match to follow them. Accents don't matter. The list is the names in ESPN's listing for this week, which the panel reads while the display is on it, so tap **Show now** first. With four followed, the hint says **You follow 4, the most. Remove one to add another.** |

NASCAR draws the race's track: beside the running order during a race, and in the free room of the other cards, with the next race's venue and a gold marker lapping it, or the final's cars parked in order. **Animations** off turns the track off too and brings back the full table on every size.

A line at the bottom points to the other way, a tour or series as your team: **Change team**, then the **Golf** or **Racing** tab. See [Golf](../golf/#following-a-tour) and [Racing](../racing/#following-a-series).

![The Golf card](/assets/m1-pulse-page-golf.png)

*The Golf card on the LPGA Tour, following two golfers.*

## The F1 card

With the F1 display on, its card on the device page has one switch, **Animations**. On, a drawing of the circuit sits beside the running order during a session, with the cars going round it in their team colors, and the start, flag changes, a new leader, and the winner each play a short scene across the panel. Off, the board shows the full table with full names and pit stops instead, on every size, and nothing plays. It starts on. **Try it** under it plays each scene now as a sample: **Lights out**, **New leader**, **Winner**, **Yellow flag**, **Red flag**, and **Green flag**, as the Golf and NASCAR cards' do. See [The F1 display](../f1/#animations).

## The Creator Stats card

The **Creator Stats** card comes after the NASCAR card. It starts open until you fold it, with how many accounts it has beside its name, like **4 of 6 · on the panel**. It sets up [Creator Stats](../creator-stats/):

| Setting | What it does |
| --- | --- |
| The line under the description | Where Creator Stats is, like **On the panel now.** or **The counts update only while Creator Stats is up.** |
| **Show now**, **Back to Scoreboard** | Puts Creator Stats on the main board, or the scoreboard back. |
| **Second area**: **Show there** | On two rows of two, and three or four panels in a row: puts Creator Stats in the second area while the main board shows something else. |
| **Your accounts** | Up to six, each with its service, its counts, when the panel last checked it, and in amber what's wrong, if anything. ▲ and ▼ change the order the panel shows them in; ✕ removes one. |
| **Add an account** | Pick **YouTube**, **Bluesky**, **Mastodon**, or **GitHub** under **Service**, type the account or paste a link to it, and tap **Add**. The hint shows how the panel will save it, like **Saves as @apolloautomation on YouTube**. See [Adding your accounts](../creator-stats/#adding-your-accounts). |
| **YouTube key** | Your own free key for YouTube's counts. **Save** sends it to the panel, and the line above then shows only its last 4 characters; **Remove** deletes it. **How to get a free YouTube key** opens the steps. See [Getting a YouTube key](../creator-stats/#getting-a-youtube-key). |

![The Creator Stats card](/assets/m1-pulse-page-creator-stats.png)

*The Creator Stats card with four placeholder accounts.*

## The Flight Tracker card

The **Flight Tracker** card comes after the Panel card, and after the Golf, NASCAR, and Creator Stats cards. It sets up the [Flight Tracker](../flights/):

| Setting | What it does |
| --- | --- |
| **Home location** | Type a town, a ZIP or postal code, or a latitude and longitude like **40.64, -73.78**, then tap **Find** or press Enter. A town or a code lists the places found; tap the right one. The panel keeps the latitude and longitude and the place's name. |
| **Planes near** | The spot the panel has, with **Clear** to remove it. |
| **Within** | How far from home a plane can be: 5, 10, 15, 25, 50, or 100 miles in the US and UK time zones, or 5, 10, 25, 50, 100, or 150 km elsewhere. A new panel starts at 10 miles. |
| **Your own receiver** | Optional: an ADS-B receiver on your network, then **Save**. For tar1090 its address is enough, like **192.168.1.50**; for PiAware or another receiver, its aircraft.json address, like `http://192.168.1.50/skyaware/data/aircraft.json`. Save it empty to stop using it. See [Your own receiver](../flights/#your-own-receiver). |

The line at the bottom says what the panel is doing: **Looking for planes.**, how many planes are nearby and where they came from, like **12 planes nearby, from Flightradar24.**, or **Can't reach the flight data right now.** While the Flight Tracker is off the panel it says it isn't reading planes, rather than an old count. Until you choose the Flight Tracker, it says to choose it under **Showing**; when you have and the night hours' clock is up instead, it says so.

![The Flight Tracker card](/assets/m1-pulse-page-flight-tracker.png)

*The Flight Tracker card.*

If a place can't be found, the card says so: try a town and state, or a ZIP code. If the place search can't be reached, type the latitude and longitude instead.

The home is [Weather](../weather/)'s too: setting or clearing it in either card changes both.

Under the home, both cards have a **Radar map** row for the towns, roads, and state lines drawn under the radar. Setting the home on this page, by name or by latitude and longitude, starts it: the row says **Adding map landmarks...**, usually for under a second, then what was added, like **Map landmarks added: 54 towns and cities.** Later visits show **Map landmarks: 54 towns and cities.** A home set before v2026.11.10, or from Home Assistant, has none yet: the row says **The radar can show nearby towns, roads and borders.** with an **Add landmarks** button. On the Flight Tracker card it says the flight radar shows them on four panels in a row or two rows of two, and that Weather's radar uses them too. If the files can't be read, for example with no internet connection, the row says **Couldn't load map landmarks. The radar works without them.** and offers **Try again**; it gives up after 15 seconds. Where the files have nothing near the home, like far out at sea, it says **There are no map landmarks for this area yet.** The row credits Map landmarks from [Natural Earth](https://www.naturalearthdata.com) and [GeoNames](https://www.geonames.org) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)). Your browser reads the files, not the panel, and asks only for the squares around the home's square, the same for every home in it, never the home itself; see [Weather: Your location](../weather/#your-location).

## The Weather card

The **Weather** card comes after the Flight Tracker card, when the panel has [Weather](../weather/):

| Setting | What it does |
| --- | --- |
| **Home location** | The same search as the Flight Tracker card's, for the same home: type a town, a ZIP or postal code, or a latitude and longitude, then tap **Find** or press Enter, and tap the right place. |
| **Home** | The spot the panel has, with **Clear** to remove it, from the Flight Tracker too. |
| **Weather warnings in the ticker** | Off to start. On, the National Weather Service's warnings and watches for a home in the US lead the main board's ticker whatever it shows, and the panel checks for them every 5 minutes. See [Warnings in the ticker](../weather/#warnings-in-the-ticker). |

The line at the bottom says what the panel has: **Looking up the weather.**, the weather now and where it came from, like **31°F, Cloudy, from Open-Meteo.**, with any alert and the air quality, or **Can't reach the weather right now.** While Weather is off the panel it says it isn't reading the weather. Until you choose Weather, it says to choose it under **Showing**; when you have and the night hours' clock is up instead, it says so.

![The Weather card](/assets/m1-pulse-page-weather.png)

*The Weather card.*

## The Favorite players card

The **Favorite players** card comes after the Favorites card. It lists your favorite players, up to 16, each with their team and a remove button (✕). To add one, tap **Pick a team**: your browser reads that team's roster from ESPN, and a **Player** list appears. Pick the player and tap **Add player**; the card says **Added** once the panel has them. The panel shows the player's last name in capitals, with the first initial when a teammate has the same last name (more of the first name when the initial is the same too), in at most 10 letters. If the roster can't be read, the card says so: check the internet connection of the phone or computer you're using. See [Favorite players](../favorite-players/).

## The Bets card

The **Bets** card comes after the Favorite players card. It starts open while it holds a bet, and folded while it holds none, even with player props in it; tap **Bets** to open or fold it. The number beside it says how many of the eight bets are in use. You type in bets you've placed, and the panel never connects to a sportsbook. The card lists every bet with its game and where it stands, and has a form to add one: **Pick a team**, the kind of bet (**Point spread**, **Total, over**, **Total, under**, or **Moneyline**), and the line, then **Add bet**. For a spread, tap **−** if the team is the favorite or **+** if it's the underdog, then type the points, like 3.5. The remove button (✕) takes a bet off. The panel follows bets only on games it's already reading: the game on the board, and in Favorite teams your favorites' games. See [Bets](../bets/).

The kind of bet has a fifth choice, **Player prop**. Pick the player's team, and your browser reads its roster from ESPN; or tap **Favorite players** to list only your favorite players, from every team. Then pick the player, the **Stat** (the ones for the player's sport), **Over** or **Under**, and the line, like 24.5, and tap **Add bet**. A yes prop, like an anytime touchdown, has no side or line. Minor league, AHL, and ECHL teams are left out of the chooser for a prop, since ESPN has no rosters or box scores for them. The card lists props after the bets, with the player's number so far, and the number beside the card's name counts them too, like **2 of 8 · 1 prop**. See [Player props](../bets/#player-props).

**Pick** has a third choice, first and picked for a new prop: **N+ (at least)**, for a prop like 3+ threes or 75+ rushing yards. Type the number in the bet, like 3 for 3+; the line's hint says so. See [Player props](../bets/#player-props).

## The Stocks & Crypto card

The **Stocks & Crypto** card comes after the Bets card. It lists the symbols the display shows, up to eight, each with its price and the day's change in green or red, its kind and whether its market is open, and **▲**, **▼**, and **✕** to move it or remove it. The number beside the card's name says how many are in use, like **4 of 8**, with **the starting list** while it's still SPY, AAPL, BTC, and ETH. To add one, type it under **Symbol**, like **AAPL**, **^GSPC**, or **BTC**, pick its **Kind** if it's a symbol that's both a coin and a stock, and tap **Add symbol**. The line under **Symbol** says what the panel will save before you add it, and a symbol Yahoo Finance doesn't list says so once the panel has read it. A line under the hint says when the panel is reading Kraken and Nasdaq while Yahoo Finance is out, or, when nothing listed is on them, that the prices wait for Yahoo Finance. Whether a market is open is as of now, and when the prices are more than half an hour old, because the display isn't on screen, a line says when they were read. **▲**, **▼**, and **✕** wait until the panel has made the change, so a double tap acts once. See [Stocks & Crypto](../markets/).

![The Stocks & Crypto card](/assets/m1-pulse-page-stocks-crypto.png)

*The Stocks & Crypto card with the starting list. The prices are made up.*

## The Device card

The Device card has the buttons and the details about the panel itself. It starts folded: tap **Device** to open it.

- **Refresh scores** reads your team again right away. Use it when the board looks wrong, for example after a game moved.
- **Check for updates** asks the update server now. See [Firmware updates](../updates/).

Under them: the **Firmware** box, the **Install updates automatically** and **Follow beta** switches, the Wi-Fi networks list, the panel's **Address** and **Name**, and **Diagnostics**. Under **Address**, a note says your router can give the panel a new address, that the panel shows it each time it starts lit and when you hold its button, and that reserving it in your router keeps it the same; see [The address can change](../wifi/#the-address-can-change). At the very bottom, under **Restart and reset**, sit the buttons that restart the panel. Each of them asks you to confirm first:

- **Reboot** restarts the panel. The page says it's restarting and reconnects when the panel is back.
- **Reset Wi-Fi** and **Factory reset** restart the panel into setup, so the page can't follow it. See [The boot button and resets](../buttons-and-resets/).

Just above **Restart and reset**, **Pulse Arcade** has a **Start** button beside **Can it run DOOM?**. It asks you to confirm first, then starts Pulse Arcade, the same as the button in Home Assistant, and the page says it's starting. While the arcade runs, this page can't reach the panel; it comes back by itself when Pulse does. See [Can it run DOOM?](../arcade/#from-the-device-page).

When an update is out, or one [didn't take](../updates/#an-update-that-didnt-take), the card opens by itself with the **Install** button in sight, unless you've opened or folded it yourself in that browser. While it's folded, the words beside **Device** say what needs you in it, in place of what it holds: **Update available** and the version, **Update didn't take**, **Installing** and the version, or **Weak signal**.

![The Firmware box with an update ready](/assets/m1-pulse-page-firmware.png)

*The Firmware box with an update ready. The release notes are a sample.*

When an update is out, a bar at the top of the page says so too, with **Install** and **Later**, so you don't have to scroll to this card. **Later** hides it for that version in that browser. See [Installing an update](../updates/#installing-an-update).

![An update ready at the top of the page](/assets/m1-pulse-page-update-bar.webp)

*The update bar at the top of the page.*

An install that didn't start, or failed without the panel restarting, opens the card too, and the words beside **Device** say **Update didn't install**. See [Installing an update](../updates/#installing-an-update).

### Diagnostics

**Diagnostics** helps you, or support, work out why a panel misbehaves.

- **Last restart**: why the panel last started and how long ago: **Power on**, **Restart** (one the panel asked for, like **Reboot** or a layout change), **Update**, **Crash**, **Froze (watchdog)**, **Power dip (brownout)**, or **USB reset**. When the panel has started more than once since the power came on, the line under it counts the starts.
- **Trouble since power on**: the last crash, freeze, or power dip since the panel was plugged in, and how long ago, or **None**.
- **Free memory**: how much memory the panel has left, and the largest piece of it.
- **Chip temperature**: the controller chip's temperature, and how far the panel has dimmed itself when it's too warm. At 75 C or more, the panel dims until it cools. See [Heat and power protection](../brightness-and-clock/#heat-and-power-protection).
- **Power dips**: how many times the panel has restarted because its power dipped, and **brightness capped** while it holds its brightness down for that.
- **Last ESPN read**: how the last read from ESPN went, **OK**, **No answer**, or an HTTP error like **HTTP 503**, and how long ago.
- **Last MLB read** and **Last HockeyTech read**: the same for minor league baseball, from MLB's stats service, and for the AHL and the ECHL, from HockeyTech. Each shows once the panel has read from it.
- **Last F1 read**, **Last Stocks & Crypto read**, **Last Flight Tracker read**, and **Last Weather read**: the same for each display the panel has, once it has read for that display.
- **Firmware**: the version, then **stable**, or **beta** while **Follow beta** is on, and when it was built.
- **Signal**: the Wi-Fi signal now, in dBm. Under it, a graph of the last day of signal, with a dashed line where it gets weak (below -75 dBm) and red ticks where the panel was off Wi-Fi. When the signal has been weak over the last half hour, the page says **Weak signal. Move the panel closer to the router, or the router closer to the panel.**
- **Wi-Fi drops**: how many times the panel lost its Wi-Fi in the last 24 hours, or since it started if that was less than a day ago. The line under it gives the cause of the last one, like **signal lost** or **dropped by the router**, how long ago it was, and how soon the panel was back.
- **Free PSRAM**: how much of the panel's second, larger memory is left.
- **Data used**: how much the panel has downloaded since it started, for anyone on a capped internet plan: from ESPN, from MLB and HockeyTech when it follows their teams, and what F1, Stocks & Crypto, the Flight Tracker, and Weather read.

![Diagnostics with the Signal graph](/assets/m1-pulse-page-diagnostics.png)

*Diagnostics with the Signal graph, from a sample panel.*

### Follow beta

**Follow beta** is off unless you turn it on. Beta versions are test builds of the next release, for test panels, and they can have bugs. Leave it off on a panel you use only to watch games.

With **Follow beta** on, the Firmware box and **Check for updates** show the latest beta instead of the latest release. A beta is named for a coming release plus a build number, like **v2026.11.12-beta.20**. Betas go in build order, and every beta comes before the release with its number:

- On a beta, the panel is offered each newer beta. Tap **Install**, or turn on **Install updates automatically** and it installs new betas overnight.
- On a release, the panel waits for a beta of the next release. Until one comes out, the Firmware box says **You're ahead of the latest beta**, and nothing installs. An older beta is never offered.
- Turn **Follow beta** off while on a beta and the panel stays on that beta, and the Firmware box says **You're ahead of the latest release**, until the next release comes out. Then the panel is offered that release, and installs it overnight if **Install updates automatically** is on.

Right after you flip **Follow beta**, the Firmware box says **Checking for the latest beta**, or **Checking for the latest release**, with no **Install** button, until the panel has read that list.

See [Firmware updates](../updates/#beta-versions).
