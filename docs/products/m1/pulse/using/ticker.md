---
title: The ticker (Apollo Automation Pulse)
description: "The scrolling line along the bottom of the panel: what it shows before, during, and after a game, ranks and standings, bets and favorite players, the switches that control it, its size, and its speed."
---
# The ticker (Apollo Automation Pulse)

The ticker is the line that scrolls along the bottom of the panel. It carries what doesn't fit on the board: the start time and odds before a game, the situation and the last play during it, and the result after.

## What it shows

| When | What scrolls |
| --- | --- |
| Before the game | The game's day and start time in the panel's timezone, the odds and TV channel, the venue, and each sport's extras: a bowl or playoff name in football, the probable pitchers in baseball, the playoff series in basketball and hockey, and form and the cup stage in soccer. |
| During the game | The game situation and the last play, each with its own switch. |
| At a break | Halftime in football, the hits and errors between half innings in baseball, the series or records in basketball and hockey, and the goals, cards, and stats at halftime in soccer. |
| After the final | "Final" with the records, or the sport's result line, like hits and errors in baseball or the goals in soccer. |

![The ticker scrolling under a live board](/assets/m1-pulse-ticker-128x64.gif)

*The ticker under a live game, 128x64. Badges stand in for the team logos. Drawn by the panel's software.*

A golf tour's ticker has the tournament's days and course before it, the round and the top 10 during it, and the winner and the next event after it. A racing series' ticker has the next session and when it starts, then the track, before a race weekend; the session and the top 10 with their gaps during it, and what's next between sessions; and the winner and the next race after it.

During the game, a stat line for each of your favorite players that ESPN lists among the game's leaders, like **ALLEN 21/34, 241 YDS, 2 TD** or **EDWARDS 19 PTS, 7 AST**, comes after the game's own parts. A player has a line only while they lead a category, and football, basketball, and baseball are the sports that have leaders. See [Favorite players](../favorite-players/#the-stat-line).

Bets you typed into the device page's **Bets** card go at the end of the ticker of their game while it's on the board: the bet before the start, like **BET BUF -3.5**, then **BUF -3.5 COVERING**, **NOT COVERING**, or **PUSH** during the game, and **WON**, **LOST**, or **PUSH** after the final until midnight. Each bet scrolls in green while it's covering or after it won, red while it isn't or after it lost, and gold for a push or a game called off, as on the device page. The panel never connects to a sportsbook. See [Bets](../bets/).

Player props come after the bets: the prop before the start, like **PROP ALLEN O 250.5 PASS YDS**, then the player's number so far and whether it's **ON TRACK** or **OFF TRACK**, like **ALLEN O 250.5 PASS YDS 187 ON TRACK**, or **HIT** once an over is past its line. A yes prop reads **ALLEN ANY TD NOT YET** until it's **HIT**. After the final the prop says **WON**, **LOST**, or **PUSH**, with the final number for an over or under, or **VOID**, until midnight. Props scroll in the same colors as bets, with **NOT YET** in gold. See [Player props](../bets/#player-props).

An N+ prop reads **PROP THOMAS 3+ 3PM** before the start, then its number so far with **ON TRACK** or **OFF TRACK**, and **HIT** as soon as the player reaches the number, like **THOMAS 3+ 3PM 3 HIT**. After the final it says **WON** or **LOST** with the final number, or **VOID**, and never **PUSH**.

## Ranks and standings

**College teams.** In college football and men's college basketball, a ranked team gets its rank in front of its abbreviation, like "#5 OSU". It's the rank ESPN shows next to the team, so it changes when ESPN's does. Unranked teams have none.

- Before the game the ticker starts with the matchup and the ranks, like "#5 OSU vs #12 MICH" or "FSU vs #19 SMU".
- After the final and at halftime, and in basketball between periods too, the records read "#5 OSU 9-1 | #12 MICH 8-2".
- On a 128x64 board the rank goes in front of the record under the logo, like "#5 9-1". That spot holds 7 characters, so when the two don't fit, like "#12 10-1", the record stays and the rank is left out. While the game clock shows a long break, like "End of 2nd", or the idle display's **My team today** counts down a long wait, like "in 10h 30m", the spot keeps clear of it with 6 characters, so "#16 4-1" shows "4-1" until there's room again. On three or four panels in a row the clock is far enough away that the spot always holds 7.
- On a single 64x64 panel the rank goes in front of the abbreviation, like "#5 OSU", after the game. That spot holds 6 characters, so "#12 OSU" or "#5 MICH" shows only the abbreviation. Before the game the day of the game has that row, so the rank is in the ticker's matchup only, and during play the clock has it.
- The device page shows the ranks on its board, in the **Up next** and Favorite teams lists, and in **On now**. On a phone whose screen is too narrow for the rank beside the abbreviation, the page's board leaves it out.

**Pro teams.** **Standing next to pro teams**, in the Panel card on the device page, picks what your team shows where its record goes, under its logo on a 128x64 board, in the ticker, and on the device page:

| Choice | Shows |
| --- | --- |
| **Record** | The season record, like "10-3". This is where a new panel starts. |
| **Seed** | ESPN's playoff seed, like "Seed 4". |
| **Place** | The team's place in its division, conference, or league, as ESPN gives it, cut short: "1st in NFC East" is "1st NFCE", "3rd in American Football Conference" is "3rd AFC", "2nd in Pacific Division" is "2nd Pac", "2nd in English Premier League" is "2nd EPL". |

It covers the team you follow in My team, or the favorite on the board in Favorite teams. The other team keeps its record, and in Live games and the finals rotation every team shows its record. When ESPN has no seed or place for your team, like a soccer club's seed, the record shows. A minor league team always shows its record, since MLB has no seed or place for it, and so does an AHL or ECHL team, since HockeyTech has none either. None of them has a rank. A soccer club keeps its league place on cup nights too. Under the logo there's room for 7 characters, so a longer place drops its space, like "1stNFCE", and one still too long shows only the place, like "10th". Next to a long break on the game clock, like "End of 1st", or a long wait in **My team today**'s countdown, like "in 10h 30m", the spot holds 6, so "Seed 12" reads "Seed12" and "1st NFCE" reads "1st" there. With **Clock size** set to **Large** on a 128x64 board, it holds 6 next to a shorter clock too, like "5:21 3rd" or "Halftime", to let the bigger game clock fit, unless the other team's record keeps the clock at the normal size anyway (see [Clock size and text size](../brightness-and-clock/#clock-size-and-text-size)). On three or four panels in a row it always holds 7. The panel reads the seed and place from ESPN with the team's schedule, every 6 hours.

Each sport's page has the details: [Football](../football/), [Baseball](../baseball/), [Basketball](../basketball/), [Hockey](../hockey/), [Soccer](../soccer/), [Golf](../golf/), and [Racing](../racing/).

## The switches

The Ticker card on the device page has a switch for each part. All of them start on.

| Switch | What it adds |
| --- | --- |
| **Down and distance** | Football: the down, yards to go, and where the ball is, like "3rd & 4 at FIU 31". It starts with "RED ZONE" when the team with the ball is inside the 20. |
| **Count and at-bat** | Baseball: the count, outs, pitcher, and batter. |
| **Match stats** | Soccer: goals, cards, possession, and shots. |
| **Last play** | ESPN's latest play in every sport. In soccer, the latest goal or card. A very long play is cut short. |
| **Pre-game odds and TV** | The line, over/under, and TV channel before the start, in every league, when ESPN has them. For a golf tour, the purse before a tournament and the TV channel during it. For a racing series, the TV channel, before and during a race weekend. |

These three, Down and distance, Count and at-bat, and Match stats, are the game situation for their sport. Hockey, basketball, golf, and racing have no situation line, so they have no switch of their own, and golf and racing have no last play either. The card only shows the switches for sports your panel follows, from your team, your favorites, and the leagues you picked for Live games, so turning off football's line leaves baseball's count alone.

![The Ticker card](/assets/m1-pulse-page-ticker.png)

*The Ticker card on the device page.*

With every switch off during play, or in hockey and basketball with **Last play** off, the ticker shows the game's name, a playoff series, the venue, and the TV channel, like **Hilton Coliseum | NBA TV**, so it never repeats the clock row. Only when ESPN sends none of those does it show ESPN's short status for the game, the same as the clock row, holding still when it fits.

During play the ticker never repeats what the board already shows, and it usually has more to scroll.

- On a board 128 wide or more, the down and distance has its own row under the clock, so football's **Down and distance** part says only where the ball is, like **Ball on UK 40**, or **Ball on the 50** at midfield, with **RED ZONE** before it inside the 20. On a single 64x64 panel, and in a second area one panel wide, it keeps the whole line, like "3rd & 4 at FIU 31".
- On a board 128 wide or more, baseball's count and outs are drawn beside the bases, so **Count and at-bat** gives only the pitcher and batter there. On a single 64x64 panel, and in a second area one panel wide, it starts with the count, like "2-1, 2 outs".
- In basketball, a board 128 wide or more already shows the playoff series under the clock, so the ticker leaves it out there. A second area one panel wide keeps it.
- After the situation and the last play, every live game in football, baseball, basketball, hockey, and soccer goes on with the game leaders, the live odds, and the other scores below, then the game's name, a playoff series or cup stage, the venue, and the TV channel, then your favorite players, bets, and props. A college football game with **Last play** off reads like **Ball on FIU 31 \| KOHL 21/34, 241 YDS, 2 TD \| CREEL 19 CAR, 95 YDS \| ANDERSON 7 REC, 109 YDS, 2 TD \| JXST 96% to win \| Scores: LIB 14 WKU 10 \| SHSU 7 MTSU 3 \| AmFirst Stadium \| ESPNU**.
- When the line changes during play, the ticker keeps its place on the panel instead of starting over, so the later parts, your favorite players, and your bets still come around. Only a new line shorter than what has already scrolled past starts again from its beginning.

Three more parts scroll during play, each with its own switch in the Ticker card and in Home Assistant (**Ticker Game Leaders**, **Ticker Live Odds**, and **Ticker Other Scores**). All three start on, and a panel that updates turns them on without changing its other ticker switches.

| Switch | What it adds during play |
| --- | --- |
| **Game leaders** | The game's top stat lines from ESPN, at most four. Football: the leading passer, rusher, and receiver, like **ALLEN 5/12, 43 YDS, 1 INT \| COOK III 13 CAR, 23 YDS \| HOCKENSON 2 REC, 17 YDS**. Basketball: each team's best line and its top scorer, like **BALL 14 PTS, 7 AST \| EDWARDS 19 PTS**. Baseball: each team's two best-rated players, a pitcher or a batter, like **MAHLE 6.1 IP, 0 ER, 3 H, 4 K, BB** or **HARRIS II 1-2, R, BB, SB, K**. Hockey, once someone has scored: each team's points leader and top goal scorer, like **RUST 1 G**. Soccer has none. A favorite player who leads is shown once, in the leaders' place, instead of after the game's parts. On a football board in the Field view, this switch also covers the leaders in its ticker. |
| **Live odds** | ESPN's chance to win, like **BUF 69% to win**, in football, basketball, and baseball when ESPN sends one. In soccer, the live three-way line and over/under, like **Live odds CRU +100, draw +200, SAO +330 \| O/U 1.5**. ESPN takes the betting line down once play starts in the US leagues, so the pre-game line isn't repeated, and it sends neither for hockey today. In the Field view, this switch also covers the chance to win in its ticker. |
| **Other scores** | Up to four other games in progress in the same league as the board's game, your favorites first and then the closest games, like **Scores: KC 14 LV 10 \| BUF 7 MIA 3**. |

The leaders, the live odds, and the other scores together are kept to about 120 letters: when they'd run longer, the other scores go first, a game at a time, then the third and fourth leader.

**Other scores** uses only the games the panel already follows for big plays, so it adds no reads. It needs **Switch to big plays in other games** on in the Celebrations card, with at least one big-play celebration on for the sport. In **Live games** that's every live game in your Live games leagues, or only your team's and your favorites' with **Favorite teams only** on; in **My team** and **Favorite teams**, your favorites' games. While your own team plays in My team, the panel follows other games only with **Switch from my team** on too, and never while you follow a game. A score can be a minute or two behind. When the second area shows **Live games**, its ticker already scrolls those scores, so the board's ticker leaves them out, and a second team's game in the second area is left out too. Under today's scores the second area shows finals and later games, never live ones, so the board keeps its other scores. While the second area shows **Game details**, the board's ticker leaves out the game leaders and the chance to win, which the area's ticker has.

The game clock always has its own row on the board, so it never goes in the ticker.

## Messages in the ticker

The ticker also says when something needs your attention:

- **Pick a team at** and the panel's IP address: the panel has never had a team, mode, or favorite picked. It goes away once you pick one, on the device page or from Home Assistant. The IP address is the device page's: open it in a browser on the same Wi-Fi. It's there for phones that can't open `.local` names. See [Pick your team](../../get-started/pick-your-team/).
- **no update for** and a number of minutes, or **no update yet**: the panel has missed three reads from ESPN in a row. The score may be old. It clears by itself when a read comes through.
- **Favorites: add teams at** and the panel's IP address, or **Favorites: add teams on the device page** while the panel has no address: the panel is in Favorite teams with no favorites.
- **No live games, showing** and your team, like "No live NFL games, showing DAL": Live games found nothing on, so it shows your team until a game starts. See [Show: My team, Favorite teams, Live games](../modes/#when-nothing-is-live).
- **Too warm, dimming** in orange, or **Check power supply** in red: the panel is holding its brightness down because it's too warm or its power supply is too weak. The line covers the ticker for 15 seconds every two minutes, until the panel has cooled and is back at your brightness, or until you fix the power and press **Clear** on the device page. See [Brightness, panel on and off, and the clock](../brightness-and-clock/#heat-and-power-protection).
- **Open** and the panel's IP address, then its `.local` name, like **Open 192.168.1.50 | gameday-2f6a70.local**: the panel has started or joined Wi-Fi. The line leads the ticker for 30 seconds once the address on the screen goes, or straight away when a game is live, with **Show the address when the panel starts** on, and once after the address has changed with it off. Open either address in a browser on the same Wi-Fi to get to the device page. Home Assistant's Game Status leaves it out.

For the messages that take over the whole board, see [Panel messages](../../help/panel-messages/).

## Weather warnings

With **Weather warnings in the ticker** on in the device page's Weather card, the National Weather Service's warnings and watches for your home lead the main board's ticker, in red for a warning and orange for a watch, like **Winter Storm Warning until 10a Sat**, whatever the board shows. It's off to start, and needs a home in the US. See [Weather](../weather/#warnings-in-the-ticker).

## The second area's ticker

On two rows of two, the board's ticker runs along the bottom of the top half, and the bottom half, the [second area](../panel-sizes/#the-second-area), has a ticker of its own, in bigger letters under its clock. The **Too warm, dimming** or **Check power supply** line goes along the bottom edge.

![Clock and date under the game on a 2x2 panel](/assets/m1-pulse-second-area-clock-128x128.webp)

*The second area's ticker under its clock, two rows of two, 128x128. Badges stand in for the team logos.*

The second area's ticker, on two rows of two or three or four panels in a row, never repeats the board's: under its clock, your next games, leaving out the game on the board; under today's scores, its own card's line; under a second team's game, that game's line with its bets and your favorite players' stat lines; under the rotation, the other live games' scores. It says **not updating** when its own reads keep failing, and asks for a team on the device page while **A second team's game** has none.

On three or four panels in a row, the two tickers share the bottom line, so they are kept apart. The board's ticker stops a few dots short of the second area, and a dim divider two dots wide stands in the gap between them. Only the board's ticker scrolls. The second area's ticker holds still and shows one thing at a time in small letters, at either text size, changing every few seconds. A long one is split over a few turns, keeping a team and its score, or a number and its unit, together; each later turn starts with three small dots instead of the mark, so you can tell it carries on, and a very long one is cut short. Its words are in a softer, tinted color than the board's white, and each one starts with a small mark for what the area shows: a plane for the Flight Tracker, a cloud for Weather, a rising chart for Stocks & Crypto, a checkered flag for F1, a green ball for Golf, an amber flag for NASCAR, a small pink figure of a person for Creator Stats, the team's abbreviation for a second team's game, **Scoreboard**, or **Game details**, and a ball for today's scores and the live games. Bets and player props there keep their green, red, and gold. Under the area's clock, and on two rows of two, the second area's ticker scrolls, with no mark, and the board's ticker runs its full width.

<div class="grid" markdown>

<figure markdown="span">
![The second area's ticker with a plane mark](/assets/m1-pulse-ticker-second-area-flights.webp)
<figcaption>Flight Tracker in the second area</figcaption>
</figure>

<figure markdown="span">
![The second area's ticker with the checkered flag](/assets/m1-pulse-ticker-second-area-f1.webp)
<figcaption>F1 in the second area</figcaption>
</figure>

</div>

*The bottom row on four panels, 256x64: the board's ticker, the divider, then the second area's.*

<div class="grid" markdown>

<figure markdown="span">
![Today's scores beside the game on four panels](/assets/m1-pulse-second-area-scores-256x64.webp)
<figcaption>A ball for today's scores</figcaption>
</figure>

<figure markdown="span">
![A second team's game beside the first](/assets/m1-pulse-second-area-team-256x64.webp)
<figcaption>The team's abbreviation for a second team's game</figcaption>
</figure>

</div>

*The two tickers on four panels, 256x64. Badges stand in for the team logos.*

## Text size

**Text size** in the Panel card on the device page sets the ticker's letters: **Normal**, where a panel starts, or **Large**, half again as tall. With **Large** the ticker sits four rows higher, with room for the tails of letters like y, p, and q, and the row above it moves up a little to make room: down and distance, the count, the bases and the outs, a goal or a series on a 128x64 board or wider, and the scores on a single 64x64 panel. On two rows of two, a game's ticker in the [second area](../panel-sizes/#the-second-area) grows the same way; on three or four panels in a row it keeps the small letters. A golf or racing leaderboard keeps the small letters, since its sixth row leaves no room, and the second area's ticker under its clock is in big letters at either size. **Too warm, dimming** and **Check power supply** cover the bigger ticker the same way. A change shows at once, with no restart. **Clock size**, next to it, sets the clock; see [Clock size and text size](../brightness-and-clock/#clock-size-and-text-size).

<div class="grid" markdown>

<figure markdown="span">
![Field view on a 128x64 panel](/assets/m1-pulse-field-view-128x64.webp)
<figcaption>Normal</figcaption>
</figure>

<figure markdown="span">
![Field view with Large text](/assets/m1-pulse-field-view-large-text-128x64.webp)
<figcaption>Large</figcaption>
</figure>

</div>

*Text size in the Field view, 128x64, in the Try it sample.*

## Ticker speed

**Ticker speed** in the Panel card sets how fast the ticker scrolls, from 1 (slowest) to 10 (fastest). 1 moves 8 pixels a second, about one and a half letters, and 10 moves 32, about six letters. Each step is the same amount faster than the one below it, so every setting stays readable. A new panel starts at 5, about three letters a second. The speed stays the same whatever the length of the line, so a long last play scrolls at the same pace as a short one.

A panel keeps its setting through an update. Before version 2026.10.2 every setting scrolled faster, so after updating from an older version the ticker looks slower at the same number: raise it if you'd like it quicker.
