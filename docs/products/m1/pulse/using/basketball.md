---
title: "Basketball: NBA, WNBA, and college (Apollo Automation Pulse)"
description: "What the panel shows for an NBA, WNBA, or men's college basketball game: the period and clock, the playoff series, ranks, lead changes, buzzer beaters, overtime, and the final."
---
# Basketball: NBA, WNBA, and college (Apollo Automation Pulse)

NBA, WNBA, and men's college basketball games share one board. This page describes a 128x64 display and notes where a single 64x64 panel differs. See [Panel sizes and layouts](../panel-sizes/).

## Before the game

The next-game card shows both logos, your team on the left, with the records under them. The ticker carries the tip-off day and time in the panel's timezone, the playoff series when there is one, the betting line, over/under, and TV channel when ESPN has them and **Pre-game odds and TV** is on, and the arena.

Before the game the board leaves the scores out, so it never reads 0-0. Where the scores go it shows the day, like "Sun", "Tomorrow", or "Sep 14", with the start time, like "4:25 PM", under it. On a single 64x64 panel the day takes the abbreviations' row and the time the scores' row. With **My team today** as the idle display, the countdown, like "in 2h 15m", takes the start time's place. A game with no date yet shows neither.

Basketball teams have no Up next list on the device page: their season schedules are too large for the panel to read.

A ranked men's college basketball team shows its rank in front of its name. Before tip-off the ticker starts with the matchup, like "#2 CONN vs #1 MICH", and the records after the final read "#2 CONN 34-6 | #1 MICH 37-3". On a 128x64 board the rank sits in front of the record under the logo, and on a single 64x64 panel in front of the abbreviation after the game, each only where it fits. Before the game the day of the game has that row on a single 64x64 panel, so the rank is in the ticker's matchup. See [Ranks and standings](../ticker/#ranks-and-standings).

An NBA or WNBA team can show its playoff seed or its place in its division or conference where its record goes, with **Standing next to pro teams** on the device page.

Home Assistant's **Team** list leaves men's college basketball teams out, since their 365 teams would make the list too long for one entity. Pick them on the device page. Once you do, Home Assistant's **Game Status** follows the game like any other.

## During the game

- **The clock and period** under the scores, like "1:04 4th", or "45.3 4th" in the last minute, when ESPN drops the minutes. Overtime reads "OT", then "2OT", and so on. College games play halves, so the clock reads "12:34 1st" or "12:34 2nd".
- **Breaks**: "Halftime", or "End" and the period, like "End 3rd".
- **The playoff series** on the row under the clock, like "NY lead 2-1" or "Series 2-2", when the game is a playoff game.
- **The ticker** with the last play. During a break it shows the series, or the records outside the playoffs.

![Live basketball board on a 128x64 panel](/assets/m1-pulse-basketball-live-128x64.webp)

*Live game, 128x64. Badges stand in for the team logos. Drawn by the panel's software.*

Basketball has no game situation line, so there is no ticker switch for one. **Last play** in the Ticker card turns the last play on or off. See [The ticker](../ticker/).

On a single 64x64 panel the clock takes the abbreviations' place during play. There is no room for the series row or the records.

![Live basketball board on one 64x64 panel](/assets/m1-pulse-basketball-live-64x64.webp)

*Live game on one panel, 64x64. Badges stand in for the team logos.*

## Splashes

Baskets don't splash. A game has around a hundred scoring plays, so splashing each basket would keep the screen covered. Four moments do, each with its own switch in the Celebrations card:

- **LEAD CHANGE**: the team that was behind goes ahead in the last 2 minutes of the 4th quarter (of the 2nd half in college) or in overtime. Breaking a tie doesn't count, since the team ahead before the tie may be ahead again.
- **BUZZER BEATER**, with fireworks: a basket in the last second of a period that ties the game or takes the lead. The panel reads the game about every 10 seconds, so it counts a basket when the clock stopped on it with a second or less left, or when the clock ran out and the update before showed a second or less. A basket from further out that beats the horn may get no splash. When ESPN marks the game final in the same update, a game winner at the buzzer gets this instead of the victory splash. When ESPN marks it final an update later, the buzzer beater shows first and the victory splash follows.
- **OVERTIME**: when overtime starts, and each overtime after that, even when the first update in overtime already has a basket in it.
- **FINAL**: when the game ends and your team didn't win. A win still gets the victory splash, and in Live games every final does.

When your team wins, a victory splash with fireworks shows your logo and "WINS".

Each splash stays up for about 7 seconds, and its fireworks go off around the logo, above the words.

Each of these shows a logo with its words: a lead change or a buzzer beater the logo of the team that scored, a buzzer beater with the points, like **+3**, and overtime and the final both teams' logos. The logo says whose play it was, so the other side's splash leaves its abbreviation out. The other side's lead changes and buzzer beaters need **Opponent scores too**. See [Splashes](../panel-sizes/#splashes) and [Celebrations](../device-page/#celebrations).

A late lead change or overtime in another basketball game can take the board for a minute, with **Switch to big plays in other games** on, for either team. The panel checks those games about every 45 seconds, so a buzzer beater switches it only when a check lands on the last second, and a final never does, since that game is over. See [Big plays in other games](../modes/#big-plays-in-other-games).

## The final

The ticker says "Final", or "Final/OT" after overtime, with the series or the records. The final stays up for half an hour in My team, then the panel looks up your team's next game.

![Final basketball score](/assets/m1-pulse-basketball-final-128x64.webp)

*Final, 128x64. Badges stand in for the team logos.*

A postponed, canceled, or suspended game shows ESPN's word for it and gets no victory splash.
