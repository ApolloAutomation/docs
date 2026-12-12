---
title: Bigger boards (Apollo Automation Pulse)
description: Run Apollo Automation Pulse across two, three, or four M-1 panels in a row or two rows of two, with the right wiring choice, power, and a second area beside the board.
---
# Bigger boards (Apollo Automation Pulse)

One Apollo M-1 controller drives up to four 64x64 panels, and Apollo Automation Pulse uses every one of them. Two panels side by side give you the wide board, with big scores, the records, and the timeout pips. Three or four in a row stretch it across the wall, and two rows of two put the board on top with a clock, today's scores, or a second game underneath. It's the same firmware for every arrangement: the layout is a setting on the device page, so you can grow your board later without reflashing.

!!! note "Before you start"

    - Your M-1 runs Apollo Automation Pulse and is on your Wi-Fi. See [Get started (Apollo Automation Pulse)](../../pulse/get-started/overview/).
    - The settings in [Using your panel (Apollo Automation Pulse)](../../pulse/using/overview/) work the same on every size of board, so start there if you haven't.
    - Up to three more M-1 panels, a ribbon data cable and a Matrix Power Module for each extra panel, and a USB-C power supply for every panel. [Multiple Panels](/products/m1/setup/m1-multiple-panels.md) lists the parts.
    - Three or four panels? Bluetooth setup is off, so set up Wi-Fi through the panel's hotspot. See [Panel sizes and layouts](../../pulse/using/panel-sizes/).

## Pick your arrangement

| Your panels | Pick on the device page | Size | What the board shows |
| --- | --- | --- | --- |
| Two side by side | **One 128x64 panel** (or two 64x64 side by side) | 128x64 | The wide board: logos at the edges, big scores, and the records and timeout pips in the middle. |
| Three side by side | **Three wide** | 192x64 | The wide board across the row, or the board plus a second area on the right panel. |
| Four side by side | **Four wide** | 256x64 | The wide board across the row, or the board plus a second area on the right two panels. |
| Two rows of two | **Two rows of two** | 128x128 | The wide board on top and a second area underneath. |

Four panels is the most one M-1 drives, in a row or in two rows of two.

## Power every panel

Each 64x64 panel can draw about 3A at 5V at full white, and the M-1 controller's onboard power covers only the panel it sits on. Every panel after the first needs its own Matrix Power Module and its own USB-C feed.

!!! warning "Size the power for all the panels"

    Use 5 V supplies rated for the panels they feed. A phone charger or a computer's USB port is usually too weak, and a supply that's fine for one or two panels can sag with four at full brightness. When the power dips and the scoreboard restarts twice in a row, it holds its brightness to about a quarter of full so it stays on, and the bottom line says **Check power supply** every two minutes. Fix the supply, then press **Clear** in the notice on the device page.

A new install starts at about half brightness, 128 of 255. Raise it with **Brightness** in the **Quick settings** card once your supplies are in place.

## Chain and arrange the panels

The wiring is the same whichever firmware you run, so the [Multiple Panels](/products/m1/setup/m1-multiple-panels.md) page has the step-by-step photos for each arrangement. Follow its **Hardware setup** section, then come back here: its **Software setup** and **Segment setup** sections are for WLED, and Apollo Automation Pulse doesn't need them. The **WLED only** warning at the top of its **2x2 Grid** tab compares WLED with WLED-MM: Apollo Automation Pulse drives two rows of two with that same wiring.

### Panels in a row

1. Lay the panels face down with the M-1 controller's panel at the far left.
2. Run a ribbon cable from each panel's **JOUT** port to the next panel's **JIN** port, left to right.
3. Press a Matrix Power Module onto each extra panel, USB-C port facing right, and plug in every USB-C cable.

Seen from the front, the controller's panel is the right-hand end of the row. If the parts of the board show in the wrong order, put the panels in the reverse order.

### Two rows of two

The ribbon cables are short, so the Multiple Panels build turns the bottom two panels upside down, which puts their ports next to the top row's. Seen from the back, the controller is on the top-left panel and the chain runs top left, top right, bottom right, then bottom left. That build is the **Bottom row upside down** choice below, where every new panel starts.

![Back of four M-1 panels wired as a 2x2 grid in printed frames, with ribbon cables, power modules, and USB-C](/assets/m-1-2x2-grid-fully-wired.webp)

Which row sits upside down is a choice on the device page, **How the rows are mounted**. Seen from the back, where the cables are:

| Choice | How the panels sit |
| --- | --- |
| **Bottom row upside down** | The folded build from the Multiple Panels page. The controller's panel is top left and the second is top right. The bottom row is upside down, with the third panel under the second and the fourth under the first, so every cable stays short. A new panel starts here. |
| **All upright** | Every panel stands the right way up. The controller's panel is top left and the second is top right, then a longer cable runs back across to the third, under the first. The fourth is under the second. |
| **Top row upside down** | The top row is the one turned over. The controller's panel is top right and the second is top left, with the third under the second and the fourth under the first. |

If the bottom half's left and right sides are swapped with **All upright**, or each bottom panel shows its own part upside down with **Bottom row upside down**, every panel stands upright but the third sits under the second. That bottom row runs the other way, and no choice fixes it. Move the third panel under the first and the fourth under the second and keep **All upright**, or turn the bottom row upside down and pick **Bottom row upside down**. Seeing either one any other way? The bottom panels don't sit where the first table puts them for your choice, so move them there.

Printed frames hold a row or a grid together as one flat piece. See [Wall mounting your M-1 panels](/products/m1/setup/m1-wall-mounting.md).

## Set the layout and the second area

Once your panels are wired and powered, tell the panel what it's driving: open the **Setup** card on the device page and click the picture under **Matrix** that matches your panels. [Panel sizes and layouts](../../pulse/using/panel-sizes/) walks through it, along with what each layout shows, the second area beside the board, the splashes, and fixes for a picture that repeats or shows upside down. A [factory reset](../../pulse/using/buttons-and-resets/#factory-reset) puts the layout back to one 64x64 panel, so pick yours again afterward. An M-1 installed with the 128x64 choice returns to 128x64 until its first update.

!!! success "Next step: fill your new board"

    Your board spans the wall. Now pick the layout and decide what the second area shows.

    [Panel sizes and layouts](../../pulse/using/panel-sizes/){ .md-button .md-button--primary }
