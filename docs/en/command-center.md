# Command Center

Your node in the browser – with everything you need day to day. **Address:** [nodewacht.at/app](https://nodewacht.at/app/)

🇩🇪 [Deutsche Fassung](../kommandocenter.md)

The Command Center can also be “installed” (browser menu → *Install app* or *Add to Home Screen*) and then starts like an app. The interface is in German.

## Connect
| Connection | When |
|---|---|
| **Bluetooth** | wireless, computer or Android phone |
| **USB** | most stable, charges the node at the same time |
| **Over the internet** | from anywhere, even on an iPhone – see [Remote access](remote-access.md) |

Recently used devices appear as quick buttons. If the connection drops, a banner shows the next attempt – the Command Center keeps retrying on its own, without a limit.

## Chats
- **Channels & groups** on the left, **direct messages** below.
- Direct messages are **end-to-end encrypted** (🔒) as soon as both nodes know each other's keys.
- Messages fetched via the station are marked *über NODEWACHT-Station* (via NODEWACHT station).
- Failed messages can be resent with one click.

### Groups and #channels
Under **Chats → + Neu** (new):

| Type | How it works |
|---|---|
| 🔒 **Private group** | random 256-bit key; join only with your **invitation** (QR code or link) |
| **# Discoverable channel** | everyone who enters `#name` ends up in the same channel – ideal for open topic rooms |

- **Invite:** in the group tap *Einladen* (invite) – show the QR code, copy or share the link. A second QR code is meant for other mesh apps.
- **Join:** *Beitreten* (join) → enter `#name`, paste an invitation link or **📷 scan a QR code**. Even easier: scan the QR code with your phone camera – the link opens the Command Center directly.
- **⋯ menu:** *renew key* (everyone then needs a new invitation) or *leave*.
- Up to **7** groups/channels per device.

## Nodes
All nodes your device knows – searchable and sortable. A click opens the details:
- hardware, role, last heard, distance (hops), signal (SNR/RSSI), battery, position
- write a **message**, **traceroute** (path through the mesh), **exchange info**, ☆ **favourite**
- **⚙ Remote admin** – see below

## Device
- **Connection:** quality, connected since, last data, drops, send buffer – and the switch **keep screen on while connected** (prevents drops caused by the screen lock).
- **Your device:** hardware, firmware, frequency, radio modules.
- **Settings:** long and short name, hop limit, role, Bluetooth pairing and fixed PIN.
- **Radio:** band (EU_868, EU_433 …), preset, **frequency slot** with the exact frequency, transmit power.
- **Channels:** overview, copy channel link, apply a link.
- **More settings:** position and GPS, power saving, display, WiFi, MQTT, telemetry.
- **Security and remote admin:** your public key and up to three admin keys.
- **Notifications** for new messages while the tab is in the background.

## Remote admin of other nodes
Change another node's settings **over the air** – end-to-end encrypted.
1. On the target node, enter your **public key** under *Security → Admin keys* (find it under *Device → Security and remote admin*).
2. In the Command Center: *Nodes* → open the node → **⚙ Fernverwaltung** (remote admin) → *check connection*.
3. Expand sections, change, save. Each request travels through the mesh and may take a few seconds.

## Log & info
- **Log:** technical messages for troubleshooting.
- **Info:** licence (GPL-3.0) and source code download.

← [Back to overview](../../README.md#-in-english)
