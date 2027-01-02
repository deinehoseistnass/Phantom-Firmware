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

Cannot connect? See [Force flash mode](#force-flash-mode).

### With the Windows app
1. Download `Phantom-Flasher-Setup.exe` from [Releases](https://github.com/deinehoseistnass/Phantom-Firmware/releases/latest) and run it (Windows 10 or 11, 64-bit). Windows shows a warning because the installer is not signed: click **More info → Run anyway**.
2. Turn on your device, connect it via USB-C and click **Install**.

After that, the app shows new versions automatically. If an app update fails, download and run the latest installer once.

### As a .bin file
One file with everything in it, for esptool or another ESP32 flash tool.
1. Download [Phantom-OS-0.9.7.bin](https://github.com/deinehoseistnass/Phantom-Firmware/raw/main/download/Phantom-OS-0.9.7.bin).
2. Connect your device via USB-C and write the file to address `0x0`:

```
esptool --chip esp32s3 write-flash 0x0 Phantom-OS-0.9.7.bin
```

On esptool 4 and older the command is `write_flash`. This replaces the current firmware, including a Multiboot setup, and resets the settings of Phantom OS.

SHA-256: `ba39ebaa4358db22212fbbbc672ea25aef91fe51b1f1c629c19978faccc22cab`

## Force flash mode
Use this if the flasher cannot connect, or if you forgot your lock code. It works with every version, even if the device does not start anymore or Soft Flash Lock (coming in 0.9.8) is on.

1. Connect your device via USB-C.
2. **Hold down the knob** and keep holding it.
3. Briefly press the **RST** button on the back of the device.
4. Release the knob. The screen stays black, this is normal: the device is now in flash mode.
5. Open the [Web Flasher](https://deinehoseistnass.github.io/Phantom-Firmware/) or the Windows app and connect. The device may show up as a new port.
6. **Forgot your lock code?** Turn on **Erase everything**. This removes the code, but also your settings, the saved Wi-Fi and other systems. Files on the microSD card are kept. If you only want to repair or update Phantom OS, leave it off.
7. Click **Install** and wait until it is finished.
8. If the screen stays black afterwards, press **RST** once without holding the knob.

If the device is not found, try another USB-C cable (some only charge) and repeat steps 2 to 4.

## Features
- **Wi-Fi:** network scan and channel usage
- **Bluetooth:** device scan, tracker finder, locate a device by signal strength, read services, remote for music, slides, scrolling and camera
- **Sub-GHz:** live spectrum, frequency finder, signal recording and decoding, sending of recognised fixed codes in the 433 and 868 MHz bands. Rolling codes are receive-only.
- **Infrared:** universal TV remote for about 100 brands, learn and send remote control buttons, `.ir` files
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
