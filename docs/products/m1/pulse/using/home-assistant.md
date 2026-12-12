---
title: Home Assistant (Apollo Automation Pulse)
description: "The panel is an ESPHome device: add it to Home Assistant to see the game status and automate power, brightness, the team, and updates."
---
# Home Assistant (Apollo Automation Pulse)

Nothing about the panel needs Home Assistant. It reads ESPN, runs its own device page, and updates itself over Wi-Fi. If you already use Home Assistant, you can add the panel to it, because the firmware is an ordinary ESPHome device.

## Adding it

The panel joins Home Assistant through the ESPHome integration, which comes with Home Assistant. Put the panel on your Wi-Fi first, from its hotspot or from Home Assistant over Bluetooth (see [Connect your panel to Wi-Fi](../../get-started/connect-to-wifi/#or-set-it-up-from-home-assistant-over-bluetooth)).

1. With Home Assistant on the same network, it discovers the panel as a new ESPHome device. A notification says a new device was discovered, and **Settings → Devices & services** lists it under **Discovered**.

    [![Open your Home Assistant instance and show your integrations.](https://my.home-assistant.io/badges/integrations.svg)](https://my.home-assistant.io/redirect/integrations/)

2. Press **Add** (or **Configure**) and confirm. The prebuilt firmware has no API encryption key, so there is no key to enter.
3. Pick an area for the panel if you like, and finish.

On the panel's device page in Home Assistant, **Visit** opens the panel's own device page, where you pick your team and change its settings.

Not discovered? Add it by its address instead. Press **Add integration**, pick **ESPHome**, and enter the panel's `gameday-xxxxxx.local` name (with your panel's six characters) or its IP address. Leave the port at 6053. This button opens the same window:

[![Open your Home Assistant instance and start setting up a new integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=esphome)

Once it's added, the panel shows up as a device under the ESPHome integration, with the entities below. This button opens that integration:

[![Open your Home Assistant instance and show an integration.](https://my.home-assistant.io/badges/integration.svg)](https://my.home-assistant.io/redirect/integration/?domain=esphome)

Home Assistant names the device **Apollo Automation Pulse** and the panel's six characters, like `Apollo Automation Pulse 2f6a70`, and its entities' names start with it, like **Apollo Automation Pulse 2f6a70 Team**. A panel added under that name gets entity ids from it, like `select.apollo_automation_pulse_2f6a70_team`. You can rename the device in Home Assistant.

When a panel added under its old name updates, Home Assistant renames it to `Apollo Automation Pulse 2f6a70`, unless you renamed it yourself, and its entity ids stay the same, so your automations and dashboards keep working. A panel adopted in ESPHome Device Builder keeps the name Device Builder wrote into its configuration until you change `friendly_name` there. A panel that hasn't updated yet keeps its old name until it updates.

Picking a team or a mode from Home Assistant counts as setting the panel up, the same as the device page, so the ticker stops asking you to pick a team.

Want to change the firmware itself, for example to add your own API key? Adopt the panel in [ESPHome Device Builder](#adopting-it-in-esphome-device-builder).

## Adopting it in ESPHome Device Builder

If you run ESPHome Device Builder (the ESPHome Device Builder app in Home Assistant, or ESPHome's dashboard running on a computer), it can adopt the panel. You then build and install the panel's firmware from Device Builder, and you can add your own lines to it. You don't need this to use the panel in Home Assistant.

1. Open Device Builder with the panel on the same network. It shows the panel as discovered, with an **Adopt** button.
2. Press **Adopt** and confirm. Device Builder writes a short configuration that pulls the panel's firmware from the [firmware repo](https://github.com/ApolloAutomation/gameday-scoreboard-main), and adds your Wi-Fi from its secrets and a new encryption key for the ESPHome API.
3. Install it when Device Builder offers to, and pick the wireless install. Device Builder builds the firmware and sends it to the panel, which restarts with the same name.

The adopted firmware has an API key, so Home Assistant needs that key to stay connected. With Device Builder running as a Home Assistant app, Home Assistant gets the key from it. Otherwise Home Assistant asks for it: the key is in the panel's configuration in Device Builder, under `api:`.

Device Builder builds from the firmware repo's `main` branch, which the releases come from. It uses its own ESPHome version, so keep Device Builder up to date. To update an adopted panel, install it again from Device Builder. Leave **Install updates automatically** off (see [Firmware updates](../updates/)): a release installed from the device page or from Home Assistant's **Firmware** entity puts the prebuilt firmware back, without the key or your changes, and Home Assistant then asks you to set up the connection again.

## What appears

| Entity | What it is |
| --- | --- |
| **Team** | The team the panel follows in My team. Every league except men's college basketball and minor league baseball, whose lists would make it too long for one entity; pick those teams on the device page. AHL and ECHL teams are in it, like "AHL: Syracuse Crunch" and "ECHL: Rapid City Rush". The golf tours, **Golf: PGA Tour** and **Golf: LPGA Tour**, come after the NHL teams, then the racing series, **Racing: Formula 1** and **Racing: NASCAR Cup Series**, and the AHL and ECHL teams at the end of the list. |
| **Mode** | My team, Favorite teams, or Live games, plus the older Live NFL, Live college, and Live anything. |
| **Power** | The panel's lights on or off. |
| **Brightness** | 1 to 255. |
| **Scroll Speed** | The ticker speed, 1 to 10. |
| **Select Page** | The Scoreboard or the Clock page, with **Page Next** and **Page Previous** buttons. |
| **Game Status** | The game in one line: the matchup, whether it's upcoming, live, or final, and the score. For a golf tour or a racing series, the tournament or the race weekend (below). |
| **Last Play** | ESPN's latest play. Empty for a golf tour or a racing series, and for a minor league baseball, AHL, or ECHL team, since the panel gets no plays from MLB or HockeyTech. |
| **Firmware** | The firmware update, so Home Assistant shows when a new release is out. |
| **Install Updates Automatically** | The same switch as on the device page. See [Firmware updates](../updates/). |
| **Play Animations** | The Celebrations card's switch for the pixel-art play before a touchdown's, a field goal's, an extra point's, a two-point conversion's, a home run's, or a goal's splash. See [Play animations](../football/#play-animations). |
| **Field View** | The Panel card's **Game board**: on for the [Field view](../football/#field-view), a football game in progress drawn as a field, and off for the scoreboard, where a panel starts. |
| **Ticker Game Leaders**, **Ticker Live Odds**, **Ticker Other Scores** | The Ticker card's switches for the game leaders, the live odds, and the other live scores during play. See [The switches](../ticker/#the-switches). |
| **Check for Updates**, **Refresh Now**, **Reboot** | The device page's buttons. |
| **Reset Wi-Fi**, **Factory Reset** | The resets. See [The boot button and resets](../buttons-and-resets/). |
| **WizMote Auto-Discovery**, **WizMote MAC Address**, **WizMote Status**, **Clear WizMote Pairing** | Pairing a WizMote. See [WizMote remote](../remote/). |
| **IP**, **ESPN Data** | The panel's IP address, and how much it has downloaded since it started: from ESPN, from MLB and HockeyTech for minor league baseball, AHL, and ECHL teams, and what F1, Stocks & Crypto, the Flight Tracker, and Weather read. It keeps its name, though the device page calls it **Data used**. |
| **Chip Temperature** | The controller's temperature, the reading the panel uses to dim itself when it runs hot. See [Heat and power protection](../brightness-and-clock/#heat-and-power-protection). |

For a minor league baseball, AHL, or ECHL team, **Game Status** follows the game the same way. See [Baseball: minor leagues](../minor-league-baseball/) and [Hockey: AHL and ECHL](../minor-league-hockey/).

While a golf tour is the team, **Game Status** is the tournament in one line, like "TOTO Japan Classic | Round 3 | Leader: Iwai -12", "World Wide Technology Championship | Final | James wins at -20", or "The RSM Classic | Nov 19-22". See [Golf](../golf/).

While a racing series is the team, **Game Status** is the race weekend in one line, like "MSC Cruises Sao Paulo Grand Prix | Practice 2 final | Fastest: Antonelli", "MSC Cruises United States Grand Prix | Race | Leader: Antonelli", "MSC Cruises United States Grand Prix | Final | Antonelli wins", or "NASCAR Cup Series at Miami | Race Sun 3:00p". It changes with the leader or the session, not on every lap. See [Racing](../racing/).

A few diagnostic sensors, the Wi-Fi signal and the free memory readings, are there but turned off until you turn them on in Home Assistant.

The panel also shows a **Microphone Enabled** switch, because the Apollo M-1 carries a microphone. The panel doesn't use it.

Favorites, the timezone, the other ticker switches, the celebrations, the Live games leagues, the panel layout, and the newer settings, like the idle display, the night hours, the second area and its **Full screen** switch, favorite players, bets, and [Weather](../weather/) with its **Weather warnings in the ticker** switch, have no entities. Set them on the device page. Game Status leaves out bets, favorite players' stat lines, and the address line the ticker shows after joining Wi-Fi.

## What you can automate

Game Status changes when a game starts, when someone scores, and when it ends, not on every play, so it makes a good trigger and keeps your history small. Some ideas:

- Flash the room lights or play a sound when Game Status changes during your team's game.
- Turn the panel on before game time and off at bedtime with **Power**, or turn **Brightness** down at night.
- Switch **Team** or **Mode** for the evening's game.
- Install updates on your own schedule with the **Firmware** entity.

## On your network

The panel treats your home network as trusted: Home Assistant and the device page both connect without a password. Anyone on your Wi-Fi can change its settings. Don't expose it to the internet.
