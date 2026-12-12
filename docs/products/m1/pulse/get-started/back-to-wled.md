---
title: Going back to WLED (Apollo Automation Pulse)
description: "Put WLED back on an Apollo M-1 that runs Apollo Automation Pulse, from the same Apollo installer over USB, and switch back to Apollo Automation Pulse again later."
---
# Going back to WLED (Apollo Automation Pulse)

You can put WLED back on your Apollo M-1 any time. It's the same kind of install as putting Apollo Automation Pulse on it: Chrome or Edge on a computer, a USB-C cable that carries data, and about five minutes.

!!! warning

    Going back erases Apollo Automation Pulse and its settings: your Wi-Fi, team, favorites, and the rest. You set WLED up again afterward. Your old WLED presets and settings don't come back. They were erased when you installed Apollo Automation Pulse.

## Put WLED back

1. **Plug the M-1 into the computer.** The M-1's controller has one USB-C port, for both power and data. Unplug it from its power supply and plug it into the computer with a USB-C cable that carries data, straight into the computer, not a hub, dock, or monitor. The computer powers the panel while you install.
2. **Open the installer.** In Chrome or Edge, open the [Apollo installer for the M-1](https://install.apolloautomation.com/#/m-1).
3. **Pick WLED.** Under **Choose your firmware**, click the WLED choice marked **(Rev6 only)**, like **WLED 16.0.1 (Rev6 only)**. It's the one picked when the page opens.
4. **Click Connect & Install.** Pick the M-1 in the list of ports and click **Connect**.
5. **Click Install Apollo M-1.** That's WLED's name for the M-1.
6. **Tick Erase device, then click Next.** Erasing clears Apollo Automation Pulse's settings, so WLED starts fresh.
7. **Click Install** on the **Confirm Installation** screen, and wait about two minutes for **Installation complete!**
8. **Click Next.** The installer may offer to put WLED on your Wi-Fi. When you're done, unplug the M-1 from the computer and plug it back into its own power supply.

From here, [WLED's own setup](../../../setup/getting-started-m1/) takes over, with its own hotspot and settings. Apollo Automation's [M-1 guide](../../../introduction/) covers WLED on the M-1.

The installer can't find the M-1, or the install stops? The same fixes work as for installing Apollo Automation Pulse. See [Troubleshooting the install](../install/#troubleshooting-the-install).

## And back to Apollo Automation Pulse again

Changed your mind? Install Apollo Automation Pulse again the same way, with **Apollo Automation Pulse (formerly Game Day Scoreboard, Rev6 only)** picked. See [Install Apollo Automation Pulse on your M-1](../install/). It starts fresh, so you put it on Wi-Fi and pick your team again.
