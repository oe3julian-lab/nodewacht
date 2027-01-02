# Kommandocenter

🇬🇧 [English version](en/command-center.md)

Dein Node im Browser – mit allem, was du im Alltag brauchst. **Adresse:** [nodewacht.at/app](https://nodewacht.at/app/)

Das Kommandocenter lässt sich auch „installieren“ (Browser-Menü → *App installieren* bzw. *Zum Home-Bildschirm*) und startet dann wie eine App.

## Verbinden
| Verbindung | Wann |
|---|---|
| **Per Bluetooth** | kabellos, Computer oder Android-Handy |
| **Per USB** | am stabilsten, lädt den Node gleichzeitig |
| **Übers Internet** | von überall, auch am iPhone – siehe [Fernzugriff](fernzugriff.md) |

Zuletzt verwendete Geräte erscheinen als Schnellknöpfe. Bricht die Verbindung ab, zeigt ein Banner den nächsten Versuch – das Kommandocenter versucht es selbstständig weiter, ohne Limit.

## Chats
- **Kanäle & Gruppen** links, **Direktnachrichten** darunter.
- Direktnachrichten sind **Ende-zu-Ende verschlüsselt** (🔒), sobald beide Nodes ihre Schlüssel kennen.
- Bei Nachrichten, die über die Station nachgeladen wurden, steht *über NODEWACHT-Station*.
- Fehlgeschlagene Nachrichten lassen sich mit einem Klick erneut senden.

### Gruppen und #Channels
Unter **Chats → + Neu**:

| Art | So funktioniert's |
|---|---|
| 🔒 **Private Gruppe** | zufälliger 256-Bit-Schlüssel; beitreten nur mit deiner **Einladung** (QR-Code oder Link) |
| **# Auffindbarer Channel** | jeder, der `#name` eingibt, landet im selben Channel – ideal für offene Themenräume |

- **Einladen:** in der Gruppe auf *Einladen* – QR-Code zeigen, Link kopieren oder teilen. Ein zweiter QR-Code ist für andere Mesh-Apps gedacht.
- **Beitreten:** *Beitreten* → `#name` eingeben, Einladungslink einfügen oder **📷 QR-Code scannen**. Einfacher: QR-Code mit der Handy-Kamera scannen – der Link öffnet das Kommandocenter direkt.
- **⋯-Menü:** *Schlüssel erneuern* (alle brauchen danach eine neue Einladung) oder *Verlassen*.
- Pro Gerät sind bis zu **7** Gruppen/Channels möglich.

## Nodes
Alle Nodes, die dein Gerät kennt – durchsuchbar und sortierbar. Ein Klick öffnet die Details:
- Hardware, Rolle, zuletzt gehört, Entfernung (Hops), Signal (SNR/RSSI), Akku, Position
- **Nachricht** schreiben, **Traceroute** (Weg durchs Mesh), **Infos austauschen**, ☆ **Favorit**
- **⚙ Fernverwaltung** – siehe unten

## Gerät
- **Verbindung:** Qualität, verbunden seit, letzte Daten, Abbrüche, Sendepuffer – und der Schalter **Bildschirm anlassen, solange verbunden** (verhindert Abbrüche durch die Bildschirmsperre).
- **Dein Gerät:** Hardware, Firmware, Frequenz, Funkmodule.
- **Einstellungen:** Name und Kurzname, Hop-Limit, Rolle, Bluetooth-Kopplung und feste PIN.
- **Funk:** Band (EU_868, EU_433 …), Preset, **Frequenz-Slot** mit Anzeige der genauen Frequenz, Sendeleistung.
- **Kanäle:** Übersicht, *Kanal-Link kopieren*, Link übernehmen.
- **Weitere Einstellungen:** Position und GPS, Stromsparen, Display, WLAN, MQTT, Telemetrie.
- **Sicherheit und Fernverwaltung:** dein öffentlicher Schlüssel und bis zu drei Admin-Schlüssel.
- **Benachrichtigungen** bei neuen Nachrichten, wenn der Tab im Hintergrund ist.

## Fernverwaltung anderer Nodes
Einstellungen eines anderen Nodes **per Funk** ändern – Ende-zu-Ende verschlüsselt.
1. Am Ziel-Node unter *Sicherheit → Admin-Schlüssel* deinen **öffentlichen Schlüssel** eintragen (zu finden unter *Gerät → Sicherheit und Fernverwaltung*).
2. Im Kommandocenter: *Nodes* → Node öffnen → **⚙ Fernverwaltung** → *Verbindung prüfen*.
3. Bereiche aufklappen, ändern, speichern. Jede Anfrage geht durchs Mesh und kann einige Sekunden dauern.

## Protokoll & Info
- **Protokoll:** technische Meldungen für die Fehlersuche.
- **Info:** Lizenz (GPL-3.0) und Quellcode zum Herunterladen.
