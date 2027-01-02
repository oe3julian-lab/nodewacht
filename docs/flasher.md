# Web-Flasher

🇬🇧 [English version](en/flasher.md)

Firmware direkt aus dem Browser auf dein Gerät spielen – ohne Installation, ohne Kommandozeile.
**Adresse:** [nodewacht.at/app/#flasher](https://nodewacht.at/app/#flasher) · **Browser:** Chrome oder Edge am Computer.

## Schritt für Schritt

### 1 · Gerät
| Auswahl | Wofür |
|---|---|
| **Heltec V4 (OLED / TFT, auch R8)** | neueste Heltec-Generation (ESP32-S3, eingebauter USB, auch mit GPS) |
| **Heltec V3** | ESP32-S3 mit USB-Baustein CP2102 |
| **Heltec V2.1 / V2.0** | ältere Heltec-Boards (ESP32) |
| **Heltec V4 / V3 · NODEWACHT-Edition** | veränderte Ausgabe mit Verbesserungen für Bluetooth und WLAN-Notfall (siehe unten) |

Der Flasher prüft vor dem Schreiben den Chip und den USB-Anschluss (V4 = eingebauter USB, V3/V2 = USB-Baustein). Passt die Auswahl nicht zum angesteckten Gerät, bricht er ab, ohne etwas zu verändern.

### 2 · Art
- **Aktualisieren** – Einstellungen, Kanäle und Schlüssel bleiben erhalten.
- **Neu installieren** – löscht alles; für neue Geräte oder bei Problemen.

### 3 · Einrichten
Nach dem Flashen richtet der Flasher das Gerät gleich ein:
- **Band (Region)** – EU_868 (Standard in Europa) oder EU_433
- **Funk-Preset** – LongFast ist der Standard im Mesh
- **Frequenz-Slot** – *Automatisch* = wie alle anderen; die Frequenz jedes Slots wird angezeigt
- **Sendeleistung** – 0 = Maximum der Region
- **Gerätename** – so sehen dich andere (optional)

> ⚠️ Wer Band, Preset oder Slot ändert, funkt in einem eigenen, getrennten Netz und hört das öffentliche Mesh nicht mehr.

### 4 · Betriebsart
- **Bluetooth** – Handy oder Computer verbinden sich per Bluetooth (Standard).
- **WLAN (Bluetooth als Notfall)** – der Node hängt im WLAN, z. B. für den Dauerbetrieb. WLAN-Name und -Passwort kannst du gleich eingeben oder später im Kommandocenter ergänzen. Die Daten gehen nur an dein Gerät.

Mit der **NODEWACHT-Edition** schaltet der Node nach 5 Minuten ohne WLAN Bluetooth als Notfall ein – du sperrst dich also nie aus.

## Wenn es nicht klappt
- **Gerät wird nicht erkannt:** anderes Kabel probieren; unter Windows ggf. den Treiber *CP210x* (Silicon Labs) installieren.
- **Heltec V3 reagiert nicht:** PRG-Taste gedrückt halten, RST kurz drücken, PRG loslassen – dann erneut flashen.
- **Heltec V4 („Failed to connect“):** USB abstecken, **BOOT** gedrückt halten, USB wieder anstecken, BOOT loslassen, dann flashen und den Port neu wählen. Nach dem Flashen meldet sich der V4 als neues USB-Gerät – eingerichtet wird er danach im Kommandocenter über *Per USB verbinden*.
- **Abbrüche beim Schreiben:** „Langsamer Modus“ aktivieren.

## NODEWACHT-Edition
Eine klar gekennzeichnete, veränderte Ausgabe der Firmware (Versionskennung `….nodewachtN`):
- großzügigere Bluetooth-Verbindungsparameter und kein Hängenbleiben bei langsamen Lesevorgängen
- **WLAN mit Bluetooth als Notfall**
- neutrales Startbild

Quellcode und Herkunft aller Dateien sind im Flasher verlinkt (*Quellcode und Herkunft der Dateien*).
