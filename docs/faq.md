# Fragen & Lösungen

🇬🇧 [English version](en/faq.md)

**Brauche ich ein Konto?**
Nein. Weder Leitstand noch Kommandocenter haben eine Anmeldung.

**Welche Daten speichert nodewacht.at?**
Die Station speichert, was sie im **öffentlichen** Kanal hört (Nodes, Pakete der letzten 48 Stunden, die letzten öffentlichen Nachrichten). Inhalte von Direktnachrichten werden nirgends gespeichert. Chats im Kommandocenter bleiben in deinem Browser.

**Das Kommandocenter sagt, die Seite sei nicht verschlüsselt.**
Bluetooth und USB gibt es im Browser nur über **https**. Öffne [https://nodewacht.at/app/](https://nodewacht.at/app/).

**Am iPhone kann ich nicht per Bluetooth verbinden.**
Apple erlaubt Bluetooth im Browser nicht. Nutze **Übers Internet** ([Fernzugriff](fernzugriff.md)) oder einen Web-Bluetooth-Browser wie *Bluefy*.

**Das Koppeln schlägt fehl.**
Gerät in den Bluetooth-Einstellungen des Handys/Computers entfernen und neu koppeln. Eine **feste PIN** (Gerät → Einstellungen) hilft.

**Die Verbindung bricht ab, wenn das Handy sperrt.**
Unter *Gerät → Verbindung* **Bildschirm anlassen, solange verbunden** aktivieren. Das Kommandocenter verbindet sich nach Abbrüchen ohnehin selbst wieder.

**Ich sehe keine anderen Nodes.**
Antenne prüfen, Gerät höher platzieren, einige Minuten warten. Band muss **EU_868**, Preset **LongFast**, Slot **automatisch** sein – sonst funkst du in einem eigenen Netz.

**Der Flasher findet mein Gerät nicht.**
Anderes USB-Kabel (Datenkabel!), unter Windows Treiber *CP210x*. Heltec V3: PRG halten, RST drücken, PRG loslassen.

**Ich habe WLAN eingerichtet und komme nicht mehr per Bluetooth aufs Gerät.**
Bei ESP32-Geräten schaltet WLAN Bluetooth ab. Mit der NODEWACHT-Edition kommt Bluetooth nach 5 Minuten ohne WLAN als Notfall zurück. Sonst: per USB verbinden und WLAN unter *Weitere Einstellungen → WLAN* korrigieren.

**Wo finde ich den Quellcode?**
Kommandocenter → **Info** → *Quellcode herunterladen*. Die Firmware samt Quellcode ist im Flasher verlinkt.

**Wie melde ich ein Problem oder eine Idee?**
Alles dazu steht unter [**Problem melden**](CONTRIBUTING.md): Fehler und Ideen als [neues Issue](https://github.com/oe3julian-lab/nodewacht/issues/new) mit der dortigen Vorlage, Fragen, Erfahrungen und eure Stationen in den [Discussions](https://github.com/oe3julian-lab/nodewacht/discussions). Bitte keine Nachrichteninhalte, Schlüssel oder genauen Standorte angeben.
