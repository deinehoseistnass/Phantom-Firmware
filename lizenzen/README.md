# Third-party software

**Phantom OS (firmware)**
- [arduino-esp32 4.0.0](https://github.com/espressif/arduino-esp32/tree/4.0.0), Espressif Systems, LGPL 2.1 or later. Includes ESP-IDF (Apache 2.0) and other libraries under their own licenses, see [Espressif's list](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/COPYRIGHT.html)
- [Adafruit NeoPixel 1.12.0](https://github.com/adafruit/Adafruit_NeoPixel/tree/1.12.0), LGPL 3.0
- [TFT_eSPI 2.5.43](https://github.com/Bodmer/TFT_eSPI/tree/V2.5.43), Bodmer, with parts by Adafruit (MIT, BSD, FreeBSD)
- Inter typeface, SIL Open Font License 1.1

The LGPL allows you to replace the LGPL libraries with your own versions and relink the firmware. Everything you need is in `relink/`, one package per version.
You may also reverse engineer the firmware as far as needed to debug such changes.

**Phantom Flasher (Windows app)**
- Electron (MIT) and Chromium, license texts are included in the installed app
- [esptool 5.7.0](https://github.com/espressif/esptool/tree/v5.7.0), GPL 2.0 or later, included unmodified as a separate program. Source code: `esptool-5.7.0-quellcode.tar.gz` in this folder
- [serialport for Node.js](https://github.com/serialport/bindings-cpp), MIT, see `serialport-MIT.txt`
- Inter typeface, SIL Open Font License 1.1

**Phantom Web Flasher**
- [esptool-js 0.8.1](https://github.com/espressif/esptool-js/tree/v0.8.1), Apache 2.0, with esp-flasher-stub (Apache 2.0 or MIT)
- @noble/hashes, buffer, base64-js, pako, atob-lite (MIT), ieee754 (BSD 3-Clause)
- License texts: `web-flasher.txt`
- Inter typeface, SIL Open Font License 1.1
