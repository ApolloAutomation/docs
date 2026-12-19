---
title: WizMote remote (Apollo Automation Pulse)
description: "Pair a WiZ WizMote with the panel and use it for power, brightness, night mode, and your first four favorite teams."
---
# WizMote remote (Apollo Automation Pulse)

The panel works with a WiZ WizMote, the small battery remote sold for WiZ smart bulbs. It talks to the panel directly, with no hub, and works whether or not your phone is nearby.

## Pairing

1. Open the device page and find the **Remote** card. It starts folded: tap **Remote** to open it.
2. Turn on **Discovery**. The status line says **Discovery on: press any button on the remote**.
3. Press any button on the WizMote.

The panel pairs with that remote and turns Discovery off by itself. The status line says **Paired:** and the remote's address.

The panel pairs with one remote at a time. Pairing another one replaces the first. **Unpair remote** in the same card forgets the paired remote, and the status says **No remote paired**. Discovery always starts off after the panel restarts, so a remote you haven't paired can't take over the panel.

## The buttons

| Button | What it does |
| --- | --- |
| **ON** | Turns the panel on. |
| **OFF** | Turns the panel off. |
| Brighter | Raises the brightness by a tenth of full. On a panel that is off, it turns the panel on at the brightness it had. |
| Dimmer | Lowers the brightness by a tenth of full, down to the lowest setting. On a panel that is off, it does nothing, so pressing it in the dark can't leave the panel too dim to see next time. |
| **NIGHT** | Dims the panel right down to a night level, about 8% of full. On a panel that is off, it turns the panel on at that level. |
| **1** to **4** | Your first four favorite teams. See below. |

The brightness buttons move the same **Brightness** setting as the device page and Home Assistant.

While the **Idle display** setting **Off or dim** has the panel dark or dimmed, the brighter and dimmer buttons do nothing, and **ON** doesn't light it. **NIGHT** still sets the Brightness to the night level. See [Brightness, panel on and off, and the clock](../brightness-and-clock/#turning-the-panel-off-and-on).

## The numbered buttons

Buttons 1 to 4 are the first four teams in your favorites list, in order. The device page marks them in the Favorites card. Each button also turns on a panel that is off.

![The Favorites list](/assets/m1-pulse-page-favorites.png)

*The Favorites card, with a remote button for each of the first four. Team logos are left out here.*

- In **Favorite teams**, a button jumps to that favorite. If its game is on, the panel stays on it; otherwise its card shows for a moment and the playlist carries on.
- In **My team** or **Live games**, a button switches the panel to My team, following that favorite.
- A button for an empty slot does nothing.

With [Rotate displays](../device-page/#rotate-displays) on, a numbered button also holds the Scoreboard on the main board for 5 minutes, so you see the team you picked, then rotation goes on.

To change what a button does, reorder your favorites on the device page. See [Favorite teams](../favorites/).
