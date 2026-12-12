---
title: "Football: NFL and college (Apollo Automation Pulse)"
description: "What the panel shows for an NFL or college football game: the next-game card, the live board, the red zone, the scoring and turnover splashes, halftime, and the final."
---
# Football: NFL and college (Apollo Automation Pulse)

NFL and college football games share one board. What you see depends on your panel size; this page describes a 128x64 display and notes where a single 64x64 panel differs. See [Panel sizes and layouts](../panel-sizes/).

## Before the game

The next-game card shows both team logos, your team on the left, with each team's abbreviation in its own color and the season records under the logos.

Before the game the board leaves the scores out, so it never reads 0-0. Where the scores go it shows the day, like "Sun", "Tomorrow", or "Sep 14", with the start time, like "4:25 PM", under it. On a single 64x64 panel the day takes the abbreviations' row and the time the scores' row. With **My team today** as the idle display, the countdown, like "in 2h 15m", takes the start time's place. A game with no date yet shows neither.

<div class="grid" markdown>

<figure markdown="span">
![Next-game card before kickoff](/assets/m1-pulse-football-pregame-128x64.webp)
<figcaption>Wide, 128x64</figcaption>
</figure>

<figure markdown="span">
![Next-game card on one 64x64 panel](/assets/m1-pulse-football-pregame-64x64.webp)
<figcaption>One panel, 64x64</figcaption>
</figure>

</div>

*The next-game card. Badges stand in for the team logos. Drawn by the panel's software.*

In My team, the **Up next** list on the device page shows your NFL or college team's next three games after the one on the board, with the opponent, the day and time, and the TV channel.

The ticker along the bottom carries:

- the game's name for bowl and playoff games, like "Rose Bowl" or "NFC Wild Card"
- the kickoff day and time in the panel's timezone, like "Sat 3:30 PM" or "Tomorrow 7:15 PM"
- the betting line, the over/under ("O/U"), and the TV network, when ESPN has them and **Pre-game odds and TV** is on
- the venue

A game whose kickoff time isn't set yet, like a college game a couple of weeks out, shows the day and "TBD", like "Sat TBD".

A ranked college team shows its rank in front of its name. Before kickoff the ticker starts with the matchup, like "#5 OSU vs #12 MICH", after the game's name when it has one. On a 128x64 board the rank sits in front of the record under the logo, like "#5 9-1", and on a single 64x64 panel in front of the abbreviation after the game, like "#5 OSU". Before the game the day of the game has that row on a single 64x64 panel, so the rank is in the ticker's matchup. Each goes in only where it fits; see [Ranks and standings](../ticker/#ranks-and-standings).

An NFL team can show its playoff seed or its place in its division or conference where its record goes, with **Standing next to pro teams** on the device page.

## During the game

At kickoff the board switches to the live scoreboard:

- **Scores** in large type in the middle.
- **The game clock and quarter** under them, like "12:34 2nd", or "OT" in overtime.
- **Down and distance** under the clock, like "3rd & 4". It turns red in the red zone.
- **Possession**: a gold line under the abbreviation of the team with the ball. The abbreviations stay in team colors.
- **Records** under each logo.
- **Timeout pips** under each logo: three bars per team, lit gold for each timeout left and dim for each one used.
- **The ticker** with the down, distance, and where the ball is, like "3rd & 4 at FIU 31", and the last play. Turn either off in the Ticker card on the device page. See [The ticker](../ticker/).

![Live football board on a 128x64 panel](/assets/m1-pulse-football-live-128x64.webp)

*Live game, 128x64. Badges stand in for the team logos.*

When the team with the ball is inside the 20, the ticker says "RED ZONE" before the down and distance. ESPN also marks extra-point tries and the moments after a score as the red zone, and the panel leaves those out, along with halftime.

When ESPN leaves a team's count out, which it does between some plays, the timeout pips keep the last count from the same half instead of dropping to zero. They start at three before kickoff and when the second half begins, including while ESPN still sends the first half's counts before the half's first play. They stay hidden when the panel can't know the count, like when ESPN leaves a count out in overtime, right after a restart mid-game, and on the final scores in Live games.

On a single 64x64 panel, the logos sit side by side with the scores under them. During play the clock takes the abbreviations' place and the gold possession line goes under the score. There is no room for records, timeout pips, or the down and distance row, so down and distance is only in the ticker.

![Live football board on one 64x64 panel](/assets/m1-pulse-football-live-64x64.webp)

*Live game on one panel, 64x64. Badges stand in for the team logos.*

On three or four panels in a row the board spreads out, with the logos at the ends and the scores and clock in the middle.

<div class="grid" markdown>

<figure markdown="span">
![Live football board across three panels](/assets/m1-pulse-football-live-192x64.webp)
<figcaption>Three panels, 192x64</figcaption>
</figure>

<figure markdown="span">
![Live football board across four panels](/assets/m1-pulse-football-live-256x64.webp)
<figcaption>Four panels, 256x64</figcaption>
</figure>

</div>

*The live board on three and four panels. Badges stand in for the team logos.*

### Field view

With **Game board** set to **Field view** in the Panel card on the device page, a game in progress shows as a field instead of the scoreboard. It starts on **Scoreboard**, and Home Assistant has it too, as **Field View**. Before the kickoff and after the final the board is the scoreboard, and so is every other sport.

The field runs left to right. Your team defends the end zone on the left, which is in its color with its letters, and the other team the one on the right, in theirs. On it:

- **The ball** where ESPN spots it, with an arrow in the color of the team with the ball, pointing the way it's going.
- **The line of scrimmage** in blue through the ball, and **the line to gain** in yellow. A goal-to-go down has no yellow line.
- **The yard lines** every 10 yards, the 50 a little brighter, with the yard numbers where the field is wide enough: along its bottom edge 128 wide, and along both edges on four panels in a row.
- **The red zone**: the 20 yards in front of the end zone the team with the ball is going for turn dark red while the ball is in them.
- **The drive**: a bar in the color of the team with the ball along the field's bottom edge, from where the drive started to the ball, and a thin line near the top for the last play's yards.

Above the field are each team's abbreviation in its color and its score, a gold line under the team with the ball, and the clock and quarter. Under it is the down and distance with where the ball is, like "2nd & 5 at BUF 6", red in the red zone, with each team's timeout pips at the ends on 128 wide and wider. After a score, at a kickoff, or during a timeout, the field shows without the ball, and the row under it gives ESPN's last play, like "Rushing Touchdown", where it fits. At halftime, and at the end of the 4th quarter and of each overtime period while the game goes on, the line score takes the field's place: each quarter's points and the total, in each team's color, until the next play. At the end of the 1st and 3rd quarters the field stays, with "End of 1st" or "End of 3rd" where the clock goes.

<div class="grid" markdown>

<figure markdown="span">
![Field view on one 64x64 panel](/assets/m1-pulse-field-view-64x64.webp)
<figcaption>One panel, 64x64</figcaption>
</figure>

<figure markdown="span">
![Field view on a 128x64 panel](/assets/m1-pulse-field-view-128x64.webp)
<figcaption>Wide, 128x64</figcaption>
</figure>

<figure markdown="span">
![Field view across four panels](/assets/m1-pulse-field-view-256x64.webp)
<figcaption>Four panels, 256x64</figcaption>
</figure>

</div>

*Field view in the Try it sample, between HOME and AWAY.*

Right after a kickoff or a punt is returned, ESPN often has the down and the spot but hasn't said who has the ball. The field then gives the ball to the team that ended the play, with the down and distance under it, like "1st & 10 at NE 30", and the gold line under that team, instead of an empty field with "Kickoff".

The ticker carries the last play (with **Last play** on in the Ticker card), the game's passing, rushing, and receiving leaders, like "ALLEN 21/34, 241 YDS, 2 TD", the drive so far, like "Drive: 7 plays, 38 yards, 1:36", and the team ESPN gives the better chance to win, like "DUKE 84% to win". Your favorite players' lines and your bets follow, as on the scoreboard.

The leaders read like the scoreboard's ticker, by last name, and **Game leaders** in the Ticker card turns them off here too, as **Live odds** does the chance to win. A favorite player among them is shown once, in the leaders' place. On the scoreboard, the ticker has the leaders and the chance to win during play as well, except while **Game details** shows them in the second area. See [The switches](../ticker/#the-switches).

Splashes and play animations show over the field as over the scoreboard, and the field comes back after them. **Try it** next to **Game board** shows the board's football game as a field for 15 seconds while it's in progress, with its real score, clock, down, and spot, then the panel goes back to what it showed. Otherwise it shows a sample marked **SAMPLE**, between made-up teams called **HOME** and **AWAY**, even when a football game is on somewhere else. It works only while the panel shows the Scoreboard page with the scoreboard on the main board; otherwise the device page says **Set Showing to Scoreboard to try it** and nothing plays. See [Panel sizes and layouts](../panel-sizes/#field-view) for each layout.

On two rows of two and on three or four panels in a row, **Game details** in the second area puts the field beside the scoreboard instead: the board stays the scoreboard, and the second area shows the field with the down and distance over it, each side's chance to win as a bar under it, the drive's plays, yards, and time, and the chance to win in each team's color, with the leaders and the drive in its own ticker. It's off unless you turn it on, it takes the place of the clock, the date, or today's scores only, and it doesn't show while the main board shows the Field view. See [The second area](../panel-sizes/#the-second-area).

![Game details as the second area shows them](/assets/m1-pulse-game-details-128x64.webp)

*Game details in a 128x64 second area, drawn with the made-up HOME and AWAY sample game.*

On three or four panels in a row, with **Game details** in the second area beside the board, its ticker holds still instead of scrolling: it shows one item at a time in small letters, a new one every few seconds, behind the team's abbreviation, in a softer, tinted color than the board's white. The board's ticker stops a few dots short of it, behind a dim divider. On two rows of two it scrolls. See [The second area's ticker](../ticker/#the-second-areas-ticker).

## Scoring splashes

When the score changes, the panel fills the screen with a splash for about 7 seconds, in the scoring team's color, with the logo of the team that scored and the points it gained:

| Score | Splash | Points |
| --- | --- | --- |
| Touchdown (6 to 8 points at once) | TOUCHDOWN, with fireworks | **+6**, or **+7** with its extra point in the same update |
| Field goal | FIELD GOAL | **+3** |
| Extra point | EXTRA POINT | **+1** |
| 2-point conversion | 2-PT | **+2** |
| Safety | SAFETY | **+2** |
| Any other score | SCORE | The points |

Two points say which they were. A play ESPN calls a safety says "SAFETY", and so do two points in the middle of a drive, when the panel last saw a team with the ball and a down to play. Two points after a touchdown say "2-PT" for the conversion, and so do two points the panel can't tell apart, since a conversion is far more common than a safety.

A touchdown gets fireworks on black with the words in the team's color. The fireworks go off around the logo and the points, above the words, so the words stay clear of them. The smaller scores flash the screen in the team's color with white words.

<div class="grid" markdown>

<figure markdown="span">
![Touchdown splash on a 128x64 panel](/assets/m1-pulse-splash-touchdown-128x64.webp)
<figcaption>Touchdown</figcaption>
</figure>

<figure markdown="span">
![Field goal splash](/assets/m1-pulse-splash-field-goal-128x64.webp)
<figcaption>Field goal</figcaption>
</figure>

</div>

*Splashes on 128x64, shown without the touchdown's fireworks. Badges stand in for the team logos.*

### Play animations

Before a touchdown's, a field goal's, an extra point's, or a two-point conversion's splash, the panel plays the score across the whole screen for about 3 seconds, in pixel art, with players in the scoring team's colors on a field under the stadium lights:

| Score | What plays |
| --- | --- |
| A passing touchdown | The quarterback drops back and throws, the ball flies across the panel, and the receiver catches it in the end zone past a diving defender. A deep pass flies higher and farther than a short one. |
| A rushing touchdown | The running back takes the handoff and runs into the end zone, past a defender who dives and misses, with another chasing him. |
| An interception, fumble, kickoff, or punt return | The returner runs the length of the field into the end zone, past a defender who dives and misses, with another chasing him. |
| A field goal | The snapper sends the ball back to the kneeling holder, who sets it down, and the kicker steps up and boots it. The ball turns end over end across the panel and through the uprights at the far end, which flash, and **IT'S GOOD!** shows under them while the kicker and holder raise their arms. On 128x64 and wider a rusher leaps at the line as the ball sails over him. On 128x64 and wider, a longer kick starts farther from the posts. |
| An extra point | The same kick, a little quicker, and on 128x64 and wider from closer in. |
| A two-point conversion | The lines meet at the goal line. On a pass the quarterback drops back and lobs it to a receiver in the end zone; on a run the back takes the handoff and dives over the pile into the end zone. Either way he holds the ball up as the end zone lights up. |
| The defense's two-point return | The defender runs it back the length of the field, as a return touchdown does, for the defense. |

<div class="grid" markdown>

<figure markdown="span">
![Rushing touchdown animation on a 128x64 panel](/assets/m1-pulse-play-run-128x64.gif)
<figcaption>Rushing touchdown, 128x64</figcaption>
</figure>

<figure markdown="span">
![Field goal animation on a 128x64 panel](/assets/m1-pulse-play-field-goal-128x64.gif)
<figcaption>Field goal, 128x64</figcaption>
</figure>

<figure markdown="span">
![Field goal animation across four panels](/assets/m1-pulse-play-field-goal-256x64.gif)
<figcaption>Field goal, 256x64</figcaption>
</figure>

</div>

*Try it samples, with SAMPLE where the score goes.*

While it plays, a caption across the top says what happened: the scorer's name when ESPN's words give it, the yards, and the kind of touchdown, like **CHASE 30 YD TD PASS** or **LAUBE 95 YD KICKOFF RETURN TD**, with an interception return as a **PICK SIX**. Under it go the scoring team's abbreviation in its color, its new score, and the points in gold, like **CIN 21 +7**. The name shows wherever it fits. On a single panel and on two rows of two that means the shorter words and a short name, like **CHASE 30 YD TD**, or **30 YD TD PASS** and **KICK RET TD** when the name doesn't fit; 128x64 and wider have room for the long words. A field goal says its yards, like **PRATER 47 YD FIELD GOAL** or **47 YD FG**, an extra point **EXTRA POINT GOOD**, or **PAT GOOD** where that doesn't fit, each with the kicker's name when there's room, like **BUTKER EXTRA POINT GOOD**, and a two-point conversion **2-PT GOOD**, or **WARD 2-PT CONVERSION GOOD** with the name when there is room, and the defense's return **DEF 2-PT** with its +2 under its own abbreviation. The caption stays clear of the goal post, and a pass or a kick flies under it.

![A touchdown: the run play, then the splash](/assets/m1-pulse-touchdown-128x64.gif)

*A touchdown's caption, then its splash, 128x64. The splash is shown without its fireworks, with a badge for the logo.*

The scoring team always runs from its own side of the board toward the end zone on the other side, so a touchdown by the team on the right runs right to left. On three or four panels in a row the play spans every panel, and on two rows of two it fills all four, with bigger players.

<div class="grid" markdown>

<figure markdown="span">
![Touchdown pass animation on one 64x64 panel](/assets/m1-pulse-play-pass-64x64.gif)
<figcaption>One panel, 64x64</figcaption>
</figure>

<figure markdown="span">
![Touchdown pass animation on a 128x64 panel](/assets/m1-pulse-play-pass-128x64.gif)
<figcaption>Wide, 128x64</figcaption>
</figure>

<figure markdown="span">
![Touchdown pass animation across four panels](/assets/m1-pulse-play-pass-256x64.gif)
<figcaption>Four panels, 256x64</figcaption>
</figure>

</div>

*The same Try it pass on each size, with SAMPLE where the score goes.*

Then the splash shows for its usual 7 seconds, fireworks and all. The panel tells the plays apart from ESPN's play type, and from the play's words when the type is missing. Only a made kick or a good two-point try plays, never a missed or blocked kick or a failed try, and a play that ends in a safety plays nothing. A touchdown and its extra point in one update play the touchdown when ESPN's latest play is the touchdown; when ESPN has already moved on to the extra point, they play the kick, captioned **TOUCHDOWN + PAT GOOD** with **+7**, and a good two-point try plays as **TOUCHDOWN + 2-PT GOOD** with **+8**. An extra point a read later plays its own short kick, never the touchdown again. A play it can't tell, like a touchdown ESPN has already replaced with the next kickoff, gets the splash on its own. **Play animations** in the Celebrations card turns them off; see [Celebrations](../device-page/#celebrations). **Try it** there plays a sample now, **Pass**, **Run**, **Return**, **Field goal**, **Extra point**, or **2-pt**, in your team's colors with the score line marked **SAMPLE**. Like the field's **Try it**, it plays only while the panel shows the Scoreboard page.

![A touchdown across four panels](/assets/m1-pulse-touchdown-256x64.gif)

*A touchdown across four panels, 256x64. The splash is shown without its fireworks, with a badge for the logo.*

![Play animations and Try it](/assets/m1-pulse-page-play-animations.png)

*Play animations and Try it on the device page.*

The logo says whose play it was, so the other side's splash leaves its abbreviation out and says only TOUCHDOWN, in their color. The other side's splashes need **Opponent scores too** in the Celebrations card. The logo is the one already on the board. If it hasn't downloaded yet, the splash shows the team's abbreviation on a badge in its colors instead, so it never waits. See [Splashes](../panel-sizes/#splashes) for where each part goes on your panel.

The panel compares each score with the one before, about every 10 seconds, so a touchdown and the extra point that land in the same update show as one TOUCHDOWN. An extra point a read later gets its own splash after the touchdown's, with the board between them. A new splash that comes while one is up takes its place.

### Turnovers

Two big plays that aren't scores get a splash too, when ESPN's last play is one:

- **INTERCEPTION**: the team that picked off the pass. On a single 64x64 panel the word breaks over two lines, "INTER-" and "CEPTION".
- **FUMBLE RECOVERY**: the team that took the ball. Only a fumble the other team recovers counts. A fumble the offense falls on never says FUMBLE RECOVERY, even when the offense runs it in for a touchdown, and neither does a muffed punt or kickoff.

Each play counts once. When ESPN fixes the words of a play it already sent, like the yards on a return, it doesn't splash again.

Both flash the screen in the color of the team that took the ball away, with its logo and no points. The other side's need **Opponent scores too**. An interception or a fumble returned for a touchdown shows as TOUCHDOWN.

### Switches, other games, and the win

Every splash on this page has its own switch in the Celebrations card, so you can keep touchdowns and turn off extra points, for example. See [Celebrations](../device-page/#celebrations).

A big play in another football game can take the board for a minute, with **Switch to big plays in other games** on. The panel checks those games about every 45 seconds, so it goes mostly by the score: 6 to 8 points are a touchdown (with its try, when both land in one check), 3 a field goal, and 1 an extra point. Other points between two checks, like a touchdown and a field goal, show as SCORE, under the **Touchdown** switch. An interception or a lost fumble switches the board only when it's still ESPN's latest play at the check. Either team's big play counts. See [Big plays in other games](../modes/#big-plays-in-other-games).

When your team wins, a victory splash with fireworks shows your logo and "WINS".

## Halftime and the final

At halftime the clock row says "Halftime" and the ticker shows both teams' records.

The panel goes by ESPN's game status and its plays. ESPN's status sometimes stays at halftime after the second half starts. Once a play from the second half comes in, the clock row shows that play's clock with "3rd" (or "3rd" alone when the play has no clock) and the down and distance stay up, instead of "Halftime" staying on the screen. The clock also comes back as soon as ESPN says a quarter has started. At halftime and at the end of the 2nd quarter, the 4th quarter, and each overtime period, the down and distance, the possession line, and the red zone color go away until the next play, since they belong to the drive that ended.

At the final the ticker says "Final" with the records. The final stays up for half an hour, then the panel moves on to your team's next game. In Live games the panel moves to another game instead, and in Favorite teams **After the final** sets how long it stays; see [Favorite teams](../favorites/).

A postponed, canceled, or suspended game shows ESPN's word for it instead of "Final", and gets no victory splash.

The records at halftime and after the final carry a college team's rank in front of its name, like "Final | #5 OSU 10-1 | MICH 8-3". With **Standing next to pro teams** set to **Seed** or **Place**, your NFL team's seed or place takes its record's place there, like "Final | DAL Seed 4 | NYG 6-7".
