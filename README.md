# PALUHA Studios GmbH – Tab5 Companion Firmware

Firmware that turns the [M5Stack Tab5](https://shop.m5stack.com/) into a wireless control panel for live events and studios. By PALUHA Studios.

<video src="https://github.com/user-attachments/assets/1d5eca64-fda7-4809-90d4-bb17b45abb3a" poster="https://raw.githubusercontent.com/paullol123/PALUHA-Studios-GmbH-Tab5-Companion-Firmware/main/docs/presentation-poster.jpg" controls width="100%"></video>

![The Tab5 and its battery](docs/render.gif)

> **Please note**
> - We do not sell the M5Stack Tab5 and are not affiliated with M5Stack. We only develop software for it. The Tab5 has to be bought separately.
> - This software is not a product for sale. It is currently in a testing phase and is not intended to make any money.

## Contents

- [What it does](#what-it-does)
- [Get a license key](#get-a-license-key)
- [Installation](#installation)
- [Updates](#updates)

## What it does

### Companion buttons without a cable

The Tab5 connects over Wi-Fi to [Bitfocus Companion](https://bitfocus.io/companion) and works as a satellite surface: tap, trigger, flip pages. A swipe from the top opens brightness, volume, Wi-Fi and lock.

![Companion buttons and quick panel](docs/buttons.gif)

### Tools for the show

PTZ cameras, Shure wireless, Allen & Heath and Yamaha consoles, Green-GO intercom, internet radio and the Ontime rundown. Each tool can be turned on or off individually. Some of them are still under development.

You connect each tool under **Settings → Connections**, either in the browser (web settings) or directly on the Tab5. Open the entry of the tool, enter its IP address and save. The IP address is shown on the device itself, for example in the network menu of a Yamaha console.

![Connections in the settings: the Yamaha entry opened with its IP address](docs/yamaha-setup.png)

![Tools menu, cameras, wireless and console views](docs/tools.gif)

### Audio playback

Play MP3 and WAV from the SD card through the headphone jack. Upload from a browser or USB stick, trim start and end on the device, or start tracks from Companion.

![Playback and trimming](docs/playback.gif)

### Your own look

Themes, accent colours, a lock screen with PIN, and a notice when an unknown device joins your network.

![Lock screen and themes](docs/themes.gif)

### Hardware

| | |
|---|---|
| ![Tab5 front](docs/hero.jpg) | ![Ports: USB-A, USB-C, headset](docs/ports.jpg) |
| ![Back with NP-F battery](docs/back.jpg) | ![USB stick in the USB-A port](docs/stick.jpg) |

You need an M5Stack Tab5. A microSD card is needed for playback; an NP-F battery is optional.

## Get a license key

Are you interested in the software? Do you want to take part in its development and help us build the perfect show companion? Then get in touch with us. The software only installs and runs with a license key.

**Request a license key on our website:** _link coming soon_

## Installation

<video src="https://github.com/user-attachments/assets/a68fe062-678d-4191-ac70-ceeb095d86ac" poster="https://raw.githubusercontent.com/paullol123/PALUHA-Studios-GmbH-Tab5-Companion-Firmware/main/docs/installation-poster.jpg" controls width="100%"></video>

You need:

- an M5Stack Tab5
- a USB-C **data** cable
- a computer with **Chrome** or **Edge** and an internet connection
- your license key

> Installing erases all settings on the Tab5 (Wi-Fi, license, passwords). The SD card is not touched. If you want your settings back later, download a backup first (web settings → System).

![The installer, step by step](docs/installer.gif)

### 1. Download the installer

Download **[Tab5-Installer.html](https://github.com/paullol123/PALUHA-Studios-GmbH-Tab5-Companion-Firmware/releases/latest/download/Tab5-Installer.html)** and open the file in Chrome or Edge. Choose your language (German or English).

### 2. Enter your license key

Upper and lower case matter. Click **Continue**.

![Installer: enter the license key](docs/installer-1.png)

### 3. Install

1. Connect the Tab5 to the computer with the USB-C cable.
2. Hold the reset button on the Tab5 until the green LED blinks, then let go.
3. Click **Install** and choose the Tab5 in the window that appears. It is called something like "USB JTAG/serial debug unit".
4. Wait until the progress bar is full. Keep the cable connected.

![Installer: install](docs/installer-2.png)

If the installer says the USB port could not be opened, close other Installer tabs and programs that use the Tab5, unplug the cable, plug it in again and try once more.

### 4. Start the Tab5 and pick your Wi-Fi

Press the reset button on the Tab5 once. The Tab5 starts and shows **Connected to the computer** in green. In the installer, the list of Wi-Fi networks the Tab5 finds appears. Pick yours, enter the password and click **Connect**. This can take up to 30 seconds. The Tab5 shows each step on its screen, so you can see that something is happening.

![Installer: pick your Wi-Fi](docs/installer-3.png)

If something does not work, tap **Set up on the Tab5** on the Tab5 screen. Then you enter the license key and the Wi-Fi on the touch screen instead.

### 5. Open the setup assistant

As soon as the Tab5 is in your Wi-Fi, the installer shows **Open setup assistant**. Your computer must be in the same Wi-Fi. The assistant guides you step by step. You can also scan the QR code from the Tab5 with your phone. When you finish the setup in the browser, the Tab5 starts on its home screen.

### Optional: Companion module for playback

To start tracks from Companion, download `tab5-playback-….tgz` from the [latest release](https://github.com/paullol123/PALUHA-Studios-GmbH-Tab5-Companion-Firmware/releases/latest) and import it in Companion under **Modules → Import module package**.

Then create a new connection **Tab5 Playback** in Companion and enter the IP address, the port (8088) and the token of your Tab5. You find these three values on the Tab5 itself: open **Playback**, tap **Edit**, and the token is shown in the gray line below the buttons. During setup, the Tab5 shows them as well on the page about the Playback module. In the browser you find the token under **Settings → Connections → Companion → Token for Companion**.

## Updates

The Tab5 checks for new versions itself. Open **Settings → System**, search for updates and tap **Install**.
