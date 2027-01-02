# Fernzugriff übers Internet

🇬🇧 [English version](en/remote-access.md)

Mit dem Fernzugriff bedienst du einen Node **von überall** – ohne Bluetooth, ohne Kabel, auch am **iPhone in Safari**. Das Kommandocenter verbindet sich dafür nicht direkt mit dem Funkgerät, sondern über **nodewacht.at** mit einer **Station**, an der der Node hängt.

<p align="center"><img src="../assets/fernzugriff-karte.png" alt="Karte „Übers Internet“ im Kommandocenter" width="420"></p>

---

## So funktioniert es

```
 ┌──────────────┐   verschlüsselt    ┌───────────────┐   verschlüsselt   ┌─────────────────┐   USB   ┌──────┐
 │ Dein Browser │ ─────────────────► │ nodewacht.at  │ ◄──────────────── │ Station (z. B.  │ ─────── │ Node │
 │ (jedes Gerät)│ ◄───────────────── │  (Vermittler) │ ────────────────► │ Raspberry Pi)   │         │      │
 └──────────────┘                    └───────────────┘                   └─────────────────┘         └──────┘
```

1. **Die Station meldet sich an.** Ein kleiner Dienst auf der Station (z. B. einem Raspberry Pi) hält ständig eine verschlüsselte Verbindung zu nodewacht.at. Dabei teilt er dem Server nur einen **Fingerabdruck** des Zugangs-Tokens mit – nie den Token selbst.
2. **Du meldest dich an.** Das Kommandocenter in deinem Browser baut ebenfalls eine verschlüsselte Verbindung zu nodewacht.at auf und schickt den **Zugangs-Token**. Der Server vergleicht ihn mit dem Fingerabdruck der Station.
3. **Der Server verbindet beide.** Passt der Token, reicht nodewacht.at ab jetzt jede Nachricht zwischen deinem Browser und der Station **1 : 1** durch – in beide Richtungen, ohne sie zu verändern oder zu speichern.
4. **Die Station spricht mit dem Node.** Sie gibt die Befehle aus deinem Browser per USB an das Funkgerät weiter und schickt dessen Antworten zurück.

Für das Kommandocenter fühlt sich das an wie eine **direkte Verbindung**: Es lädt Einstellungen und Node-Liste, zeigt Chats, sendet Nachrichten – genau wie per Bluetooth. Während du verbunden bist, läuft die Station normal weiter; der öffentliche Leitstand bekommt weiterhin alle Daten.

---

## Was du brauchst

- einen **Browser** – egal welcher: Safari, Chrome, Edge, Firefox, am Handy, Tablet oder Computer
- eine **Internetverbindung** (WLAN oder mobile Daten)
- den **Zugangs-Token** der Station – eine lange, zufällige Zeichenfolge, die du vom Betreiber der Station bekommst

Ein Konto, eine App oder Bluetooth brauchst du **nicht**.

---

## Schritt für Schritt

### Am iPhone oder iPad (Safari)
1. Safari öffnen und **[nodewacht.at/app](https://nodewacht.at/app/)** aufrufen.
2. Auf der Startseite zur Karte **„Übers Internet“** scrollen.
3. Den **Zugangs-Token** in das Feld einfügen (langes Tippen → *Einsetzen*).
4. **„Übers Internet verbinden“** tippen.
5. Oben erscheint kurz *Verbinde …*, nach ein, zwei Sekunden bist du drin – oben rechts steht dann der Kurzname des Nodes mit **· Internet**.

> 💡 **Wie eine App:** In Safari auf *Teilen* → **Zum Home-Bildschirm**. Das Kommandocenter startet dann mit eigenem Symbol im Vollbild.

### Am Android-Handy
Wie am iPhone – in Chrome **[nodewacht.at/app](https://nodewacht.at/app/)** öffnen, Karte **„Übers Internet“**, Token einfügen, verbinden. Zum App-Symbol: Menü ⋮ → **App installieren**.

### Am Computer
In einem beliebigen Browser **[nodewacht.at/app](https://nodewacht.at/app/)** öffnen, Karte **„Übers Internet“**, Token einfügen, **Enter** drücken.

### Per Direktlink (noch schneller)
Der Betreiber kann dir statt des Tokens einen **Direktlink** schicken:

```
https://nodewacht.at/app/#relay=<Zugangs-Token>
```

Antippen genügt – das Kommandocenter öffnet sich und verbindet sofort. Der Token steht dabei nur im Teil hinter `#`; dieser Teil wird vom Browser **nicht an den Server übertragen** und landet so auch in keinem Server-Protokoll.

---

## Beim nächsten Mal

Das Kommandocenter merkt sich den Zugang **nur in diesem Browser auf diesem Gerät**. Beim nächsten Besuch steht auf der Karte:

- **„Mit gespeichertem Zugang verbinden“** – ein Tipp, und du bist drin
- **„Zugang vergessen“** – löscht den Token aus dem Browser (z. B. auf einem fremden Gerät)

---

## Was geht – und was nicht

| ✅ Funktioniert | Hinweis |
|---|---|
| Chats, Direktnachrichten, Gruppen, #Channels | wie per Bluetooth |
| Node-Liste, Details, Traceroute | |
| Einstellungen des Nodes, Band und Frequenz | Änderungen starten den Node neu – die Verbindung kommt automatisch zurück |
| Fernverwaltung anderer Nodes | |
| Verpasste Nachrichten, Bildschirm anlassen | |

| ⛔ Geht nicht | Warum |
|---|---|
| Firmware flashen | braucht ein USB-Kabel direkt am Computer |
| mehrere Browser gleichzeitig an derselben Station | das Funkgerät kennt nur eine App-Verbindung – der **zuletzt verbundene** Browser übernimmt, der vorherige wird getrennt |

---

## Sicherheit

- **Verschlüsselt:** Alle Verbindungen laufen über HTTPS/WSS.
- **Token bleibt geheim:** Der Server speichert nur einen Fingerabdruck (SHA-256) des Tokens, der Token selbst liegt nur bei der Station und in deinem Browser.
- **Schutz vor Raten:** Nach **zehn** falschen Versuchen wird eine Adresse für **zehn Minuten** gesperrt.
- **Keine Aufzeichnung:** Der Server reicht die Daten nur durch und speichert sie nicht. Direktnachrichten bleiben zusätzlich Ende-zu-Ende verschlüsselt.
- **Token = Schlüssel:** Wer den Token hat, kann den Node der Station bedienen – also nur an Vertraute weitergeben. Ein neuer Token macht den alten sofort ungültig.

---

## Für Betreiber einer Station

Eine Station besteht aus drei Teilen:

| Teil | Aufgabe |
|---|---|
| **Funkgerät (Node)** | z. B. Heltec V3, per USB angeschlossen |
| **Kleinrechner** | z. B. Raspberry Pi, läuft rund um die Uhr, braucht Internet |
| **NODEWACHT-Stationsdienst** | hält die Verbindung zu nodewacht.at, liefert die Daten für den Leitstand und vermittelt den Fernzugriff |

**Fernzugriff freischalten:**
1. Einen **langen, zufälligen Zugangs-Token** erzeugen (mindestens 20 Zeichen, besser 40+).
2. Den Token in der Konfiguration des Stationsdienstes hinterlegen und den Dienst neu starten.
3. Der Dienst meldet nodewacht.at automatisch den Fingerabdruck – ab sofort ist der Fernzugriff aktiv.
4. Den Token oder den **Direktlink** an die berechtigten Personen weitergeben.

**Zugang entziehen:** neuen Token erzeugen und hinterlegen – der alte funktioniert sofort nicht mehr.

---

## Meldungen und was sie bedeuten

| Meldung | Bedeutung | Was tun? |
|---|---|---|
| **Zugangs-Token ungültig** | Token falsch oder nicht mehr aktuell | Token prüfen (vollständig kopiert?), ggf. neuen vom Betreiber holen |
| **Station offline** | Die Station ist gerade nicht mit nodewacht.at verbunden | später erneut versuchen; Betreiber informieren, wenn es länger dauert |
| **Fernzugriff an der Station nicht eingerichtet** | Die Station ist online, hat aber keinen Token hinterlegt | Betreiber bitten, den Fernzugriff freizuschalten |
| **Von einem anderen Gerät übernommen** | Ein anderer Browser hat sich mit derselben Station verbunden | einfach wieder verbinden (übernimmt dann selbst) |
| **Zu viele Fehlversuche – bitte später erneut** | zehn falsche Token von deiner Adresse | zehn Minuten warten |
| **Portal antwortet nicht** | keine Internetverbindung oder nodewacht.at nicht erreichbar | Internet prüfen, erneut versuchen |

Bricht eine bestehende Verbindung ab (Funkloch, Tunnel, Handy gesperrt), zeigt das Kommandocenter ein Banner mit Countdown und **verbindet sich von selbst neu**. Nachrichten, die du in der Zwischenzeit schreibst, warten im Postausgang.

---

## Häufige Fragen

**Warum brauche ich das überhaupt – es gibt doch Bluetooth?**
Bluetooth reicht nur ein paar Meter und funktioniert am iPhone im Browser nicht. Mit dem Fernzugriff erreichst du die Station vom Büro, aus dem Urlaub oder vom Sofa aus – mit jedem Gerät.

**Sieht nodewacht.at meine Nachrichten?**
Der Server reicht die Daten nur durch und speichert nichts. Nachrichten im öffentlichen Kanal sind ohnehin öffentlich; Direktnachrichten sind Ende-zu-Ende verschlüsselt.

**Kann ich auch meinen eigenen Node daheim so erreichen?**
Ja – sobald er an einer Station mit NODEWACHT-Stationsdienst hängt und der Fernzugriff freigeschaltet ist.

**Was passiert, wenn zwei Leute gleichzeitig verbinden?**
Der zuletzt Verbundene übernimmt, der andere wird mit dem Hinweis *Von einem anderen Gerät übernommen* getrennt.

---

← [Zurück zur Übersicht](../README.md)
