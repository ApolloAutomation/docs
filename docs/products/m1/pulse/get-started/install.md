---
title: Install Apollo Automation Pulse on your M-1
description: "Step by step: install Apollo Automation Pulse on an Apollo M-1 that runs WLED, from Chrome or Edge on a computer over USB, then put it on your Wi-Fi."
---
# Install Apollo Automation Pulse on your M-1

A new Apollo M-1 comes with WLED on it. To turn it into Apollo Automation Pulse (formerly Game Day Scoreboard), you install the firmware once from a web browser on your computer, over a USB-C cable. It takes about five minutes and needs no other software. Installing replaces WLED, and you can [go back to WLED](../back-to-wled/) any time. After this one install, the panel updates itself over Wi-Fi. Come back to this page too if the panel won't start, or if you want to start over with a clean install.

!!! note "Before you start"

    - **An Apollo M-1 with a Rev6 controller.** The revision is printed on the back of the controller. A Rev4 controller can't run Apollo Automation Pulse. See [Which controller do I have?](#which-controller-do-i-have)
    - **The controller on the panel.** If your controller came separately, gently press it onto the back of the panel first.
    - **A USB-C cable that carries data.** Many cables only charge, and then the computer never sees the M-1. A cable you have used to move files is a safe pick.
    - **A Windows, Mac, Linux, or ChromeOS computer with Chrome or Edge.** A phone or tablet can't do the install, and neither can Safari or Firefox.
    - **Your Wi-Fi name and password.** The panel joins 2.4 GHz networks only. A router or mesh system with one name for both 2.4 and 5 GHz works.

## Install walkthrough

<video src="/assets/m1-pulse-install-walkthrough.mp4" poster="/assets/m1-pulse-install-walkthrough-poster.jpg" controls muted playsinline preload="metadata" aria-label="The install, step by step: the installer's screens from picking the firmware to Visit Device, the panel starting up and joining Wi-Fi meanwhile, its device page code, and a team's next game"></video>

*A one-minute walkthrough made from the installer's screens and the panel's own screen renders, with no sound.*

## Install it, step by step

1. **Plug the M-1 into the computer.** The M-1's controller has one USB-C port, for both power and data. Unplug it from its power supply and plug it into the computer with a USB-C cable that carries data, straight into the computer, not a hub, dock, or monitor. The computer powers the panel while you install. On a build with more than one panel, the other panels' power can stay plugged in.
2. **Open the installer.** In Chrome or Edge, open the [Apollo installer for the M-1](https://install.apolloautomation.com/#/m-1).
3. **Pick the firmware.** Under **Choose your firmware**, click **Apollo Automation Pulse (formerly Game Day Scoreboard, Rev6 only)**. WLED is picked when the page opens, so check that Apollo Automation Pulse is the highlighted choice.

    ![The firmware choices with Apollo Automation Pulse (formerly Game Day Scoreboard, Rev6 only) picked](/assets/m1-pulse-installer-pick-firmware.png)

    *The installer's firmware choices with Apollo Automation Pulse (formerly Game Day Scoreboard, Rev6 only) picked.*

4. **Click Connect & Install.** The browser opens a list of the USB ports it can see. The M-1 usually has `usbmodem`, `COM`, or **USB JTAG/serial** in its name. Pick it and click **Connect**. If you see more than one, unplug the M-1, note which one goes away, and plug it back in. Nothing listed? See [The installer can't find the controller](#the-installer-cant-find-the-controller).

    ![The Connect & Install button](/assets/m1-pulse-installer-connect-button.png)

    *The installer's Connect & Install button.*

5. **Click Install Apollo Automation Pulse.** The installer may first list what's on the M-1 now, with choices like **Visit Device** and **Change Wi-Fi**. Those belong to the firmware it runs now, WLED on a new M-1, so skip them and click **Install Apollo Automation Pulse**.

    ![The installer's list with Install Apollo Automation Pulse](/assets/m1-pulse-installer-dashboard.png)

    *The installer's first list. Yours may also show WLED's choices.*

6. **Click Install.** The **Confirm Installation** screen says that all data on the device will be erased. That's WLED being replaced. Click **Install**.

    ![The Confirm Installation screen](/assets/m1-pulse-installer-confirm.png)

    *The installer's Confirm Installation step.*

7. **Wait about two minutes.** The installer shows **Erasing**, then how far it has got as it writes. Keep the installer's tab in front and the cable plugged in until it says **Installation complete!**

    ![The installer writing the firmware, 40% done](/assets/m1-pulse-installer-progress.png)

    *The installer partway through writing the firmware.*

8. **Click Next.**

    ![Installation complete! with the Next button](/assets/m1-pulse-installer-complete.png)

    *Installation complete! with the Next button.*

9. **Put the panel on your Wi-Fi.** Under **Configure Wi-Fi**, pick your network under **Network**, type its **Password**, and click **Connect**. Don't see this step? See [No Wi-Fi step after the install](#no-wi-fi-step-after-the-install).

    ![The Configure Wi-Fi screen with Network and Password](/assets/m1-pulse-installer-wifi.png)

    *The installer's Configure Wi-Fi step, with a sample network name.*

10. **Click Visit Device.** When the installer says **Device connected to the network!**, click **Visit Device**. The panel's own web page, the device page, opens in a new tab. Bookmark it, then [pick your team](../pick-your-team/). You can skip **Add to Home Assistant** unless you use Home Assistant.

    ![Device connected to the network! with Visit Device](/assets/m1-pulse-installer-connected.png)

    *The installer once the panel is on your Wi-Fi.*

That's the install. When you're done, unplug it from the computer and plug it back into its own power supply. Your Wi-Fi and team stay.

## What you'll see on the panel

Once the install finishes, the panel starts up, running from the computer. It shows **APOLLO PULSE** and **Starting**, with Apollo, the Apollo Automation dog, beside the words. On a single 64x64 panel, Apollo and the words take turns.

<div class="grid" markdown>

<figure markdown="span">
![Start-up on one 64x64 panel](/assets/m1-pulse-startup-64x64.gif)
<figcaption>Starting up, 64x64</figcaption>
</figure>

<figure markdown="span">
![Start-up screen with Apollo and the progress bar](/assets/m1-pulse-startup-128x64.webp)
<figcaption>Starting up, 128x64</figcaption>
</figure>

</div>

*The start-up screen. Drawn by the panel's software.*

While it joins the network you gave the installer, it says **JOINING** and the network's name. After a restart it says **Connecting to** and the name instead. Once it's on your Wi-Fi, it shows its IP address, like `192.168.1.50`, and a QR code that opens it. Scan the code with your phone's camera, or type the address into a browser, with the phone on the same Wi-Fi, to open the device page and pick your team.

<div class="grid" markdown>

<figure markdown="span">
![Joining the home Wi-Fi](/assets/m1-pulse-joining-128x64.webp)
<figcaption>Joining, 128x64</figcaption>
</figure>

<figure markdown="span">
![To set it up, open the panel's address or scan the code](/assets/m1-pulse-device-page-qr-128x64.webp)
<figcaption>On your Wi-Fi, 128x64</figcaption>
</figure>

</div>

*JOINING, then the panel's address and its code.*

If the panel isn't on Wi-Fi yet, it shows two setup steps and a small QR code. Step 1 is to join its own hotspot, named **Apollo Pulse** plus six letters and numbers, like `Apollo Pulse 2f6a70`, from your phone's Wi-Fi list. Step 2 is the setup page, `192.168.4.1`, which usually opens by itself once you've joined; the code opens it too. On a single 64x64 panel it's all on one card, with the code at the bottom. Carry on from [Use the panel's hotspot](../connect-to-wifi/#use-the-panels-hotspot).

<div class="grid" markdown>

<figure markdown="span">
![Setup card on one 64x64 panel](/assets/m1-pulse-setup-64x64.webp)
<figcaption>Setup, 64x64</figcaption>
</figure>

<figure markdown="span">
![Setup screen: join the hotspot, then open 192.168.4.1](/assets/m1-pulse-setup-qr-128x64.webp)
<figcaption>Setup, 128x64</figcaption>
</figure>

</div>

*The setup steps. Your panel shows its own six characters, and its own code.*

## Panel bigger than one 64x64?

The M-1 starts set up for one 64x64 panel. On a 128x64 panel, or two to four panels, the picture shows twice side by side, or on only part of the board, until you change it. That's expected, and either code works.

1. Open the device page.
2. Tap **Setup** to open that card.
3. Under **Matrix**, click the picture that matches your panels: **One 64x64 panel**, **One 128x64 panel**, **Three wide**, **Four wide**, or **Two rows of two**.
4. Confirm. The panel restarts with that layout.

![The Matrix pictures in the Setup card](/assets/m1-pulse-page-setup-matrix.png)

*The Matrix pictures in the Setup card.*

See [Panel sizes](../../using/panel-sizes/).

## Other controllers

### Which controller do I have?

The Apollo M-1 is Apollo Automation's controller, with its revision, Rev6, printed on the back. An older Rev4 controller wires the panel to different pins and can't run Apollo Automation Pulse. Keep WLED on it: in the same installer, pick **WLED-MM 14.5.1 (Rev4)**.

Running it on a board you built yourself? See the [DIY pages](https://apolloautomation.github.io/gameday-scoreboard-main/docs/diy/) in the Apollo Automation Pulse docs.

## Troubleshooting the install

A failed or half-finished install doesn't harm the M-1. Fix the cause and run the install again from step 2. More detail is in [Troubleshooting](../../help/troubleshooting/#the-installer-cant-find-the-controller).

### The installer can't find the controller

1. Try another USB-C cable. A cable that only charges is the most common cause.
2. Plug into a USB port on the computer itself, not a hub, dock, or monitor.
3. Close any other tab with an installer open, then click **Connect & Install** again.
4. On Linux, add your user to the `dialout` group with `sudo usermod -a -G dialout $USER`, then log out and back in.
5. Still nothing? Start the controller in [boot mode](../../../troubleshooting/m1-boot-mode/). Unplug the USB-C cable from the M-1. Press and hold the boot button on the controller (on the M-1, the left button), plug the cable back in while you hold it, then let go. Click **Connect & Install** again.

### The install fails or stops

If the installer says **Failed to initialize**, sits at **Preparing installation**, or ends with **Installation failed**:

1. Close the installer's window, unplug the M-1, and plug it back in.
2. Start it in boot mode, as in step 5 above, and install again.
3. Keep the installer's tab in front while it works.

### No Wi-Fi step after the install

The installer only offers Wi-Fi when the new firmware answers it in time, which often doesn't happen after a boot-mode install. Nothing is wrong: you see the installer's short list again instead.

1. Close the installer.
2. After a boot-mode install, the controller may not restart by itself. Unplug the cable and plug it back in, into the computer or the M-1's own power supply. The panel starts and shows the setup steps with a QR code.
3. Put it on your Wi-Fi from its own **Apollo Pulse** hotspot. See [Use the panel's hotspot](../connect-to-wifi/#use-the-panels-hotspot).

### My network isn't in the list

The panel only sees 2.4 GHz networks. Turn on 2.4 GHz in your router's settings if it's 5 GHz only, or move the panel closer to the router for setup. Use your main network, not a guest network. See [Use 2.4 GHz Wi-Fi](../connect-to-wifi/#use-24-ghz-wi-fi).

### The installer picked WLED, or I have a Rev4

If the panel still shows WLED, the WLED choice was highlighted when you clicked **Connect & Install**. Run the install again with **Apollo Automation Pulse (formerly Game Day Scoreboard, Rev6 only)** picked. A Rev4 controller can't run Apollo Automation Pulse; see [Which controller do I have?](#which-controller-do-i-have)

### The installer says This browser can't flash over USB

The installer needs Chrome or Edge on a computer. Open the same page in one of those.

### The panel is dark, or the picture shows twice

- **Dark:** after a boot-mode install, the controller may not restart by itself. Unplug the cable and plug it back in, into the computer or its own power supply, and it starts. Still dark? Check the controller is a Rev6, then see [The panel won't start](../../help/troubleshooting/#the-panel-wont-start).
- **The picture shows twice, or half the board is blank:** pick your panel size. See [Panel bigger than one 64x64?](#panel-bigger-than-one-64x64)

Still stuck? See [Get support](../../help/support/).

## Going back to WLED

You can put WLED back any time from the same installer, over USB the same way. It erases Apollo Automation Pulse and its settings. See [Going back to WLED](../back-to-wled/).

## Questions

**Does this erase WLED and its settings?**

Yes. Installing replaces WLED with Apollo Automation Pulse and erases WLED's presets and settings. See [What a USB install erases](../../help/faq/#what-does-a-usb-install-erase).

**Can I go back to WLED?**

Yes, any time, from the same Apollo installer. See [Going back to WLED](../back-to-wled/).

**Do I need Home Assistant?**

No. The panel gets its scores by itself and has its own device page. Home Assistant is optional. See [Does it need Home Assistant?](../../help/faq/#does-it-need-home-assistant)

**Which browsers work, and can I use a phone?**

The install needs Chrome or Edge on a computer. A phone can't install it, but once it's installed, a phone is all you need to put the panel on Wi-Fi and pick your team. See [Connect your panel to Wi-Fi](../connect-to-wifi/).

**How long does it take?**

About five minutes, and the install itself about two.

**Do later updates need the cable?**

No. The panel updates itself over Wi-Fi from its device page, or on its own overnight if you turn that on. See [Updates](../../using/updates/).

**Will updates keep my settings?**

Yes. An update over Wi-Fi keeps your team, favorites, Wi-Fi, and every other setting. Only an install over USB, like this one, starts fresh. See [Will it update itself?](../../help/faq/#will-it-update-itself)

**What if I have a Rev4?**

A Rev4 controller can't run Apollo Automation Pulse. Keep WLED on it with **WLED-MM 14.5.1 (Rev4)** in the same installer. See [Which controller do I have?](#which-controller-do-i-have)

!!! success "Next step: pick your team"

    With the panel on your Wi-Fi, choose the team it follows on its device page, from any phone or computer on the same network.

    [Pick your team](../pick-your-team/){ .md-button .md-button--primary }
