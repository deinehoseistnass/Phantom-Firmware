# Verwendete Software

**Phantom OS (Firmware)**
- [arduino-esp32 4.0.0](https://github.com/espressif/arduino-esp32/tree/4.0.0), Espressif Systems, LGPL 2.1 oder neuer, enthält ESP-IDF (Apache 2.0) und weitere Bibliotheken unter eigenen Lizenzen, siehe [Liste von Espressif](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/COPYRIGHT.html)
- [Adafruit NeoPixel 1.12.0](https://github.com/adafruit/Adafruit_NeoPixel/tree/1.12.0), LGPL 3.0
- [TFT_eSPI 2.5.43](https://github.com/Bodmer/TFT_eSPI/tree/V2.5.43), Bodmer, mit Teilen von Adafruit (MIT, BSD, FreeBSD)
- Schrift Inter, SIL Open Font License 1.1

Die LGPL erlaubt dir, die LGPL-Bibliotheken durch eigene Fassungen zu ersetzen und die Firmware neu zu linken. Alles dafür liegt je Version unter `relink/`.
Dafür darfst du die Firmware auch zurückentwickeln, soweit es zum Prüfen solcher Änderungen nötig ist.

**Phantom Flasher (Windows-App)**
- Electron (MIT) und Chromium, Lizenztexte liegen in der installierten App
- [esptool 5.7.0](https://github.com/espressif/esptool/tree/v5.7.0), GPL 2.0 oder neuer, unverändert als eigenes Programm. Quellcode: `esptool-5.7.0-quellcode.tar.gz` in diesem Ordner
- Schrift Inter, SIL Open Font License 1.1
