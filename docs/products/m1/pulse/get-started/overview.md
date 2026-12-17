---
title: Get started (Apollo Automation Pulse)
description: "What Apollo Automation Pulse is, what you need, and the steps from the box to your team's score on the wall: install, Wi-Fi, panel size, and team."
---
# Get started (Apollo Automation Pulse)

Apollo Automation Pulse (formerly Game Day Scoreboard) is firmware made for the [Apollo M-1 LED Matrix](https://apolloautomation.com/products/m-1-led-matrix). It shows your team's live score, game clock, and next game. It follows the NFL, college football, MLB, minor league baseball, the NBA, the WNBA, men's college basketball, the NHL, the AHL, the ECHL, MLS, and the Premier League, and golf's PGA Tour and LPGA Tour and racing's Formula 1 and NASCAR Cup Series. Once it's on your Wi-Fi it gets the scores by itself, from ESPN, and for minor league baseball from MLB's stats service, and for the AHL and the ECHL from HockeyTech, with no hub, account, or other computer to run.

![Live football board on a 128x64 panel](/assets/m1-pulse-football-live-128x64.webp)

*Live game, 128x64. Badges stand in for the team logos. Drawn by the panel's software.*

It follows golf and racing too. Pick the PGA Tour or the LPGA Tour and the panel shows that tour's tournament and leaderboard. See [Golf](../../using/golf/). Pick Formula 1 or the NASCAR Cup Series and it shows the race weekend, the order of each session, and the race's winner. See [Racing](../../using/racing/).

<div class="grid" markdown>

<figure markdown="span">
![Golf leaderboard during a round](/assets/m1-pulse-golf-leaderboard-128x64.webp)
<figcaption>Golf, 128x64</figcaption>
</figure>

<figure markdown="span">
![Race running order during a session](/assets/m1-pulse-racing-order-128x64.webp)
<figcaption>Racing, 128x64</figcaption>
</figure>

</div>

*A golf leaderboard during a round and a race in progress.*

It isn't only for games. Under **Showing** on the device page, the panel can show [Weather](../../using/weather/) at your home, the [Flight Tracker](../../using/flights/) with the planes flying nearby, [Stocks & Crypto](../../using/markets/) with up to eight prices, the [F1](../../using/f1/) display, the [Golf](../../using/golf/#the-golf-display) and [NASCAR](../../using/racing/#the-nascar-display) displays with the golfers and drivers you follow, or [Creator Stats](../../using/creator-stats/) with the subscriber and follower counts of your own YouTube, Bluesky, Mastodon, and GitHub accounts, in place of the scoreboard. On three or four panels in a row or two rows of two, one of them can sit in a [second area](../../using/panel-sizes/#the-second-area) beside it. See [Showing](../../using/brightness-and-clock/#showing-the-scoreboard-the-clock-or-another-display).

<div class="grid" markdown>

<figure markdown="span">
![Weather now on one 64x64 panel](/assets/m1-pulse-weather-now-64x64.webp)
<figcaption>Weather, 64x64</figcaption>
</figure>

<figure markdown="span">
![Nearest plane on one 64x64 panel](/assets/m1-pulse-flights-card-64x64.webp)
<figcaption>Flight Tracker, 64x64</figcaption>
</figure>

<figure markdown="span">
![Stocks & Crypto on one 64x64 panel](/assets/m1-pulse-markets-64x64.webp)
<figcaption>Stocks & Crypto, 64x64</figcaption>
</figure>

</div>

*Other displays on one panel, with a sample forecast, a sample plane, and made-up prices. The airline's code stands in for its logo.*

The panel's address is `gameday-xxxxxx.local`, with your panel's six characters, and Home Assistant lists it as **Apollo Automation Pulse** and those six characters.

## What you need

- An [Apollo Automation M-1 LED Matrix](https://apolloautomation.com/products/m-1-led-matrix) with a Rev6 controller.
- A Windows, Mac, Linux, or ChromeOS computer with Chrome or Edge, and a USB-C cable that carries data, to install the firmware once.
- A 2.4 GHz Wi-Fi network and its password. The panel can't join a 5 GHz network, but one name for both bands works.
- A phone or laptop with a web browser.

Putting the firmware on an Apollo M-1? See [Install Apollo Automation Pulse on your M-1](../install/). Running it on a board you built yourself? See the [DIY pages](https://apolloautomation.github.io/gameday-scoreboard-main/docs/diy/) in the Apollo Automation Pulse docs.

## From the box to your team

1. **Install the firmware.** An Apollo M-1 comes with WLED. Install Apollo Automation Pulse on it once from your computer's browser, which takes about five minutes. See [Install Apollo Automation Pulse on your M-1](../install/). Skip this if your panel already shows **APOLLO PULSE** when it starts.
2. **Put it on your Wi-Fi.** Right after the install, the installer's Wi-Fi step does it, and its **Visit Device** button opens the panel's page. Otherwise a panel that isn't on Wi-Fi yet shows two steps: join the panel's own **Apollo Pulse** hotspot from your phone's Wi-Fi list, then pick your network on the page that opens, or at `192.168.4.1`. See [Connect your panel to Wi-Fi](../connect-to-wifi/).
3. **Set the panel size, if it's bigger than one 64x64.** An M-1 starts set up for one 64x64 panel. On a 128x64 panel or more panels, pick yours under **Matrix** in the Setup card on the device page. See [Panel sizes](../../using/panel-sizes/).
4. **Pick your team.** Once the panel is on your Wi-Fi, it shows its IP address and a QR code that opens its own web page, the device page. Choose your team there, or from [Home Assistant](../../using/home-assistant/). See [Pick your team](../pick-your-team/).

Want WLED back later? See [Going back to WLED](../back-to-wled/).

<div class="grid" markdown>

<figure markdown="span">
![Setup screen: join the hotspot, then open 192.168.4.1](/assets/m1-pulse-setup-qr-128x64.webp)
<figcaption>Setup, 128x64</figcaption>
</figure>

<figure markdown="span">
![To set it up, open the panel's address or scan the code](/assets/m1-pulse-device-page-qr-128x64.webp)
<figcaption>On your Wi-Fi, 128x64</figcaption>
</figure>

</div>

*The setup steps, then the panel's address and the code that opens its device page.*

The panel, its hotspot, and the device page's browser tab shorten the name to Apollo Pulse: the hotspot is named **Apollo Pulse** plus six letters and numbers, like `Apollo Pulse 2f6a70`, the start-up and setup screens say **APOLLO PULSE**, and the browser tab says **Apollo Pulse**. The device page's heading says **Apollo Automation Pulse**.

That's all the setup there is, with nothing else to install. Before a game the panel shows the matchup and the start time. When the game starts it switches to the live board, celebrates scores, and stays on the final for a while before it looks up the next game.

![Next-game card before kickoff](/assets/m1-pulse-football-pregame-128x64.webp)

*Before the game, 128x64. Badges stand in for the team logos.*

If something doesn't go to plan, [Help](../../help/overview/) covers the common problems and what the panel's messages mean.

!!! success "Next step: install Apollo Automation Pulse"

    Put the firmware on your Apollo M-1 once, from Chrome or Edge on a computer, in about five minutes. Then the panel can join your Wi-Fi and follow your team.

    [Install Apollo Automation Pulse on your M-1](../install/){ .md-button .md-button--primary }
