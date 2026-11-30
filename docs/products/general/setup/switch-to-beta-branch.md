---
title: Switch to beta firmware
description: How to switch your Apollo device to beta firmware to try new features early, and how to switch back.
---
# Switch to beta firmware

Beta firmware gets new features and fixes before they reach Stable. It's a great way to help us test, and you can switch back at any time.

## With the Firmware Channel setting

This is the simpler way. Use it if your device has a **Firmware Channel** setting on its device page, like the CAST-1 or NFC-1.

<video src="/assets/firmware-channel-walkthrough.mp4" poster="/assets/firmware-channel-walkthrough-poster.jpg" autoplay loop muted playsinline aria-label="Setting Firmware Channel to Beta, pressing Firmware Update, and the update installing until it shows Up-to-date" style="width: 100%; max-width: 100%; border-radius: 6px;"></video>

1\. Open your device in Home Assistant: go to **Settings** > **Devices & services** > **ESPHome** and select it.

[![Open your Home Assistant instance and show an integration.](https://my.home-assistant.io/badges/integration.svg)](https://my.home-assistant.io/redirect/integration/?domain=esphome)

2\. Under **Configuration**, set **Firmware Channel** to **Beta**.

![Firmware Channel set to Beta in the Configuration card, outlined in red](/assets/firmware-channel-select-beta.webp)

3\. Select **Press** next to **Firmware Update**.

![The Firmware Update row with its Press button outlined in red](/assets/firmware-channel-press-firmware-update.webp)

4\. Wait about a minute while it installs and restarts. It's done when **Firmware Update** shows **Up-to-date**.

![Firmware Update showing Installing, then Up-to-date](/assets/firmware-channel-installing.gif)

!!! tip "Switching back to Stable"

    Set **Firmware Channel** to **Stable** and select **Press** next to **Firmware Update** again. Your device installs the current stable release, even if it's older than the beta.

!!! note "No Press button?"

    Some devices only have the **Firmware Update** entity. Select it and choose **Install** once the beta version shows up.

!!! note "On the NFC-1, press Reinstall Firmware"

    The NFC-1 names this button **Reinstall Firmware**. After you change **Firmware Channel**, press **Reinstall Firmware** instead of **Firmware Update**. See [Update the NFC-1 firmware](../../../nfc1/setup/updating-firmware/#switch-to-beta-firmware).

## With ESPHome Device Builder

Use this if your device doesn't have a **Firmware Channel** setting, or if you build its firmware yourself.

1\. In Home Assistant open the **ESPHome Device Builder** app.

[![Open your Home Assistant instance and show the dashboard of an app.](https://my.home-assistant.io/badges/supervisor_app.svg)](https://my.home-assistant.io/redirect/supervisor_app/?app=5c53de3b_esphome&repository_url=https%3A%2F%2Fgithub.com%2Fesphome%2Fhome-assistant-addon)

!!! tip "Make sure you are running the latest version of ESPHome"

    You should be fully up to date with the ESPHome Device Builder before updating our sensors for ideal performance and ease of troubleshooting!

2\. Find the sensor you want to edit and click the "**EDIT**".

![ESPHome Device Builder dashboard with the Edit button on a PLT-1 card outlined in red](/assets/switch-to-beta-pic-1.png)

!!! danger "This is code and requires you to follow the directions carefully."

    Editing the YAML here means even a space matters. Follow the guide exactly as shown and ask questions if you need help!

3\. Look for the line that starts with packages and the line below it and put a \# in front of each line as shown in the second image below.

![PLT-1 YAML in ESPHome Device Builder with the packages lines outlined in red](/assets/switch-to-beta-pic-2.png)

![PLT-1 YAML in ESPHome Device Builder with the two packages lines commented out using #](/assets/switch-to-beta-pic-3.png)

4\. Select your product below, copy the code, and paste it below the two lines you just commented out.

=== "AIR-1"

    ```yaml
    packages:
      ApolloAutomation.AIR-1:
        url: https://github.com/ApolloAutomation/AIR-1
        ref: beta
        files: [Integrations/ESPHome/AIR-1.yaml]
        refresh: 1min
    ```

=== "BTN-1"

    ```yaml
    packages:
      ApolloAutomation.BTN-1:
        url: https://github.com/ApolloAutomation/BTN-1
        ref: beta
        files: [Integrations/ESPHome/BTN-1_Minimal.yaml]
        refresh: 1min
    ```

=== "MSR-2"

    ```yaml
    packages:
      ApolloAutomation.MSR-2:
        url: https://github.com/ApolloAutomation/MSR-2
        ref: beta
        files: [Integrations/ESPHome/MSR-2.yaml]
        refresh: 1min
    ```

=== "MTR-1"

    ```yaml
    packages:
      ApolloAutomation.MTR-1:
        url: https://github.com/ApolloAutomation/MTR-1
        ref: beta
        files: [Integrations/ESPHome/MTR-1.yaml]
        refresh: 1min
    ```

=== "NFC-1"

    ```yaml
    packages:
      ApolloAutomation.NFC-1:
        url: https://github.com/ApolloAutomation/NFC-1
        ref: beta
        files: [Integrations/ESPHome/NFC-1.yaml]
        refresh: 1min
    ```

=== "PLT-1 / PLT-1B"

    **PLT-1:**

    ```yaml
    packages:
      ApolloAutomation.PLT-1:
        url: https://github.com/ApolloAutomation/PLT-1
        ref: beta
        files: [Integrations/ESPHome/PLT-1_Minimal.yaml]
        refresh: 1min
    ```

    **PLT-1B:**

    ```yaml
    packages:
      ApolloAutomation.PLT-1:
        url: https://github.com/ApolloAutomation/PLT-1
        ref: beta
        files: [Integrations/ESPHome/PLT-1B_Minimal.yaml]
        refresh: 1min
    ```

=== "PUMP-1"

    ```yaml
    packages:
      ApolloAutomation.PUMP-1:
        url: https://github.com/ApolloAutomation/PUMP-1
        ref: beta
        files: [Integrations/ESPHome/PUMP-1_Minimal.yaml]
        refresh: 1min
    ```

=== "R PRO-1"

    **Ethernet:**

    ```yaml
    packages:
      ApolloAutomation.R_PRO-1:
        url: https://github.com/ApolloAutomation/R_PRO-1
        ref: beta
        files: [Integrations/ESPHome/R_PRO-1_ETH.yaml]
        refresh: 1min
    ```

    **Wi-Fi:**

    ```yaml
    packages:
      ApolloAutomation.R_PRO-1:
        url: https://github.com/ApolloAutomation/R_PRO-1
        ref: beta
        files: [Integrations/ESPHome/R_PRO-1_W.yaml]
        refresh: 1min
    ```

=== "TEMP-1 / TEMP-1B"

    **TEMP-1:**

    ```yaml
    packages:
      ApolloAutomation.TEMP-1:
        url: https://github.com/ApolloAutomation/TEMP-1
        ref: beta
        files: [Integrations/ESPHome/TEMP-1_Minimal_R2.yaml]
        refresh: 1min
    ```

    **TEMP-1B:**

    ```yaml
    packages:
      ApolloAutomation.TEMP-1:
        url: https://github.com/ApolloAutomation/TEMP-1
        ref: beta
        files: [Integrations/ESPHome/TEMP-1B_Minimal_R2.yaml]
        refresh: 1min
    ```

!!! warning "Do not change the name or friendly_name!"

    Changing the name can cause the install to fail due to mDNS issues. If you want to rename your device, [follow this guide](https://wiki.apolloautomation.com/products/general/setup/renaming-apollo-devices/) instead.

![PLT-1 YAML in ESPHome Device Builder with the new beta packages block pasted below the commented lines](/assets/switch-to-beta-pic-4.png)

5\. Click save then install in the top right and click **Wirelessly** when prompted.

![Clicking Save, then Install, then Wirelessly in ESPHome Device Builder to start the install](/assets/click-save-then-install-gif.gif)

6\. Once you see "**INFO OTA successful**" you are done. Click "**STOP**" in the bottom right to exit.

![ESPHome Device Builder install log with INFO OTA successful and the Stop button outlined](/assets/switch-to-beta-pic-7.png)
