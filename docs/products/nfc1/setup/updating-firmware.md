---
title: Update the NFC-1 firmware
description: Install Apollo NFC-1 firmware updates over the air from Home Assistant, switch between the Stable and Beta channels, and fix updates that never show up.
---
# Update the NFC-1 firmware

Your Apollo NFC-1 updates itself over the air, with no computer and no cable. New releases show up on its device page in Home Assistant, and you choose whether to follow the tested **Stable** channel or try new features early on **Beta**.

!!! note "Before you start"

    Your NFC-1 needs to be on your Wi-Fi and added to Home Assistant. The [getting started guide](../getting-started/) walks you through it.

## Install an update

The NFC-1 checks for new firmware each time it connects to Wi-Fi and each time you change **Firmware Channel**. When a newer version is out, its **Firmware Update** entity shows it.

1\. Open your NFC-1 in Home Assistant: go to **Settings → Devices & services → ESPHome** and select it.

[![Open your Home Assistant instance and show an integration.](https://my.home-assistant.io/badges/integration.svg)](https://my.home-assistant.io/redirect/integration/?domain=esphome)

2\. Select **Firmware Update**. If a new version is available, click **Install**.

3\. Wait while the NFC-1 downloads the update and restarts. It's done when **Firmware Update** shows it's up to date.

Check **Apollo Firmware Version** under **Diagnostic** to see the build you're on now.

## Switch to beta firmware

Beta firmware gets new features and fixes before they reach Stable, along with the rough edges that come with that. You can switch back at any time.

1\. On the NFC-1's device page, under **Configuration**, set **Firmware Channel** to **Beta**.

2\. Press **Reinstall Firmware**.

3\. Wait while the NFC-1 installs the latest beta and restarts. **Apollo Firmware Version** shows the new build once it's back.

From now on, **Firmware Update** offers new beta releases as they come out.

!!! tip "Switching back to Stable"

    Set **Firmware Channel** to **Stable** and press **Reinstall Firmware** again. The NFC-1 installs the current stable release, even if it's older than the beta you're on.

!!! warning "Use Reinstall Firmware, not Firmware Update, to change channels"

    **Reinstall Firmware** waits until the NFC-1 has fetched the new channel's details before it installs anything, so you always get firmware from the channel you picked. If it can't fetch them within 20 seconds, it installs nothing and your NFC-1 stays on the firmware it has. Check its network connection and press **Reinstall Firmware** again.

## If no update ever appears

The NFC-1 fetches its update details over HTTPS (port 443). Stable releases come from `apolloautomation.github.io`. Beta releases come from `github.com`, which hands the download on to `release-assets.githubusercontent.com`. If your NFC-1 is on a network that blocks outbound traffic from smart home devices, the check fails and **Firmware Update** never offers the new version. Allow the NFC-1 to reach those hosts on port 443.

[Firmware updates not appearing](../../../general/troubleshooting/firmware-updates-not-appearing/) covers more checks, including what changes once you take control of the NFC-1 in ESPHome Device Builder.

!!! success "Next step: start fresh over USB"

    If your NFC-1 stops responding and can't update over the air, flash it again from your browser with the Apollo installer.

    [Factory re-flash the NFC-1](../../troubleshooting/nfc1-reflash/){ .md-button .md-button--primary }

[Join our Discord if you need more help! :simple-discord:](https://link.apolloautomation.com/discord){ .md-button }
