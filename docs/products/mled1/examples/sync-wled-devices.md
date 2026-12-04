---
title: Sync WLED devices
description: Make several Apollo MLED-1s, or any WLED lights, change color, effect, and brightness together with WLED's built-in sync over your Wi-Fi.
---
# Sync WLED devices

<span class="difficulty lvl-1">Difficulty: Level 1</span>

WLED lights on the same network can follow each other. Change the color, effect, or brightness on one Apollo MLED-1 and the others change with it, with no Home Assistant needed and no delay you'd notice. By the end of this guide, two lights change together.

!!! note "Before you start"

    Put each MLED-1 (or other WLED light) on the same Wi-Fi network. The [getting started guide](../setup/getting-started.md) walks you through it.

## How sync works

One light sends its changes, and the others receive them. Out of the box, every MLED-1 already **receives** changes from other WLED lights in sync group 1, but doesn't **send** its own. So you only need to turn on sending on the light you want to lead.

| Setting | Out of the box |
| --- | --- |
| Receive | On, for sync group 1 |
| Send | Off |
| What a receiving light copies | Brightness, color, effects, and palette |

## Make one light lead

1\. Open the WLED page of the light you want to lead.

2\. Tap **Sync** at the top. A message tells you other lights will now sync to this one.

3\. Change the color or effect. The other lights follow.

Tapping **Sync** turns sending on until the light restarts. To keep it on, open **Config → Sync Interfaces**, tick **Enable Sync on start**, and click **Save**.

![Sync Interfaces settings on the MLED-1 with WLED Broadcast on UDP port 21324, sync group 1 ticked for Send and Receive, and Brightness, Color, Effects, and Palette ticked under Receive](/assets/mled-1-sync-settings.png)

!!! tip "Sync from Home Assistant"

    The **Sync send** and **Sync receive** switches on each MLED-1's device page do the same thing. Turn on **Sync send** on the leader. See [Home Assistant](home-assistant.md).

## Choose what follows

Under **Config → Sync Interfaces** on a receiving light, untick what you don't want it to copy. For example, untick **Brightness** to keep each light at its own brightness while the colors still match. Click **Save**.

## Use sync groups

Sync groups let you run separate sets of lights on the same network, such as the living room and the kitchen. A light only sends to, and receives from, the groups that are ticked.

1\. On each light, open **Config → Sync Interfaces**.

2\. Under **Sync groups**, tick the same group number for **Send** on the leader and **Receive** on its followers. Use group 2 for the second set, and so on.

3\. Click **Save**.

## See your other WLED lights

Once the MLED-1 finds another WLED light on your network, a **Nodes** button shows at the top of the WLED page. Tap it to list every WLED light the MLED-1 can see, then tap one to open its WLED page.

!!! tip "Segments don't sync by default"

    Sync copies the look, not how the strip is split. To copy segments too, tick **Segment options** and **bounds** under **Receive** on the followers. It works best when the lights have the same number of LEDs.

!!! success "Next step: keep your firmware current"

    Your lights are in step. When a new MLED-1 release comes out, update each one and keep your settings.

    [Update or reflash the MLED-1](../troubleshooting/reflash.md){ .md-button .md-button--primary }

[Join our Discord if you need more help! :simple-discord:](https://link.apolloautomation.com/discord){ .md-button }
