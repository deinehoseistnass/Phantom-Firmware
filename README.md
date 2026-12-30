# Phantom-Firmware
The Phantom Firmware for the lilygo t-embed CC1101

Firmware für den LILYGO T-Embed CC1101 Plus mit dunkler Glas-Oberfläche. Diese Seite liefert die fertigen Versionen für den **Phantom Flasher**.

![Phantom Flasher](bilder/flasher.png)

## Installieren
1. Unter [Releases](https://github.com/deinehoseistnass/Phantom-Firmware/releases/latest) `Phantom-Flasher-Setup.exe` herunterladen und starten (Windows 10 oder 11, 64 Bit). Windows warnt vor dem Start, weil der Installer nicht signiert ist: **Weitere Informationen → Trotzdem ausführen**.
2. Gerät einschalten, per USB-C anschließen, **Installieren** klicken.

Neue Versionen zeigt der Flasher danach von selbst an.

## Funktionen
WLAN-Suche und Kanalbelegung, Bluetooth-Suche, Sub-GHz-Spektrum und Empfang, Infrarot anlernen und senden, NFC-Tags lesen, 2,4-GHz-Spektrum, Dateimanager für die SD-Karte.

## Multiboot
Im Flasher unter **Multiboot** lassen sich weitere Systeme als `.bin` hineinziehen. Der Speicher wird passend aufgeteilt, und beim Einschalten erscheint ein Bootmenü. Die Dateien müssen für den T-Embed CC1101 Plus gebaut sein und werden hier nicht angeboten.

## Gut zu wissen
- Nur für den T-Embed CC1101 **Plus**. Die vorhandene Firmware wird ersetzt. Benutzung auf eigene Gefahr.
- Benutze die Funk-, Infrarot- und NFC-Funktionen nur mit eigenen Geräten oder mit Erlaubnis.
- Der Flasher fragt beim Start und danach alle 30 Minuten bei GitHub nach neuen Versionen. Weitere Daten sendet er nicht.
- `index.json` ist mit `index.sig` digital unterschrieben. Der Flasher nimmt nur Versionen mit gültiger Unterschrift an.

Lizenzen der benutzten Software: [lizenzen/LIESMICH.md](lizenzen/LIESMICH.md)
