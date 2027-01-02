# Setup

🇩🇪 [Deutsche Fassung](../einrichtung.md)

This guide takes you from the unboxed device to your first message.

## What you need
- a **Heltec WiFi LoRa 32 V4** or **V3** (or V2.1/V2.0) with the **antenna attached** – never transmit without an antenna
- a **USB data cable** (many cables only charge – if in doubt, use a phone cable)
- a computer with **Chrome or Edge**
- optionally a phone for Bluetooth (Android with Chrome) or for remote access over the internet (any phone)

## 1. Install the firmware
Short version – details in the [Web Flasher guide](flasher.md):
1. Plug in the device via USB.
2. Open [nodewacht.at/app/#flasher](https://nodewacht.at/app/#flasher).
3. Choose the **device**, the **mode** (“Fresh install” for new devices), the **band** (for Austria/Germany: EU_868) and optionally a **device name**.
4. “Choose port and flash” – done in 1–3 minutes. The device restarts and is set up automatically.

## 2. Connect
1. Open [nodewacht.at/app](https://nodewacht.at/app/).
2. **Connect via Bluetooth** (wireless) or **Connect via USB** (most stable).
3. On the first Bluetooth contact the Heltec display shows a **6-digit PIN** – enter it in the pairing dialog.
4. After about two seconds you are in; the node list loads in the background.

## 3. Check
Under **Device** you will see:
- **Frequency** – in the public mesh: *869.525 MHz · slot 1 (automatic)*
- **Region/band** – EU_868
- **Radio modules** – e.g. *Bluetooth · WiFi*

After a few minutes the nodes around you appear under **Nodes**.

## 4. First message
Open **Chats → LongFast**, type a text, press Enter. The status next to the message shows what is happening:

| Symbol | Meaning |
|---|---|
| ⏳ | waiting for a connection (outbox) |
| ↑ | handed over to your device |
| ✓ | relayed in the mesh |
| ✓✓ | confirmed by the recipient (direct message) |
| ? | no confirmation received |

## Tips for good range
- Place the device **high and in the open** (window, attic).
- A **fixed PIN** under *Device → Settings* makes pairing more reliable.
- Role **CLIENT** is right for most people; *ROUTER* only for exposed locations.

← [Back to overview](../../README.md#-in-english)
