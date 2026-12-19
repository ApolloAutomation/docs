---
title: "Golf: PGA Tour and LPGA Tour (Apollo Automation Pulse)"
description: "Put a golf tour's leaderboard on the panel as a display of its own and follow up to four golfers, or follow the PGA Tour or the LPGA Tour like a team: this week's tournament, the next event between tournaments, and a clock between seasons."
---
# Golf: PGA Tour and LPGA Tour (Apollo Automation Pulse)

There are two ways to have golf on the panel:

- **The Golf display**: a tour's leaderboard on a page of its own, which can fill the panel, with up to four golfers you follow wherever they stand. Your team stays as it is. See [The Golf display](#the-golf-display).
- **A tour as your team**, in **My team**, the way the rest of this page describes, with the scoreboard's ticker and Home Assistant's **Game Status**. See [Following a tour](#following-a-tour).

## The Golf display

The Golf display shows the PGA Tour or the LPGA Tour on the board or in the [second area](../panel-sizes/#the-second-area), whatever team you follow, the way the [F1 display](../f1/) shows Formula 1. During a tournament it shows the leaderboard and the golfers you follow. Between tournaments it shows the next event and the last winner. It needs no account, sign-up, or key.

### Turning it on

On the device page, at the top of **Quick settings**, the **On the panel** row has a button for each display. Tap **Golf**, and the panel shows it at once, with no restart. Tap **Scoreboard** to go back. The row works from the Clock page too, and moves the panel off it.

![The On the panel row in Quick settings](/assets/m1-pulse-page-on-the-panel.png)

*The On the panel row, with Golf on the panel.*

Under the row, **Golf card** opens the Golf card and scrolls to it. The card has the same button, **Show now**, and while Golf is on the panel, **Back to Scoreboard**. **Showing** in the Panel card lists **Golf** too.

The **Golf** card, after the Panel card, holds Golf's settings:

| Setting | What it does |
| --- | --- |
| The line under the description | What the panel has, like "TOTO Japan Classic: Round 3. On the panel now.", "Nothing on this week. Next: Charles Schwab Cup Championship, Nov 12.", or "Can't reach the golf scores right now. The panel keeps trying." |
| **Show now**, **Back to Scoreboard** | Puts Golf on the board, or the scoreboard back. |
| **Second area**: **Show there** | On two rows of two and three or four panels in a row: puts Golf in the second area while the board shows something else. |
| **Tour** | **PGA Tour**, where it starts, or **LPGA Tour**. A change starts the leaderboard over from the new tour and keeps the golfers you follow. |
| **Animations** | Celebrations across the panel and a small green beside the cards. See [Animations](#animations). Its **Try it** buttons play each one now. |
| **Golfers you follow** | Up to four, each with their place, score, and holes played while they're on the leaderboard, like "Chanettee Wannasaen T15 -8 thru 14". The × stops following them. |
| **Find a golfer** | Search by name. See [Following golfers](#following-golfers). |

![The Golf card](/assets/m1-pulse-page-golf.png)

*The Golf card on the LPGA Tour, following two golfers.*

The panel reads golf only while the Golf display is on the board or in the second area. Each change shows at once.

### What it shows

The display turns through cards, depending on where the tournament is:

| When | Cards |
| --- | --- |
| During a round, and between rounds | **Leaderboard** for 20 seconds, then **Following** for 8 seconds while a golfer you follow is on the leaderboard. |
| Up to 2 days after the last round | **Final** for 15 seconds, then the leaderboard for 10 and Following for 8. |
| Before a tournament and between tournaments | **Next** for 15 seconds, then **Last event** for 10 seconds once the panel has seen a final. |

The small green in the pictures below is part of the display's [animations](#animations).

**Leaderboard.** The round on top, like "Round 3", and the tournament's name on the left of it on 128 wide. Under them six rows with the place, the last name, and the score to par, and on 128 wide the holes played, as on the [golf board](#during-a-round). A golfer you follow is in gold. When some are further down, the first of them takes the last row, with their own place, like "15".

<div class="grid" markdown>

<figure markdown="span">
![Golf display leaderboard on one 64x64 panel](/assets/m1-pulse-golf-display-live-64x64.webp)
<figcaption>One panel, 64x64</figcaption>
</figure>

<figure markdown="span">
![Golf display leaderboard with a followed golfer in the last row](/assets/m1-pulse-golf-display-live-128x64.webp)
<figcaption>128x64</figcaption>
</figure>

<figure markdown="span">
![Golf display leaderboard filling a 2x2 panel](/assets/m1-pulse-golf-display-live-128x128.webp)
<figcaption>Full screen, 128x128</figcaption>
</figure>

</div>

*The leaderboard during a round, the followed golfer in gold. Drawn by the panel's software.*

**Following.** Only the golfers you follow who are on the leaderboard, in gold, with "Following" on the left on 128 wide. The ticker has each one in full, like "Wannasaen T15 -8, today -4 thru 14, up 16": the place, the score, today's score, the holes played, and how many places they've moved.

![Golf display Following card](/assets/m1-pulse-golf-display-follow-128x64.webp)

*Following, 128x64.*

**Next.** "NEXT" and the day it starts, like "Thu", then the event's name, its days, and, before the tournament, the course and its city. A long name takes two lines.

![Golf display: the next event](/assets/m1-pulse-golf-display-next-128x64.webp)

*Next, 128x64.*

**Final** and **Last event.** The winner's name in big letters, like "HITT", the score, like "Won at -20", and places 2 to 5 with their scores, beside the winner on 128 wide. **Last event** is the same card after the 2 days. The panel keeps the last winner until it restarts, so after a restart Last event waits for the next final.

![Golf display: the final](/assets/m1-pulse-golf-display-final-128x64.webp)

*Final, 128x64.*

**Full screen on two rows of two.** With **Full screen** on, the Golf display fills all four panels, 128x128. The leaderboard has 10 rows, or 8 and a gold line under them for each golfer you follow, like "T15 Wannasaen -8 thru 14". Following spaces its rows out, and Next and Final use bigger letters. On three and four panels in a row, the rows stay 128 wide in the middle.

The ticker has the tournament as on the [golf board](#during-a-round), then "Next:" with the tour's next event once known, and on Next and Last event "Last:" with the last winner. Before the panel has read anything the board says "Golf" and the ticker "Reading the PGA Tour schedule". With no event listed or on the schedule, it says "No PGA Tour events listed". While a tournament is under way with nobody listed yet, the ticker names the event.

### Animations

While Golf is on the main board, three moments play a short pixel-art scene across the whole panel, with a caption across the top:

- **A new leader.** When someone takes the lead alone, a club swings, the ball flies to the pin, hops twice, and rolls up beside it, under **NEW LEADER** and the leader's name and score, like **GOLFER -12** in the pictures below. A tie at the top plays nothing until one golfer is ahead.
- **A birdie.** When a golfer you follow plays one more hole and gains a stroke or more on it, a putt rolls across the green and drops, the flag shakes, and the caption says **BIRDIE!**, **EAGLE!**, or, three under on a hole, **ALBATROSS!**, with their name and score. If two of their holes land in one read, or the hole and its score come in separate reads, the panel can't tell which hole it was and plays nothing.
- **The winner.** When the tournament goes final, a trophy rises into a spotlight and sparkles, under **WINNER!** and the winner's name and score.

A new leader or a birdie plays at most once every 90 seconds after the last one that played; the winner always plays, even when the winner is only settled a read after the final. Each lasts 3 to 4 seconds, then the card comes back.

<div class="grid" markdown>

<figure markdown="span">
![Golf new leader animation on a 128x64 panel](/assets/m1-pulse-golf-anim-lead-128x64.gif)
<figcaption>A new leader, 128x64</figcaption>
</figure>

<figure markdown="span">
![Golf birdie animation on a 128x64 panel](/assets/m1-pulse-golf-anim-birdie-128x64.gif)
<figcaption>A birdie, 128x64</figcaption>
</figure>

</div>

![Golf winner animation on a 2x2 panel](/assets/m1-pulse-golf-anim-win-128x128.gif)

*The winner, 128x128.*

Between them, where a card leaves room, a small scene fills it: a fairway running up to a green with a red flag waving on the pin, under the sky at the panel's time of day, and every 12 seconds a ball flies in and rolls up near the flag. It never covers words, so on a card with no room, like the leaderboard on one 64x64 panel, there is none. On three or four panels in a row it sits beside the leaderboard.

![Golf display leaderboard with the green beside it across four panels](/assets/m1-pulse-golf-display-scene-256x64.gif)

*The green beside the leaderboard, 256x64.*

Nothing plays on the first read after the panel starts, after you change the tour or who you follow, after Golf has been off the panel, or when a read comes long after the last one, so an old change never plays late. Nothing plays when Golf is only in the second area, in the [night hours](../brightness-and-clock/#night-hours), while the panel is off or dim, or while the second area shows a live game or another display that's busy. In the night hours and while the panel is off or dim the green holds still too.

**Animations** in the Golf card turns them all off, the scene too. It starts on. **Try it** under it plays each one now as a sample, its name line marked **SAMPLE**: **New leader**, **Birdie**, and **Winner**. See [The Golf and NASCAR cards](../device-page/#the-golf-and-nascar-cards).

### Following golfers

In the Golf card, type part of a name in **Find a golfer**, like "wanna" or "lydia". Accents don't matter. Tap a match to follow them, up to four. They show on the panel wherever they stand, even outside the top 10.

The search lists the golfers on ESPN's leaderboard for this week, about 20 to 25 of them, not the whole field. Someone further down shows once they're on that list. The list comes with the panel's reads, so it's empty until Golf has been on the panel once: tap **Show now** first. Between tournaments the last list stays. With no names yet, the card says "This week's field appears Wednesday."

### In the second area

On two rows of two, and three or four panels in a row, pick **Golf** under **Shows** in Quick settings, or tap **Show there** in the Golf card. On three or four panels in a row its ticker starts with a green ball. See [The second area](../device-page/#the-second-area).

### Night hours and Off or dim

In the [night hours](../brightness-and-clock/#night-hours) the clock takes the Golf display's place, and Golf comes back after them. With the **Idle display** on **Off or dim** and Golf on the board, the panel stays dark or dim: no golf event wakes it.

With [Rotate displays](../device-page/#rotate-displays) on, Golf is skipped until it has read a tournament, its next one, or the last winner, and at night it gets no turn.

### How often it reads

The leaderboard as often as the [golf board](#how-often-it-updates): every minute during a round, every 5 minutes between rounds, and less often between tournaments. The tour's schedule only after a final or with no event listed, then every 6 hours, or 15 minutes after a failed read. Both come from ESPN, and wait while ESPN turns the panel away. After three failed reads the ticker starts with "Can't reach ESPN right now". When your team is the same tour, one read serves both.

## Following a tour

You follow a golf tour the way you follow a team. Pick the **PGA Tour** or the **LPGA Tour**, and the panel shows that tour's tournament this week: its name, the round, and the top of the leaderboard. This page describes a 128x64 display and notes where a single 64x64 panel differs. See [Panel sizes and layouts](../panel-sizes/). The names and scores in its examples show the format, not real results.

On the device page, tap **Change team** and open the **Golf** tab, which holds both tours. Tap **PGA Tour** or **LPGA Tour**. Search finds them too, by their names or by "golf". In Home Assistant, the **Team** entity has **Golf: PGA Tour** and **Golf: LPGA Tour** near the end of its list, after the NHL teams.

The tour is your team in **My team**. In **Live games**, when nothing is live, the panel shows your tour the way it would show your team, with "No live NFL games, showing PGA" at the front of the ticker. See [Show: My team, Favorite teams, Live games](../modes/#when-nothing-is-live).

## Before a tournament

The board shows the tournament's name and its days, like "The RSM Classic" over "Nov 19-22". A long name is shortened to fit: a sponsor's name goes first, then a place like "in Hawaii", then a last word like "Championship", which becomes "Champ" when only one short word would be left ("PGA Champ"). On a single panel a word too long for its line is shortened, like "Int'l" for "International". The ticker carries:

- the days
- the course and city
- the purse and the TV channel, when **Pre-game odds and TV** is on
- last year's winner, as "Defending champion"

The leaderboard takes over once ESPN says the first round has started.

## During a round

The top row has the round, like "Round 3", in green. On a 128x64 display the tournament's name, shortened to fit, is on the left of it. Under it, six rows of the leaderboard:

- **Place**: a "T" marks a tie, like "T4". From 10th place on there's no room for the "T".
- **Last name**: up to 7 letters on a single panel and 11 on a 128x64 display, cut to fit. Nothing on the board scrolls but the ticker. The ticker, the device page, and Home Assistant have the whole name.
- **Score to par**: red under par, white at even ("E"), blue over par.
- **Holes played**, on a 128x64 display only: the number of holes so far this round, "F" once a player has finished it, or the tee time of a player who hasn't started, like "8:27p", in the panel's timezone.

<div class="grid" markdown>

<figure markdown="span">
![Golf leaderboard on one 64x64 panel](/assets/m1-pulse-golf-leaderboard-64x64.webp)
<figcaption>One panel, 64x64</figcaption>
</figure>

<figure markdown="span">
![Golf leaderboard during a round](/assets/m1-pulse-golf-leaderboard-128x64.webp)
<figcaption>Wide, 128x64</figcaption>
</figure>

</div>

*The leaderboard during a round. Drawn by the panel's software.*

The ticker has the tournament, the round, and the top 10, like "T1 Iwai -12 thru 7, T1 Hataoka -12 thru 4, 3 Hara -11 thru 5", then the TV channel when **Pre-game odds and TV** is on.

## Between rounds, suspensions, and playoffs

Between rounds the leaderboard stays up and the top row says "After R2". The holes column shows the next round's tee times, and the ticker says when the leaders tee off, like "Leaders tee off 1:50a".

When play stops for weather or darkness, the top row says "R2 suspended" or "R2 delayed" in amber, and the leaderboard stays as it was. A playoff for the win shows "Playoff".

## The final

The top row says "Final" in gold and the winner's name turns gold. When the panel sees the tournament end, the winner's name fills the screen with fireworks for about 7 seconds, like "JAMES WINS!". On a single 64x64 panel every burst goes off on the panel, so more of the fireworks show. On a single panel a name longer than 10 letters is cut to fit its line, like "YELLAMARAJ WINS!". The ticker says who won and at what score, like "James wins at -20", then the next four places and the tour's next event with its days.

The final stays up until ESPN moves on to the tour's next event, usually a day or two later. Then the board shows that event's name and days. If the panel can't read the tour's schedule after a final, the final stays up and the panel tries again within minutes, rather than saying there's no event to come.

A canceled or postponed tournament shows its name and "Canceled" or "Postponed".

## Between seasons

An event more than 10 days away shows as the off-season clock, in green. So does a final more than 10 days old that ESPN still lists, unless the tour's next event starts within 10 days: then the board shows that event's name and days. On a 128x64 display the next event and its days sit under the time, like "Next: Hilton Grand" over "Feb 4-7", and on a single panel the date does. The ticker says "Next:" with the event's full name and days, or "No upcoming PGA Tour event" when ESPN has nothing on the schedule yet.

If ESPN lists no event for the tour at all, the board says "No upcoming event". See [Brightness, panel on and off, and the clock](../brightness-and-clock/).

## How often it updates

Every minute while a round is being played, every 5 minutes between rounds and in the 12 hours before a tournament starts, every 30 minutes the rest of the season, and every 6 hours between seasons. **Refresh scores** on the device page reads it again right away. Each read is small, about 19 KB during a tournament.

A tournament's days are worked out in US time. In Asia and Australia they can show one day late, as a college football game with no kickoff time yet does.

## On the device page and in Home Assistant

The board on the device page shows the leaderboard too: the tournament's name, the round, and up to 10 rows with the place, the name, the score to par, and the holes played. Before a tournament it shows the days, and after a final the next event.

Home Assistant's **Game Status** reads like "TOTO Japan Classic | Round 3 | Leader: Iwai -12", "World Wide Technology Championship | Final | James wins at -20", or "The RSM Classic | Nov 19-22". It changes when the leader or their score changes, at a new round, and at the final, not on every hole. **Last Play** stays empty for golf. See [Home Assistant](../home-assistant/).

## Not there yet

A tour as your team follows the tour, not a player. Not there yet:

- Following a golfer with a tour as your team. The [Golf display](#following-golfers) follows up to four.
- A tour as a favorite. The **Golf** tab is hidden while you add a favorite. See [Favorite teams](../favorites/).
- Golf in **Live games**. Its league buttons and the **On now** tab leave golf out.
- Other tours, like the DP World Tour, the PGA Tour Champions, the Korn Ferry Tour, or LIV Golf.
- Team events and match play. The board shows them, but names like "Novak/Griffin" are cut short and the place can show as "-".
