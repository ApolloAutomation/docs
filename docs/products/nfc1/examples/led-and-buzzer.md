---
title: What the LED and buzzer mean on the NFC-1
description: Learn every light and sound on the Apollo NFC-1, change the feedback settings, use the RGB light as a normal light, and play your own tunes.
---
# What the LED and buzzer mean on the NFC-1

<span class="difficulty lvl-1">Difficulty: Level 1</span>

Your Apollo NFC-1 tells you what it's doing with a colored flash and a short sound. This guide lists every cue so you can tell a scan from a phone, a finished write from a failed one, and a timed-out task from a canceled one. You'll also learn how to turn the cues down or off, use the LED as a regular light, and play your own tunes on the buzzer.

!!! note "Before you start"

    Add your NFC-1 to Home Assistant first. The [getting started guide](../../setup/getting-started/) walks you through it.

## Tag and phone cues

These cues play while the NFC-1 reads tags and talks to phones.

| Cue | LED | Buzzer | What it means |
| --- | --- | --- | --- |
| Tag scanned | One green flash | One short high beep | The NFC-1 read a tag or card. |
| Phone detected | One purple flash | One short lower beep | You held a phone to the reader. Plays once per tap; a re-tap within about 5 seconds gives no new cue. Only plays when **Card Emulation** is off. |
| Emulated tag read | One cyan flash | Two quick high beeps | A phone read the link from [card emulation](../card-emulation/). |

A phone never counts as a tag. It doesn't change **Last Tag** or **Tag Present**, and it doesn't show up under **Settings → Tags**. Instead, **Phone Present** turns on while the phone is at the reader. See [Phones](../phones/) for more.

## Write, clean, and format cues

When you start a write, clean, or format (by picking it in **Mode** under **Controls**), the NFC-1 is armed: the LED pulses in a color that matches the task until you hold a tag to the reader.

| Cue | LED | Buzzer | What it means |
| --- | --- | --- | --- |
| Write armed | Pulsing blue | Two rising beeps | The NFC-1 is waiting for a tag to write. |
| Clean armed | Pulsing orange | Two rising beeps | The NFC-1 is waiting for a tag to clean. |
| Format armed | Pulsing magenta | Two rising beeps | The NFC-1 is waiting for a tag to format. |
| Done | Two green flashes | Three rising notes | The task worked. See the note below on when this plays. |
| Failed | Three red flashes | Two falling longer notes | The NFC-1 refused the task, the task failed, or the check found the wrong data. |
| Timed out | Two orange flashes | Two low beeps with a gap | You didn't hold a tag to the reader before **Mode Timeout** (under **Configuration**, 30 seconds by default) ran out. |
| Canceled | Pulse stops, LED turns off | Two falling short beeps | You canceled the armed task. |

### Done versus verified

After every write, clean, or format, the NFC-1 reads the tag again to check the result. Keep the tag on the reader until **Last Operation** shows the final result.

- **Write:** The green "done" cue plays as soon as the write runs, while **Last Operation** shows **Write done, verifying**. A passing check (**Write verified**) adds no extra cue. A failed check (**Write mismatch**) adds the red cue.
- **Clean and format:** The cue waits for the check. Green means the tag is empty, and **Last Operation** shows **Clean done (no readable data)** or **Format done (no readable data)**. Red means data is still on the tag or the wrong thing was on the reader, such as a phone. Check **Last Operation** for the reason.
- **Tag lifted too soon:** If you lift the tag before a clean or format check finishes, you usually get no cue, and **Last Operation** shows **Clean unverified (tag removed)** or **Format unverified (tag removed)**. A write already played its green cue, and **Last Operation** shows **Write unverified (tag removed)**. The one exception: if the tag was already on the reader when you started the task, you still get the green cue.

Don't use the cue to tell whether a task worked, because the Write cue plays before the check and a lifted tag can still get the green cue. Use **Last Operation** instead: **Write verified**, **Clean done (no readable data)**, or **Format done (no readable data)** means it worked.

See [Write tags](../write-tags/) and [Clean and format tags](../clean-and-format-tags/) for the full steps.

## Status colors

The NFC-1 also uses the LED to show its connection and reader health. These colors always show at full brightness, even when **LED Feedback** is off or **Feedback Brightness** is turned down.

Once you've scanned your first tag, the LED shows the connection color for 5 seconds each time the NFC-1 starts, then turns off. Tap the **boot** button, the one next to the USB-C port, to see the connection color again, followed by a solid green or red that shows whether the NFC reader works. Before your first tag, the NFC-1 goes straight to the green or red reader check when it starts.

| LED | When | What it means |
| --- | --- | --- |
| Blue for 5 seconds | At startup (after you've scanned your first tag), or when you tap **boot** | Connected to Home Assistant |
| Green for 5 seconds | At startup (after you've scanned your first tag), or when you tap **boot** | Connected to Wi-Fi, but not to Home Assistant |
| Yellow for 5 seconds | At startup (after you've scanned your first tag), or when you tap **boot** | Not connected to Wi-Fi |
| Blinking light blue | Before Wi-Fi is set up | Waiting for you to set up Wi-Fi |
| Blinking light blue and red | Before Wi-Fi is set up | Waiting for Wi-Fi setup, and the NFC reader didn't start |
| Solid green until you scan a tag (or start a write, clean, or format) | At startup (before you've scanned your first tag), or a few seconds after you tap **boot** | The NFC reader is working |
| Solid red | At startup (before you've scanned your first tag), or a few seconds after you tap **boot** | The NFC reader didn't start. Stays on; contact support. |

[Check the status light](../../setup/getting-started/#check-the-status-light) in the getting started guide walks through the first start in more detail.

!!! warning "Hold boot only if you mean to factory reset"

    A short tap on **boot** shows the status colors. Holding it for 10 seconds or longer, then letting go, factory resets the NFC-1. The **reset** button, farther from the USB-C port, only restarts it.

## Change the feedback settings

Turn the sounds down, dim the flashes, or switch either one off.

1\. Open your NFC-1 in Home Assistant: go to **Settings → Devices & services → ESPHome** and select it.

[![Open your Home Assistant instance and show an integration.](https://my.home-assistant.io/badges/integration.svg)](https://my.home-assistant.io/redirect/integration/?domain=esphome)

2\. Find the settings under **Configuration**.

3\. Change the ones you want:

| Setting | Default | What it does |
| --- | :-------: | --- |
| **Buzzer** | On | Turns the cue sounds on or off. |
| **Volume** | 50% | Sets how loud the buzzer is, from 0 to 100%. Also applies to tunes you play yourself. |
| **LED Feedback** | On | Turns the cue flashes and the armed pulse on or off. |
| **Feedback Brightness** | 100% | Sets how bright the cue flashes and armed pulse are, from 1 to 100%. |

Your changes take effect right away and are kept after a restart. Scan a tag to hear and see the new settings.

## Use the RGB light as a normal light

The **RGB Light** entity under **Controls** is a regular Home Assistant light. Turn it on, pick a color and brightness, or choose one of its effects: **Slow Pulse**, **Fast Pulse**, or **Armed Pulse**.

When **LED Feedback** is on, cue flashes and the armed pulse take over the LED. To keep your own color on the LED:

1\. Under **Configuration**, turn off **LED Feedback**.

2\. Under **Controls**, turn on **RGB Light** and pick a color.

3\. Scan a tag. The LED keeps your color, and the buzzer still beeps unless **Buzzer** is off.

The status colors still show at startup and when you tap **boot**, because **LED Feedback** doesn't control them. Tapping **boot** replaces your color: the LED shows the status color, then the solid green reader check until you scan a tag, and then turns off. Turn **RGB Light** back on afterwards.

## Play your own tune

The NFC-1 adds a `play_buzzer` action to Home Assistant that plays any tune written in RTTTL, a short text format for ringtones. Use it in automations and scripts to make your own sounds.

1\. Go to **Settings → Tools → Actions** (**Developer tools → Actions** before Home Assistant 2026.8).

[![Open your Home Assistant instance and show your action tools.](https://my.home-assistant.io/badges/tools_actions.svg)](https://my.home-assistant.io/redirect/tools_actions/)

2\. In the **Action** field, type `buzzer` and select **ESPHome: apollo_nfc_1_xxxxxx_play_buzzer**. The `xxxxxx` part is unique to your NFC-1, so pick the one that appears in the list.

3\. Enter an RTTTL tune in the **song_str** field, for example `hello:d=16,o=6,b=200:c,e,g,c7`, then click **Perform action**. Your NFC-1 plays the tune.

Here is the same action in YAML. Replace `xxxxxx` with the ID from step 2. In an automation or script, add an action, open its three-dot menu, select **Edit in YAML**, and paste this in:

```yaml title="Play a short tune on the NFC-1"
action: esphome.apollo_nfc_1_xxxxxx_play_buzzer
data:
  song_str: "hello:d=16,o=6,b=200:c,e,g,c7"
```

The NFC-1 plays the tune at the current **Volume**. It plays even when the **Buzzer** switch is off, because that switch only controls the built-in cues. A new tune stops any tune that's already playing.

See [Piezo buzzer](../../../general/piezo/) for more tunes to try.

## Troubleshooting

| Problem | What to try |
| --- | --- |
| No sounds when you scan a tag | Turn on **Buzzer** and raise **Volume** above 0%. |
| Your own tune is silent | Raise **Volume** above 0%. The **Buzzer** switch doesn't affect it. |
| No flashes when you scan a tag | Turn on **LED Feedback** and raise **Feedback Brightness**. |
| No purple flash when a phone is held to the reader | **Card Emulation** is on. While it's on, you get the cyan flash when the phone reads the link instead. The flash also plays only once per tap; a re-tap within about 5 seconds gives no new cue. |
| The LED stays solid green | The NFC-1 is showing that the reader works. Scan any tag to turn it off. |
| The LED is solid red, or blinks light blue and red | The NFC reader didn't start. Reach out on [Discord](https://link.apolloautomation.com/discord) or at support@apolloautomation.com. |
| Your RGB Light color keeps getting replaced | Turn off **LED Feedback** so cues stop using the LED. |
| Red flashes right after you arm a task | The NFC-1 refused the task. Check **Last Operation** for the reason, for example a phone or unsupported card left on the reader, or an empty **Write URL**. |

!!! success "Next step: automations and actions"

    You know what every light and sound means. Next, use scans, phones, and these cues to run your own Home Assistant automations.

    [Automations and actions](../automations-and-actions/){ .md-button .md-button--primary }

[Join our Discord if you need more help! :simple-discord:](https://link.apolloautomation.com/discord){ .md-button }
