1\. Open your device in Home Assistant: go to **Settings → Devices & services → ESPHome** and select it.

[![Open your Home Assistant instance and show an integration.](https://my.home-assistant.io/badges/integration.svg)](https://my.home-assistant.io/redirect/integration/?domain=esphome)

2\. Under **Configuration**, turn on **Bluetooth Proxy**.

![Configuration card on the device page with the Bluetooth Proxy switch turned on](/assets/bluetooth-proxy-switch-on.png)

The device starts scanning for Bluetooth devices within a few seconds, with no restart. It remembers the setting, so the proxy comes back on by itself after a restart or power cut. Turn **Bluetooth Proxy** off to stop it.

!!! success "Verify it works"

    Open the **Bluetooth advertisement monitor** with the button below to watch nearby BLE devices roll in through your device. Anything that shows up is ready to add under **Settings → Devices & services → Bluetooth** like any other device.

    [![Open your Home Assistant instance and show your Bluetooth Advertisements.](https://my.home-assistant.io/badges/bluetooth_advertisement_monitor.svg)](https://my.home-assistant.io/redirect/bluetooth_advertisement_monitor/)
