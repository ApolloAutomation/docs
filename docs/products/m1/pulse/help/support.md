---
title: Get support (Apollo Automation Pulse)
description: "How to get help with Apollo Automation Pulse: Apollo Automation's support for the Apollo M-1, GitHub issues for firmware bugs, what to include, and where to find the crash report."
---
# Get support (Apollo Automation Pulse)

Try [Troubleshooting](../troubleshooting/) and [What the panel is telling you](../panel-messages/) first. Most problems have a fix there.

## Bought an Apollo M-1?

For anything about the hardware, like lines or dead pixels that a restart and reseating don't fix, a missing or damaged part, or an order, contact Apollo Automation:

- **Email:** [support@apolloautomation.com](mailto:support@apolloautomation.com)
- **Contact page:** [Contact Apollo Automation support](../../../../general/contact-us/contact-us-support/)
- **Discord:** Apollo Automation's [Discord community](https://link.apolloautomation.com/discord), for live help from the team and other owners
- **Forum:** Apollo Automation's [forum](https://forum.apolloautomation.com/), for questions and tips

General questions about using the panel are welcome there too. For a bug in the firmware, open an issue on GitHub, below.

## Open an issue on GitHub

Firmware bugs and feature requests go on GitHub. [Open an issue](https://github.com/ApolloAutomation/gameday-scoreboard-main/issues) and pick the bug or feature form. Issues are public, so leave out Wi-Fi passwords. Running it on a board you built yourself? See the [DIY pages](https://apolloautomation.github.io/gameday-scoreboard-main/docs/diy/) in the Apollo Automation Pulse docs.

Include what you can of this:

- **What happened.** What the panel was doing, and what it said on the screen.
- **The firmware version.** It's in the Device card on the device page, next to **Firmware**.
- **The panel layout.** Which picture is picked under **Matrix** in the Setup card: **One 64x64 panel**, **One 128x64 panel**, **Three wide**, **Four wide**, or **Two rows of two**, and for two rows of two, **How the rows are mounted**.

![The Matrix pictures in the Setup card](/assets/m1-pulse-page-setup-matrix.png)

*The Matrix pictures in the Setup card, with One 128x64 panel picked.*

A photo of the panel showing the problem helps too.

### The crash report

If the panel restarted by itself, after a crash, a freeze, or a power dip, it keeps a crash report about the last one, even across an unplug, until the report is cleared. Open `http://<your panel's address>/gameday/crash` in a browser, like `http://gameday-2f6a70.local/gameday/crash`, and paste what it shows into your issue. A `count` of 0 means no crash is saved. Otherwise `count` is how many such restarts there have been since the report was last cleared.
