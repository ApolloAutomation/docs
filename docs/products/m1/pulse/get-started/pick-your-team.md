---
title: Pick your team (Apollo Automation Pulse)
description: "Choose the team your panel follows on the panel's device page or from Home Assistant, in any of the twelve leagues, or a golf tour or a racing series."
---
# Pick your team (Apollo Automation Pulse)

Pick your team on the panel's device page. Home Assistant can change the same setting.

!!! note "Before you start"

    Your panel runs Apollo Automation Pulse and is on your Wi-Fi. See [Install Apollo Automation Pulse on your M-1](../install/) and [Connect your panel to Wi-Fi](../connect-to-wifi/).

## From the device page

1. Open the device page on any phone or computer on the same Wi-Fi. On a phone, point the camera at the QR code the panel shows when it starts. It opens the page by IP address, so there's nothing to type. Or type the IP address the panel shows into a browser, like `192.168.1.50`. The panel's name works too, like `http://gameday-2f6a70.local` (with your panel's own six characters), on phones and computers that can open `.local` addresses.
2. Tap **Change team**.
3. Pick a league tab and tap a logo, or type in **Search teams** to find a team in any league.

![The device page on a computer](/assets/m1-pulse-page-home-desktop.webp){ .wide-media }

*The device page on a computer, with Change team beside your team. Team logos are left out here.*

<div class="grid" markdown>

<figure markdown="span">
![Choosing a team on a phone](/assets/m1-pulse-page-team-picker-phone.png){ .phone-media }
<figcaption>League tabs and the NFL list on a phone. Team logos are left out here</figcaption>
</figure>

<figure markdown="span">
![Searching for a team](/assets/m1-pulse-page-team-picker-search-phone.png){ .phone-media }
<figcaption>Search teams finds a team in any league. Team logos are left out here</figcaption>
</figure>

</div>

The page says **Now following the** and the team's name, and the panel switches. While the new team's scores load, the panel says **Looking up scores**, for up to 10 seconds, so you never see a half-empty board.

![Looking up scores](/assets/m1-pulse-looking-up-scores-128x64.webp)

*Looking up scores, 128x64. Drawn by the panel's software.*

Picture showing twice, or half the board blank? Pick your panel size under **Matrix** in the Setup card. See [Panel sizes](../../using/panel-sizes/).

Lost the address? Hold the button on the controller for about 2 seconds and the panel shows it again, with the QR code, for 20 seconds. Your router can change it; see [The address can change](../../using/wifi/#the-address-can-change).

![The address shown while the button is pressed](/assets/m1-pulse-button-address-128x64.webp)

*The address after holding the button, 128x64.*

## From Home Assistant

The **Team** and **Mode** entities change the same settings. See [Home Assistant](../../using/home-assistant/).

## The leagues

| League | Teams you can pick |
| --- | --- |
| NFL | All 32 teams |
| College football (NCAAF) | Every FBS team |
| MLB | Every team |
| Minor league baseball (MiLB) | Every Triple-A, Double-A, High-A, and Single-A team, 120 in all |
| NBA | Every team |
| WNBA | Every team |
| Men's college basketball (NCAAM) | Every Division I team |
| NHL | Every team |
| AHL | All 32 teams |
| ECHL | All 30 teams |
| MLS | Every team |
| Premier League (EPL) | Every team |

The **MiLB** tab lists the minor league teams under a heading for each level, and search finds a team by its level too, like "high-a". Their scores come from MLB's stats service instead of ESPN. See [Baseball: minor leagues](../../using/minor-league-baseball/).

The **AHL** and **ECHL** tabs hold minor league hockey. Their scores come from HockeyTech, the stats service the two leagues use for their own websites, instead of ESPN. See [Hockey: AHL and ECHL](../../using/minor-league-hockey/).

A **Golf** tab holds the **PGA Tour** and the **LPGA Tour**. Pick one to follow that tour's tournament each week, its leaderboard, and its next event. See [Golf](../../using/golf/). To keep your team and have golf on a page of its own, with the golfers you follow, tap **Golf** under **On the panel** in Quick settings instead. The tab says so too, with an **Open the Golf card** button. See [The Golf display](../../using/golf/#the-golf-display).

A **Racing** tab holds **Formula 1** and the **NASCAR Cup Series**. Pick one to follow that series' race weekends: each session's order, the race's winner, and the next race. See [Racing](../../using/racing/). For NASCAR on a page of its own, with the drivers you follow, tap **NASCAR** under **On the panel** in Quick settings instead, or **Open the NASCAR card** on the tab. See [The NASCAR display](../../using/racing/#the-nascar-display).

Soccer clubs are followed into their cup competitions too: Premier League clubs into the Champions League, Europa League, and Conference League, and MLS clubs into the CONCACAF Champions Cup.

Each sport has its own board. Golf's is a tournament's leaderboard, and racing's is a session's order. See [Football](../../using/football/), [Baseball](../../using/baseball/), [Basketball](../../using/basketball/), [Hockey](../../using/hockey/), [Soccer](../../using/soccer/), [Golf](../../using/golf/), and [Racing](../../using/racing/). Minor league baseball and the AHL and ECHL get their sport's board too.

## The On now tab

The first tab in the team picker, **On now**, lists today's games across the leagues. They're grouped as **Live now**, **Later today**, **Final**, and **Postponed or canceled**. Tap the side you want to follow and the panel switches to that team. Golf and racing aren't in it; pick a tour or a series from its own tab.

Your browser reads this list from ESPN, and today's minor league games from MLB's stats service, so the tab needs your phone or computer to be online, not only the panel. It doesn't list AHL or ECHL games: HockeyTech's feed answers the panel but not your browser, so pick those teams from their tabs.

## Changes take effect right away

A new team shows on the panel within a few seconds, with nothing to restart. The panel keeps your team, and every other setting, through restarts and power cuts.

## Before you pick a team

A panel nobody has picked a team for doesn't follow one. It shows live NFL and college football games, and when nothing is on, the latest final scores and when the next game starts. See [A panel with no team picked](../../using/modes/#a-panel-with-no-team-picked). The panel's address and its QR code come back over the board for 13 seconds every 3 minutes until you pick a team, with **To set it up, open** and the IP address. Scan the code with your phone's camera, or type the address, on the same Wi-Fi, to pick your team.

![To set it up, open the panel's address or scan the code](/assets/m1-pulse-device-page-qr-128x64.webp)

*A new panel's address and its code, 128x64.*

## More than one team

**My team** follows the one team you pick here. The device page has two other modes:

- **Favorite teams** cycles through up to 16 teams from any league, in your order.
- **Live games** follows a game in progress in the leagues you choose and moves on when it ends.

![The mode buttons](/assets/m1-pulse-page-modes.png)

*The mode buttons on the device page. Team logos are left out here.*

See [Modes](../../using/modes/) and [Favorite teams](../../using/favorites/).

A golf tour or a racing series can be your team in **My team**, but not a favorite or a **Live games** league. See [Golf](../../using/golf/) and [Racing](../../using/racing/). The [Golf display](../../using/golf/#the-golf-display) and the [NASCAR display](../../using/racing/#the-nascar-display) put a tour's leaderboard or NASCAR's running order on the panel without changing your team, with up to four golfers or drivers you follow.

!!! success "Next step: make the panel yours"

    Your team is on the board. Now choose what the panel follows, how bright it runs, what it shows between games, and more.

    [Using your panel](../../using/overview/){ .md-button .md-button--primary }
