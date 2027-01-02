# Einrichtung

🇬🇧 [English version](en/setup.md)

Diese Anleitung bringt dich vom ausgepackten Gerät bis zur ersten Nachricht.

## Was du brauchst
- einen **Heltec WiFi LoRa 32 V4** oder **V3** (oder V2.1/V2.0) mit **angeschraubter Antenne** – nie ohne Antenne senden
- ein **USB-Datenkabel** (viele Kabel können nur laden – im Zweifel das Kabel eines Handys verwenden)
- einen Computer mit **Chrome oder Edge**
- optional ein Handy für Bluetooth (Android mit Chrome) oder den Fernzugriff übers Internet (jedes Handy)

## 1. Firmware aufspielen
Kurzfassung – Details im [Web-Flasher-Leitfaden](flasher.md):
1. Gerät per USB anstecken.
2. [nodewacht.at/app/#flasher](https://nodewacht.at/app/#flasher) öffnen.
3. **Gerät** wählen, **Art** („Neu installieren“ bei neuen Geräten), **Band** (für Österreich/Deutschland: EU_868) und optional einen **Gerätenamen**.
4. „Port wählen und flashen“ – fertig nach 1–3 Minuten. Das Gerät startet neu und wird automatisch eingerichtet.

## 2. Verbinden
1. [nodewacht.at/app](https://nodewacht.at/app/) öffnen.
2. **Per Bluetooth verbinden** (kabellos) oder **Per USB verbinden** (am stabilsten).
3. Beim ersten Bluetooth-Kontakt zeigt das Display des Heltec eine **6-stellige PIN** – im Kopplungsdialog eingeben.
4. Nach rund zwei Sekunden bist du drin; die Node-Liste lädt im Hintergrund.

## 3. Prüfen
Unter **Gerät** siehst du:
- **Frequenz** – im öffentlichen Mesh: *869,525 MHz · Slot 1 (automatisch)*
- **Region/Band** – EU_868
- **Funkmodule** – z. B. *Bluetooth · WLAN*

Unter **Nodes** erscheinen nach einigen Minuten die Nodes in deiner Umgebung.

## 4. Erste Nachricht
**Chats → LongFast** öffnen, Text eingeben, Enter. Der Status neben der Nachricht zeigt, was passiert:

| Symbol | Bedeutung |
|---|---|
| ⏳ | wartet auf Verbindung (Postausgang) |
| ↑ | an dein Gerät übergeben |
| ✓ | im Mesh weitergesendet |
| ✓✓ | vom Empfänger bestätigt (Direktnachricht) |
| ? | keine Bestätigung erhalten |

## Tipps für gute Reichweite
- Gerät möglichst **hoch und frei** platzieren (Fenster, Dachboden).
- **Feste PIN** unter *Gerät → Einstellungen* macht das Koppeln zuverlässiger.
- Rolle **CLIENT** ist für die meisten richtig; *ROUTER* nur für exponierte Standorte.
