---
title: "Racing: Formula 1 and NASCAR Cup Series (Apollo Automation Pulse)"
description: "Put the NASCAR Cup Series on the panel as a display of its own and follow up to four drivers, or follow Formula 1 or NASCAR like a team: the race weekend's sessions and the latest one's order, the race winner, the next race between weekends, and a clock between seasons."
---
# Racing: Formula 1 and NASCAR Cup Series (Apollo Automation Pulse)

There are three ways to have racing on the panel:

- **The NASCAR display**: the NASCAR Cup Series on a page of its own, which can fill the panel, with up to four drivers you follow wherever they run. Your team stays as it is. See [The NASCAR display](#the-nascar-display).
- **The F1 display**, the same for Formula 1, with its circuit, weather, and championships. See [The F1 display](../f1/).
- **A series as your team**, in **My team**, the way the rest of this page describes, with the scoreboard's ticker and Home Assistant's **Game Status**. See [Following a series](#following-a-series).

## The NASCAR display

The NASCAR display shows the Cup Series on the board or in the [second area](../panel-sizes/#the-second-area), whatever team you follow. During a race it shows the running order, the lap, and the drivers you follow. Between races it shows the next race with a countdown and the last winner. It needs no account, sign-up, or key.

### Turning it on

On the device page, at the top of **Quick settings**, the **On the panel** row has a button for each display. Tap **NASCAR**, and the panel shows it at once, with no restart. Tap **Scoreboard** to go back. **NASCAR card** under the row opens the NASCAR card and scrolls to it. **Showing** in the Panel card lists **NASCAR** too. See [Turning on the Golf display](../golf/#turning-it-on) for a picture of the row.

The **NASCAR** card, after the Golf card, holds NASCAR's settings:

| Setting | What it does |
| --- | --- |
| The line under the description | What the panel has, like "Xfinity 500: Race lap 143/500.", "Up next: NASCAR Cup Series at Miami, Sun 8:00 PM.", or "Can't reach the NASCAR scores right now. The panel keeps trying." |
| **Show now**, **Back to Scoreboard** | Puts NASCAR on the board, or the scoreboard back. |
| **Second area**: **Show there** | On two rows of two and three or four panels in a row: puts NASCAR in the second area while the board shows something else. |
| **Animations** | Celebrations across the panel, and the race's track beside the order and where the cards leave room. See [Animations](#animations). Its **Try it** buttons play each one now. |
| **Drivers you follow** | Up to four, each with their car number and, while they're in the race, their place, laps down, and laps led, like "#10 Ty Dillon P22 +2 laps". The × stops following them. |
| **Find a driver** | Search by name or car number. See [Following drivers](#following-drivers). |

![The NASCAR card](/assets/m1-pulse-page-nascar.png)

*The NASCAR card during a race, following one driver.*

The panel reads NASCAR only while the NASCAR display is on the board or in the second area. Each change shows at once.

### What it shows

| When | Cards |
| --- | --- |
| During the race | **Running order** for 20 seconds, then **Following** for 8 seconds while a driver you follow is in it. |
| Up to 2 days after the race | **Final** for 15 seconds, then the order for 10 and Following for 8. |
| Before the race and between races | **Next** for 15 seconds, then **Last race** for 10 seconds once the panel has seen a race end. |

The track in the pictures below is part of the display's [animations](#animations).

**Running order.** The top row is a green band that lights up from the left as the laps go by, with the lap on the right, like "Lap 143/500", "White flag" with one lap to go, and, 128 wide and up, the race's name on the left, like "Martinsville". Once the race is over it shows a checkered flag. Each row has a short bar at the left in its car's maker color (Chevrolet gold, Ford blue, Toyota red), then the place and the last name, and where there's room the car number and the laps down, like "+2L". A driver you follow is in gold. When some are further back, the first of them takes the last row, with their own place, like "22".

**Cautions.** Under caution the band turns yellow with "Caution" and the lap, like "Caution L143". Where the lap would cut the race's name short, as for Martinsville on 128x64, and on one 64x64 panel, it shows just "Caution". The cars on the track run nose to tail behind the leader at half speed, with the start line blinking yellow. When the race goes green again the band does too. A red flag turns the band red with "Red flag". The Following card's track does the same, and the ticker says "yellow flag".

ESPN doesn't send NASCAR's flag, so this comes from NASCAR's own live timing feed, on the same NASCAR website the car number badges come from, with no account or key. While a race is on, the panel reads only the first part of that feed, the flag and the lap, every 30 seconds between ESPN's reads. It takes the flag only when NASCAR's lap and race length match the race ESPN shows, so another series' race on the feed isn't taken for the Cup race. When NASCAR's feed can't be reached, the panel asks less often, up to every 8 minutes, and after about 3 minutes without word from it the band goes back to the lap, even while ESPN isn't answering either. The caution has not yet been seen through a live race, so the first races may show some quirks.

![NASCAR running order under caution, the band yellow and the cars nose to tail](/assets/m1-pulse-nascar-caution-128x64.png)

*Under caution, 128x64: just "Caution", so "Martinsville" fits. Drawn by the panel's software.*

**The track beside the order.** During a race a drawing of the race's track sits beside the running order: its banked asphalt, the outside wall, the apron, a checkered start line, and on bigger layouts pit road and the stands. The leading ten cars go round it in order, each colored by its maker. The leader is outlined white, and a driver you follow in gold, blinking. A followed driver outside the top ten takes the last car on the track, as they take the last row. The cars show the order, not where each car really is: ESPN sends no gaps for NASCAR, so the leader runs a little clear, then a pack, then the rest. In the night hours and while the panel is off or dim they hold still behind the start line, and after the race they park there in finishing order. On a small track only as many cars as fit in half a lap are drawn.

The track is a drawing of the venue's shape, not a map: a paperclip for Martinsville and Bristol, a tri-oval for Daytona, Talladega, Kansas, and Las Vegas, a D shape for Michigan and Richmond, a triangle for Pocono, and so on. Road and street courses are drawn as a course, COTA with the Formula 1 layout. A track the panel doesn't know is drawn as a plain oval.

- **128x64:** the track on the left and six rows on the right with the place, the name, and the car number. A name too long to fit beside the number is shown whole and the number left out.
- **128x128:** the track across the top, seven rows under it.
- **192 and 256 wide:** the full table on the left and the track on the right, kept inside one panel. On 256 wide each car's laps led is also a bar in its maker's color.
- **One 64x64 panel:** six rows with the place and the last name, and the track fills the panel for 6 seconds of every 20.

**Animations** in the NASCAR card turns the track off and brings back the full table on every size.

<div class="grid" markdown>

<figure markdown="span">
![NASCAR display running order on one 64x64 panel](/assets/m1-pulse-nascar-live-64x64.webp)
<figcaption>One panel, 64x64</figcaption>
</figure>

<figure markdown="span">
![NASCAR running order beside Martinsville with the cars going round](/assets/m1-pulse-nascar-track-128x64.gif)
<figcaption>128x64</figcaption>
</figure>

<figure markdown="span">
![NASCAR running order under the track on a 2x2 panel](/assets/m1-pulse-nascar-track-128x128.webp)
<figcaption>Full screen, 128x128</figcaption>
</figure>

</div>

*The running order during a race at Martinsville, the followed driver in gold. Drawn by the panel's software.*

![NASCAR running order and a wide track across four panels](/assets/m1-pulse-nascar-track-256x64.webp)

*Four panels, 256x64. Drawn by the panel's software.*

**Following.** Only the drivers you follow who are in the race, in gold, with "Following" on the left on 128 wide, over the track with the followed driver's car outlined in gold. On 128 wide and up the card shows the car number badge of each driver you follow beside the track, in the same order as their rows. On 64-row panels with four drivers followed their rows fill the card, so the badges are left out. The ticker has each one in full, like "#10 Dillon P22, +2 laps, started 28th", with the laps they've led.

![NASCAR display Following card](/assets/m1-pulse-nascar-follow-128x64.webp)

*Following, 128x64.*

**Next.** "NEXT" and a countdown to the green flag, like "30:00", in amber in the last hour, then the race's name, like "Miami", its day and time, like "Today 8:00p", and the track, with a drawing of the venue and a gold marker lapping it in the free room. Between races, before ESPN lists the next one, the card comes from the series' schedule: the race's day, like "Sun", in place of the countdown, and its date in place of the time.

<div class="grid" markdown>

<figure markdown="span">
![NASCAR display: the next race and its countdown](/assets/m1-pulse-nascar-next-128x64.webp)
<figcaption>128x64</figcaption>
</figure>

<figure markdown="span">
![NASCAR display: the next race filling a 2x2 panel](/assets/m1-pulse-nascar-next-128x128.webp)
<figcaption>Full screen, 128x128</figcaption>
</figure>

</div>

*The next race.*

**Final** and **Last race.** The winner's name in big letters, like "BYRON", with their car number badge beside it and the laps they led under it, like "Led 362 laps", then places 2 and on, each with a bar in its car's maker color and the car number, and the final's cars parked in order on the track where there's room. **Last race** is the same card after the 2 days. The panel keeps the last winner until it restarts, so after a restart Last race waits for the next race to end.

![NASCAR final with the winner's car number](/assets/m1-pulse-nascar-final-badge-128x64.webp)

*The final before the badge arrives, 128x64. Drawn by the panel's software.*

**Car numbers.** The badges are the ones NASCAR shows for each car, downloaded from NASCAR's own website when the panel can reach it, one at a time and only for the cars on screen, and kept until the panel restarts. Until a badge arrives, or for a number NASCAR has no badge for, the panel shows the number itself, like "#24", in the car's maker color. NASCAR doesn't offer its team or maker logos for the panel to download, so the panel shows the makers' colors instead. Nothing has to be set up.

**Full screen on two rows of two.** With **Full screen** on, the NASCAR display fills all four panels, 128x128: the track across the top of the order, with seven rows under it, and Next and Final in bigger letters. On three and four panels in a row, the full table sits on the left with the track on the right.

The ticker has the race as on the [racing board](#during-a-session), then "Next race:" with the next one's days once known, and on Next and Last race "Last:" with the last winner. Before the panel has read anything the board says "NASCAR" and the ticker "Reading the NASCAR schedule".

### Animations

While NASCAR is on the main board during a race, these moments play a short pixel-art scene across the whole panel, with a caption across the top:

- **The start.** A green flag waves as the race starts, under **GREEN FLAG** and the leader's name.
- **A caution.** A yellow flag waves when NASCAR's own timing says the race is under caution, under **CAUTION** and the lap, and the green flag waves with the lap when racing resumes. See [Cautions](#what-it-shows) for where the flag comes from.
- **A red flag.** A red flag waves when ESPN says the race is stopped after it started, or when NASCAR's own timing shows a red flag, even before ESPN says so, under **RED FLAG** and the lap, then the green flag again with the lap when it restarts. A rain delay before the start plays no red flag; the green flag waits for the start.
- **A new leader.** Two cars run down the straightaway, the second drafting on the first's bumper, then it pulls out and slingshots past, under **NEW LEADER** and the driver's name.
- **The winner.** Seen from above, the winning car drives onto the frontstretch by the checkered start line and spins two and a half donuts in place, in its maker's color. Its rear tires lay curved black rubber on the asphalt and throw up a cloud of white tire smoke that swirls and drifts away. Then the car stops, the rings of rubber stay, and confetti falls, under **WINNER!** and the driver's name. It lasts just over 4 seconds, on every panel size. F1's winner keeps its [burnout](../f1/#animations).

A new leader plays at most once every 90 seconds after the last one that played, and a yellow or a green flag at most once every 90 seconds, so a green flag that comes soon after a caution doesn't play, though the band still goes back to green. A red flag and the winner always play. When a race ends under caution or a red flag, no green flag waves at the finish. Nothing plays when NASCAR's timing first comes in, after it has been out of reach for about 3 minutes or more, or when it starts on a different race. Each scene lasts 3 to just over 4 seconds, then the card comes back. The new leader's car and the winner's car are drawn in their maker's color: Chevrolet gold, Ford blue, Toyota red. They carry no numbers or paint schemes.

<div class="grid" markdown>

<figure markdown="span">
![NASCAR winner doing donuts in tire smoke on a 128x64 panel](/assets/m1-pulse-nascar-anim-win-128x64.gif)
<figcaption>The winner's donuts, 128x64</figcaption>
</figure>

<figure markdown="span">
![NASCAR new leader animation on a 128x64 panel](/assets/m1-pulse-nascar-anim-pass-128x64.gif)
<figcaption>A new leader, 128x64</figcaption>
</figure>

</div>

Between them, where a card leaves room, the race's track fills it, with the cars going round during a race, the next race's venue with a gold marker lapping it, or the final's cars parked in order. It never covers words, so on a card with no room there is none.

![NASCAR display Following card with the track under it](/assets/m1-pulse-nascar-scene-128x64.gif)

*The track under the Following card, 128x64.*

Nothing plays on the first read after the panel starts, after you change who you follow, after NASCAR has been off the panel, or when a read comes long after the last one. Nothing plays when NASCAR is only in the second area, in the [night hours](../brightness-and-clock/#night-hours) unless a race keeps NASCAR on the panel, while the panel is off or dim, or while the second area shows a live game or another display that's busy. In the night hours and while the panel is off or dim the cars on the track hold still.

**Animations** in the NASCAR card turns them all off, the track too, and brings back the full table. It starts on. **Try it** under it plays each one now as a sample, its name line marked **SAMPLE**: **New leader**, **Winner**, **Yellow flag**, **Green flag**, and **Red flag**. **Yellow flag** is the caution scene, under **CAUTION**. See [The Golf and NASCAR cards](../device-page/#the-golf-and-nascar-cards).

### Following drivers

In the NASCAR card, type part of a name or a car number in **Find a driver**, like "dillon" or "#24". Tap a match to follow them, up to four. They show on the panel wherever they run.

The search lists the drivers in ESPN's listing of the race, so it fills once the race is listed and the panel has read it: tap **Show now** first. Between races the last list stays.

### In the second area

On two rows of two, and three or four panels in a row, pick **NASCAR** under **Shows** in Quick settings, or tap **Show there** in the NASCAR card. On three or four panels in a row its ticker starts with an amber flag. See [The second area](../device-page/#the-second-area).

### Night hours and Off or dim

In the [night hours](../brightness-and-clock/#night-hours) the clock takes the NASCAR display's place, unless a race is on: then NASCAR stays up while the panel keeps reading it, through five hours from the start even when ESPN's answers are slow to come. With the **Idle display** on **Off or dim** and NASCAR on the board, the panel goes dark or dim and lights up while a race is on.

With [Rotate displays](../device-page/#rotate-displays) on, NASCAR is skipped until it has read a race, the next one, or the last winner, and at night it gets a turn only while a race is on.

### How often it reads

The race as often as the [racing board](#how-often-it-updates): every 30 seconds during the race and less often between races. The series' schedule only after a race or with no race listed, then every 6 hours, or 15 minutes after a failed read. Both come from ESPN, and wait while ESPN turns the panel away. After three failed reads the ticker starts with "Can't reach ESPN right now". When your team is the NASCAR Cup Series too, one read serves both.

During a race the panel also reads the flag from NASCAR's own live timing every 30 seconds, a few hundred bytes each time, and only while ESPN shows the race running. See [Cautions](#what-it-shows).

## Following a series

You follow a racing series the way you follow a team or a golf tour. Pick **Formula 1** or the **NASCAR Cup Series**, and the panel shows that series' race weekend: the next session and when it starts, the order of the session on track or the latest one, and the race's winner. This page describes a 128x64 display and notes where a single 64x64 panel differs. See [Panel sizes and layouts](../panel-sizes/). The names and gaps in its examples show the format, not real results.

On the device page, tap **Change team** and open the **Racing** tab, which holds both series. Tap **Formula 1** or **NASCAR Cup Series**. Search finds them too, by their names or by "racing". In Home Assistant, the **Team** entity has **Racing: Formula 1** and **Racing: NASCAR Cup Series** after the golf tours, before the AHL and ECHL teams.

The series is your team in **My team**. In **Live games**, when nothing is live, the panel shows your series the way it would show your team, with "No live NFL games, showing F1" at the front of the ticker. See [Show: My team, Favorite teams, Live games](../modes/#when-nothing-is-live).

## Before a race weekend

Once ESPN lists the weekend, the board shows the race's name and the first session with its day and start time in the panel's timezone, like "Sao Paulo GP" over "FP1 Fri 10:30a", or "Miami" over "Race Sun 3:00p" for NASCAR. Names are shortened to fit: an F1 race keeps its place and "GP" without the sponsor ("US GP", "Las Vegas GP"), and a NASCAR race drops "NASCAR Cup Series at". Where even that doesn't fit, Circuit of the Americas shows as "COTA" and North Wilkesboro as "Wilkesboro". Before ESPN lists the weekend, the board shows the race's name and its days, like "Las Vegas GP" over "Nov 19-21".

The sessions are named the way the board shows them: **FP1** to **FP3** for practice, **Qual** for qualifying, **Sprint Q** for the sprint shootout (**SQ** in the top row, like "SQ live"), **Sprint**, and **Race**. The ticker spells them out, like "Practice 1" and "Sprint qualifying", and adds the track and, when **Pre-game odds and TV** is on, the TV channel.

## During a session

The top row says where the session is, in green: "Lap 34/56" during the race, "Sprint 5/19" during a sprint, or "FP3 live", "Qual live", and "SQ live" in practice and qualifying. A red flag shows "Red flag" in red. A yellow flag or a caution turns the lap count amber, and a stopped or held-up session says "Suspended" or "Delayed" in amber. On a 128x64 display the race's name, shortened to fit, is on the left of it.

Under it are the first six places:

- **Place**, in gray.
- **Last name**: up to 10 letters on a single panel and 11 on a 128x64 display. A long name loses its suffix or its first small word before it's cut, so "Stenhouse Jr." shows as "Stenhouse" and "van Gisbergen" as "Gisbergen". Nothing on the board scrolls but the ticker. The ticker, the device page, and Home Assistant have the whole name.
- **Car number** and **gap**, on a 128x64 display only. In practice and qualifying the leader shows their lap time, like "1:10.7", and everyone else how far behind it they are, like "+0.253". In a race the gap is to the leader, like "+13.07", or the laps down, like "+1L". A driver out of the race shows "DNF", and a disqualified one "DSQ".

<div class="grid" markdown>

<figure markdown="span">
![Race running order on one 64x64 panel](/assets/m1-pulse-racing-order-64x64.webp)
<figcaption>One panel, 64x64</figcaption>
</figure>

<figure markdown="span">
![Race running order during a session](/assets/m1-pulse-racing-order-128x64.webp)
<figcaption>Wide, 128x64</figcaption>
</figure>

</div>

*The running order during a race. Drawn by the panel's software.*

The ticker has the session and the top 10 with their full gaps, like "1 Antonelli 1:10.763, 2 Norris +0.253" or "8 Wallace +1 lap", then the TV channel when **Pre-game odds and TV** is on.

With **Install updates automatically** on, an overnight update waits while a session is on track, through a red flag or a short stop too, but not for a race still stopped 6 hours after its start. See [Install updates automatically](../updates/#install-updates-automatically).

## Between sessions

When a session ends, its order stays on the board until the next session starts, with the top row saying so, like "FP2 final", "Qual final", or "SQ final". Qualifying's order stays up until the race starts. The ticker says what's next and when, like "Next: Practice 3, Today 2:30p".

A sprint's result shows "Sprint final". Only the race gets the winner's gold and the celebration.

## The race final

The top row says "Final" in gold and the winner's name turns gold. When the panel sees the race end, the winner's name fills the screen with fireworks for about 7 seconds, like "ANTONELLI WINS!". On a single 64x64 panel every burst goes off on the panel, so more of the fireworks show. On a single panel a name longer than 10 letters is cut to fit its line. The ticker says who won, then places 2 to 10 and, once known, the next race with its days.

The final stays up for a day after the race's start, or until ESPN moves on to the next race if that's sooner. Then the board shows the next race's name and days, like "Mexico City GP" over "Oct 30-Nov 1". If the panel can't read the series' schedule after a final, the final stays up and the panel tries again within minutes, rather than saying there's no race to come.

## Canceled or postponed races

A canceled or postponed race, or a whole canceled weekend, shows its name and "Canceled" or "Postponed". It stays up for a day after the race's planned start, then the board moves on to the next race.

## Between races and seasons

Between race weekends the board shows the next race's name and days. When the next race is more than 45 days away, the board shows the off-season clock, in red. On a 128x64 display the next race and its days sit under the time, like "Next: Australian GP" over "Mar 5-7", and on a single panel the date does. The ticker says "Next:" with the race's full name and days.

After a season's last race, until ESPN publishes the next season's schedule, the clock's ticker says "No upcoming Formula 1 race" or "No upcoming NASCAR Cup Series race". When version 2026.10.2 came out, ESPN had no 2027 schedule yet for either series, so a panel following NASCAR shows that clock from the day after the 2026 season's November 8 finale, and one following Formula 1 from the day after the Abu Dhabi race on December 6, 2026. If ESPN lists nothing for the series at all, the board says "No upcoming race". See [Brightness, panel on and off, and the clock](../brightness-and-clock/).

## How often it updates

Every 30 seconds while a race or sprint is on track, and every minute during practice and qualifying and from 10 minutes before a session until ESPN says it has started. A suspended or delayed session is checked every 2 minutes, and every 15 once it's still stopped 6 hours after its start. Every 5 minutes in the 2 hours before a session, every 30 minutes the rest of the season, and every 6 hours while the off-season clock is up. A session ESPN still hasn't started 6 hours after its time is checked every 15 minutes. **Refresh scores** on the device page reads it again right away.

Each read is ESPN's summary of the weekend: up to about 95 KB during an F1 weekend, when every session's order is in it, and 3 to 27 KB for NASCAR.

## On the device page and in Home Assistant

The board on the device page shows the session's order too: the session and up to 10 rows with the place, the name, the car number, and the gap. Before and between sessions it shows the next session and when it starts, and after the race the next race weekend.

Home Assistant's **Game Status** reads like "MSC Cruises Sao Paulo Grand Prix | Practice 2 final | Fastest: Antonelli", "MSC Cruises United States Grand Prix | Race | Leader: Antonelli", "MSC Cruises United States Grand Prix | Final | Antonelli wins", or "NASCAR Cup Series at Miami | Race Sun 3:00p". It changes when the leader or the session changes and at the final, not on every lap. **Last Play** stays empty for racing. See [Home Assistant](../home-assistant/).

## NASCAR

ESPN lists only the race for the NASCAR Cup Series, not its practice or qualifying, so the board goes from the race's card to the race. ESPN gives NASCAR no time gaps: a driver on the lead lap has an empty gap column, and one a lap or more down shows "+1L". ESPN can be slow to update a NASCAR race while it runs, so the board may keep showing the race's card for a while after the start.

## Not there yet

A series as your team follows the series, not a driver. Not there yet:

- Following a driver with a series as your team. The [NASCAR display](#following-drivers) follows up to four NASCAR drivers. Following an F1 driver or team.
- A series as a favorite. The **Racing** tab is hidden while you add a favorite. See [Favorite teams](../favorites/).
- Racing in **Live games**. Its league buttons and the **On now** tab leave racing out.
- Other series, like NASCAR's O'Reilly Auto Parts Series (formerly the Xfinity Series), the Truck Series, or IndyCar.
- Standings, NASCAR's stages, and caution counts.
- F1's three-letter driver codes, which ESPN doesn't give. The board uses last names.
