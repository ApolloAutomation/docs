---
title: Run automations from tag scans
description: Scan an NFC tag on the Apollo NFC-1, name it in Home Assistant, and run an automation every time it's tapped, using tag triggers or the NFC Event entity.
---
# Run automations from tag scans

<span class="difficulty lvl-1">Difficulty: Level 1</span>

Tap a tag on your Apollo NFC-1 and Home Assistant can arm the alarm, start a scene, or turn off the lights. By the end of this guide, you'll have a named tag in Home Assistant, an automation that runs each time it's scanned, and a clear picture of what the NFC-1 reports for each kind of tag.

!!! note "Before you start"

    - Add your NFC-1 to Home Assistant. The [getting started guide](../../setup/getting-started/) walks you through it.
    - Have an NFC tag or card on hand. See [supported tags](../../additional-info/supported-tags/) for the types the NFC-1 reads.

## Scan and name a tag

Almost every tag you scan is sent to Home Assistant and listed under **Settings → Tags** (phones and a few cards aren't; see [what gets reported for each tag](#what-gets-reported-for-each-tag)). Give it a name first so you can find it later.

1\. Hold the tag flat against the NFC-1. The LED flashes green once and the buzzer beeps once.

2\. Go to **Settings → Tags** in Home Assistant.

[![Open your Home Assistant instance and show your tags.](https://my.home-assistant.io/badges/tags.svg)](https://my.home-assistant.io/redirect/tags/)

3\. Click the tag at the top of the list. The list is sorted by **Last scanned**, so your most recent scan is first. Until you name it, it's listed as **Tag** followed by its ID.

![Settings, Tags list in Home Assistant sorted by Last scanned, with unnamed tags listed by Home Assistant tag ID or by UID](/assets/nfc-1-ha-tags-list.png)

4\. In the dialog, type a name you'll recognize, such as **Front door**, in the **Name** field and click **Update**.

The tag now shows up under its new name, with the time it was last scanned.

!!! tip "Tags that are easy to find"

    A tag written by the NFC-1 normally gets a long random ID. On firmware 26.12.4.1 or newer, you can give it a short ID you recognize, such as `front-door`. See [give a tag a readable ID](../write-tags/#give-a-tag-a-readable-id).

## Create an automation from the tag

1\. Go to **Settings → Automations & scenes** and click **Create automation**, then **Create new automation**.

[![Open your Home Assistant instance and show your automations.](https://my.home-assistant.io/badges/automations.svg)](https://my.home-assistant.io/redirect/automations/)

2\. Under **When**, click **Add trigger**, type `tag` in the search box, and select **Tag**.

3\. In the **Tag** list, pick the tag you named. The trigger now reads **When scanning tag** followed by your tag.

<video src="/assets/nfc-1-tag-trigger.mp4" autoplay loop muted playsinline aria-label="Add trigger dialog searched for tag with the Tag trigger selected, then the Tag list open with tags listed by Home Assistant tag ID or UID, and one picked so the trigger reads When scanning tag followed by that tag"></video>

4\. Under **Then do**, add the actions you want, such as turning on a light or starting a scene.

5\. Click **Save** and give the automation a name.

Scan the tag again. The automation runs, and its last-triggered time updates under **Settings → Automations & scenes**.

If you open the automation and choose **Edit in YAML** from the three-dot menu, the tag trigger looks like this:

```yaml
triggers:
  - trigger: tag
    tag_id: your-tag-id
```

`tag_id` is the ID shown in the tag's dialog under **Settings → Tags**.

## Example: arm the alarm with a tag by the door

Put your NFC-1 by the front door and keep a tag on your keyring. Tap the tag on the NFC-1 on your way out, and Home Assistant arms the alarm.

1\. Scan a new tag and name it **Leaving home**, as in [Scan and name a tag](#scan-and-name-a-tag). You can also rename the tag you used above.

2\. Go to **Settings → Automations & scenes** and click **Create automation**, then **Create new automation**.

[![Open your Home Assistant instance and show your automations.](https://my.home-assistant.io/badges/automations.svg)](https://my.home-assistant.io/redirect/automations/)

3\. Click the three dots in the top right and choose **Edit in YAML**.

4\. Paste the YAML below over what's there.

```yaml title="Arm the alarm from a tag"
alias: Arm alarm when leaving
description: Arms the alarm when the Leaving home tag is scanned.
triggers:
  - trigger: tag
    tag_id: your-tag-id
actions:
  - action: alarm_control_panel.alarm_arm_away
    target:
      entity_id: alarm_control_panel.home_alarm
mode: single
```

5\. Replace `your-tag-id` with the **Tag ID** shown when you open the tag under **Settings → Tags**. Replace `alarm_control_panel.home_alarm` with your alarm panel's entity ID (open the entity and click the gear icon to see it).

6\. Click **Save**.

Tap the tag on the NFC-1. The LED flashes green, and your alarm panel switches to **Armed away**.

!!! tip "Make it your own"

    - **Add a confirmation:** add a notification action so your phone tells you the alarm is armed.
    - **One tag, many readers:** for a Home Assistant tag (one written with a Home Assistant tag ID), the trigger fires no matter which reader scanned it, so the same tag works on a second NFC-1 or on a phone with the Home Assistant app.

## Use the NFC-1's own entities

Besides the tag trigger, the NFC-1 has entities on its device page that you can use in automations. To see what the last scan reported, open the device page and look at **Last Tag** and **Tag Present** on the **Sensors** card. They're handy when you want to know when a tag is taken away, or what's written on it.

| Entity | What it shows |
| --- | --- |
| **NFC Event** | Fires `tag_scanned` when a tag is scanned and `tag_removed` when that tag leaves the reader. It also fires `phone_detected`, `emulated_tag_scanned`, and write, clean, and format events. See [sensor definitions](../../setup/sensor-definitions/) for the full list. |
| **Last Tag** | The Home Assistant tag ID if the tag holds one, otherwise the tag's UID (the serial number built into every tag). This is the same ID listed under **Settings → Tags**. |
| **Last Tag UID** | The tag's UID, written as pairs of letters and numbers separated by dashes, such as `04-A1-...`. |
| **Last Tag Content** | The text or URL in the tag's first record (up to 250 characters). Empty if the tag holds no data. |
| **Tag Present** | On while a scanned tag sits on the reader, off once it's removed. |

![NFC-1 Sensors card showing Last Operation, Last Tag, Last Tag Content, Last Tag UID, Phone Present, and Tag Present, above the Events card with NFC Event](/assets/nfc-1-sensors-card.png)

The NFC-1 updates **Last Tag**, **Last Tag UID**, and **Last Tag Content** before it fires `tag_scanned`, so an automation triggered by the event can read them right away. See [sensor definitions](../../setup/sensor-definitions/) for every entity.

### Trigger on an NFC Event

This automation runs when any tag is scanned and sends the tag's content as a notification.

1\. Go to **Settings → Devices & services → ESPHome** and open your NFC-1's device page.

[![Open your Home Assistant instance and show an integration.](https://my.home-assistant.io/badges/integration.svg)](https://my.home-assistant.io/redirect/integration/?domain=esphome)

2\. Click **NFC Event**, then the gear icon, and copy its entity ID.

3\. Do the same for **Last Tag Content**.

4\. Go to **Settings → Automations & scenes** and click **Create automation**, then **Create new automation**.

[![Open your Home Assistant instance and show your automations.](https://my.home-assistant.io/badges/automations.svg)](https://my.home-assistant.io/redirect/automations/)

5\. Click the three dots in the top right and choose **Edit in YAML**.

6\. Paste the YAML below over what's there.

```yaml title="Notify with the scanned tag's content"
alias: Show scanned tag content
triggers:
  - trigger: state
    entity_id: event.apollo_nfc_1_xxxxxx_nfc_event
    not_from: unavailable
conditions:
  - condition: state
    entity_id: event.apollo_nfc_1_xxxxxx_nfc_event
    attribute: event_type
    state: tag_scanned
actions:
  - action: persistent_notification.create
    data:
      title: Tag scanned
      message: "{{ states('sensor.apollo_nfc_1_xxxxxx_last_tag_content') }}"
mode: queued
```

7\. Replace both entity IDs with the ones you copied. In the examples, `xxxxxx` is the end of your device's name.

8\. Click **Save**.

Scan any tag. A notification titled **Tag scanned** shows up in Home Assistant with the tag's content.

To run something when the tag is taken off the reader, change `tag_scanned` to `tag_removed`. You can also trigger on **Tag Present** turning off.

## What gets reported for each tag

What the NFC-1 reports depends on what's on the tag:

| Tag | Listed in **Settings → Tags** as | **Last Tag** | **Last Tag Content** |
| --- | --- | --- | --- |
| Home Assistant tag (written by the NFC-1 or the Home Assistant app) | Its Home Assistant tag ID | The tag ID | The full `https://www.home-assistant.io/tag/...` URL |
| Tag with a URL or text | Its UID | The UID | The URL or text |
| Blank tag | Its UID | The UID | Empty |
| Blank tag with a 4-byte UID starting with `08-` (rare, mostly clone or "magic" MIFARE Classic fobs) | Not listed. It's handled like a phone, so **Phone Present** turns on | Not updated | Not updated |
| Other NFC-A cards the NFC-1 can't read data from (for example ISO-DEP/DESFire) | Its UID | The UID | Empty |

Because a Home Assistant tag is listed by its tag ID, you can [write the same ID to a second tag](../write-tags/#make-a-second-tag-with-the-same-id) and both run the same automations. Tags with no content still work as triggers, since they're listed by their UID. See [supported tags](../../additional-info/supported-tags/) for which tags the NFC-1 reads data from.

Cards that show a new random ID each tap, which includes many bank cards, are handled like phones and aren't listed in **Settings → Tags**. NFC-B and FeliCa cards aren't reported.

!!! tip "Phones aren't reported as tags"

    A phone tapped on the NFC-1 shows a new random ID every time, so the NFC-1 never sends it to **Settings → Tags** and never fires `tag_scanned`. Instead, **Phone Present** turns on and **NFC Event** fires `phone_detected`. With **Card Emulation** off, the LED also flashes purple and the buzzer gives one low beep. See [use phones with the NFC-1](../phones/).

## Troubleshooting

| Problem | Fix |
| --- | --- |
| The tag doesn't show up in **Settings → Tags** and the LED doesn't flash | Hold the tag flat against the center of the NFC-1 for a second. Check the tag type in [supported tags](../../additional-info/supported-tags/). ISO 15693 (NFC-V) tags aren't read. |
| The LED is pulsing (blue, orange, or magenta) | A write, clean, or format is armed, and it will run on the next tag you tap, changing that tag. Don't tap a tag you want to keep. Press **Cancel Tag Operation** or set **Mode** to **Read** first. An armed task also ends after **Mode Timeout** (30 s by default). |
| The LED flashes purple | The NFC-1 sees a phone, or a card that shows a new random ID each tap (many bank cards). These aren't reported as tags. The purple flash only plays while **Card Emulation** is off. See [use phones with the NFC-1](../phones/). |
| Nothing happens with any tag | Check that **Tag Polling** under **Configuration** is on. It's disabled by default: on the device page, click **+1 entity not shown**, select **Tag Polling**, open its settings, and turn on **Enabled**. Also check that **NFC Reader** under **Diagnostic** shows **Connected**. If it doesn't, press **Restart**. |
| A blank tag turns on **Phone Present** and never shows up in **Settings → Tags** | Phones use random UIDs that start with `08-`, so a blank tag whose 4-byte UID starts with `08-` is treated as a phone. This mostly happens with clone or "magic" MIFARE Classic fobs. [Write data to the tag](../write-tags/) so it's no longer blank, or use a different tag. |
| The tag scans once, then not again | The NFC-1 reports a tag once while it rests on the reader. Lift it off and tap it again. |
| The tag shows up, but the automation doesn't run | Open the tag's dialog and check that its ID matches `tag_id` in your automation, and that the automation is turned on. |

!!! success "Next step: write your own tags"

    Your tags now run automations. Next, write Home Assistant tags, URLs, and text to your own tags straight from the NFC-1.

    [Write tags](../write-tags/){ .md-button .md-button--primary }

[Join our Discord if you need more help! :simple-discord:](https://link.apolloautomation.com/discord){ .md-button }
