# Phantom Firmware

Custom firmware for the LILYGO T-Embed CC1101 Plus with a dark, glass-style interface. This page provides the ready-made versions for **Phantom Flasher**, the Windows app that installs them.

![Phantom Flasher](bilder/flasher.png)

> The device interface and the app are currently in German only.

## Installation
1. Download `Phantom-Flasher-Setup.exe` from [Releases](https://github.com/deinehoseistnass/Phantom-Firmware/releases/latest) and run it (Windows 10 or 11, 64-bit). Windows shows a warning because the installer is not signed: click **More info → Run anyway**.
2. If **App-Update** appears at the top of the app, click it to get the latest version.
3. Turn on your device, connect it via USB-C and click **Installieren** (Install).

After that, the app shows new versions automatically.

## Features
- **Wi-Fi:** network scan and channel usage
- **Bluetooth:** scan for nearby devices
- **Sub-GHz:** live spectrum, frequency finder, signal recording (receive only)
- **Infrared:** learn and send remote control buttons
- **NFC:** read tags
- **2.4 GHz:** live spectrum
- **Files:** file manager for the microSD card

## Multiboot
Drag other firmware into **Multiboot** in the app as `.bin` files. The flash memory is partitioned automatically, and a boot menu appears when you turn the device on. The files must be built for the T-Embed CC1101 Plus and are not provided here.

## Good to know
- For the T-Embed CC1101 **Plus** only. Installing replaces your current firmware. Use at your own risk.
- Use the radio, infrared and NFC features only with your own devices or with permission.
- The app checks GitHub for new versions on startup and every 30 minutes. It sends no other data.
- `index.json` is digitally signed with `index.sig`. The app only accepts versions with a valid signature.
- This is an independent project and is not affiliated with LILYGO.

Licenses of the software used: [lizenzen/README.md](lizenzen/README.md)
