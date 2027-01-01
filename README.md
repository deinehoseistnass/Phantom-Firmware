# Phantom Firmware

Custom firmware for the LILYGO T-Embed CC1101 Plus with a dark, glass-style interface.

### [Install it from your browser](https://deinehoseistnass.github.io/Phantom-Firmware/)

There is also **Phantom Flasher**, a Windows app with a live view of the device screen.

![Phantom Flasher](bilder/flasher.png)

![Phantom OS](bilder/phantom-os.png)

The device interface and the app are available in English and German.

> Phantom OS is still in development (0.9). Please report problems under [Issues](https://github.com/deinehoseistnass/Phantom-Firmware/issues).

## Installation

### In the browser
Works on a computer with Chrome, Edge or a current Firefox. Nothing to install.
1. Turn on your device and connect it via USB-C.
2. Open the [Web Flasher](https://deinehoseistnass.github.io/Phantom-Firmware/), click **Connect device** and choose **USB JTAG/serial debug unit**.
3. Click **Install**.

### With the Windows app
1. Download `Phantom-Flasher-Setup.exe` from [Releases](https://github.com/deinehoseistnass/Phantom-Firmware/releases/latest) and run it (Windows 10 or 11, 64-bit). Windows shows a warning because the installer is not signed: click **More info → Run anyway**.
2. Turn on your device, connect it via USB-C and click **Install**.

After that, the app shows new versions automatically. If an app update fails, download and run the latest installer once.

### As a .bin file
One file with everything in it, for esptool or another ESP32 flash tool.
1. Download [Phantom-OS-0.9.5.bin](https://github.com/deinehoseistnass/Phantom-Firmware/raw/main/download/Phantom-OS-0.9.5.bin).
2. Connect your device via USB-C and write the file to address `0x0`:

```
esptool --chip esp32s3 write-flash 0x0 Phantom-OS-0.9.5.bin
```

On esptool 4 and older the command is `write_flash`. This replaces the current firmware, including a Multiboot setup, and resets the settings of Phantom OS.

SHA-256: `40e5735cf769d0fbcb5a71848ea5651d9661d6c7b3a9d22a1641b53833f12dfc`

## Features
- **Wi-Fi:** network scan and channel usage
- **Bluetooth:** device scan, tracker finder, locate a device by signal strength, read services, remote for music, slides, scrolling and camera
- **Sub-GHz:** live spectrum, frequency finder, signal recording and decoding, sending of recognised fixed codes in the 433 and 868 MHz bands. Rolling codes are receive-only.
- **Infrared:** learn and send remote control buttons, `.ir` files
- **NFC:** read and write tags, emulate a tag with a link, text, Wi-Fi access or contact
- **2.4 GHz:** live spectrum with marker, waterfall, best Wi-Fi and Zigbee channel, track a signal. Beta: chat and Pong duel between two Phantom devices without Wi-Fi (not encrypted)
- **Games:** Snake, Bricks, Flight, Vault, Meteors, Runner, Pong, Tower and Memory
- **Files:** file manager for the microSD card
- **More:** lock code, themes, live screen on the PC

## Multiboot
Drag other firmware into **Multiboot** in the Web Flasher or the app as `.bin` files. The flash memory is partitioned automatically, and a boot menu appears when you turn the device on. The files must be built for the T-Embed CC1101 Plus and are not provided here.

## Good to know
- For the T-Embed CC1101 **Plus** only. Installing replaces your current firmware. Use at your own risk.
- Use the radio, infrared and NFC features only with your own devices or with permission.
- The app checks GitHub for new versions on startup and every 30 minutes. It sends no other data. Files you add in the Web Flasher stay in your browser.
- `index.json` is digitally signed with `index.sig`. The app only accepts versions with a valid signature.
- This is an independent project and is not affiliated with LILYGO.

Licenses of the software used: [lizenzen/README.md](lizenzen/README.md)
