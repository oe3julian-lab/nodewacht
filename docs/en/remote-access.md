# Remote access over the internet

With remote access you control a node **from anywhere** – no Bluetooth, no cable, even on an **iPhone in Safari**. The Command Center does not connect to the radio directly but, via **nodewacht.at**, to a **station** the node is attached to.

🇩🇪 [Deutsche Fassung](../fernzugriff.md)

<p align="center"><img src="../../assets/fernzugriff-karte.png" alt="“Übers Internet” card in the Command Center" width="420"></p>

---

## How it works

```
 ┌──────────────┐     encrypted      ┌───────────────┐     encrypted     ┌─────────────────┐   USB   ┌──────┐
 │ Your browser │ ─────────────────► │ nodewacht.at  │ ◄──────────────── │ Station (e.g.   │ ─────── │ Node │
 │ (any device) │ ◄───────────────── │   (relay)     │ ────────────────► │ Raspberry Pi)   │         │      │
 └──────────────┘                    └───────────────┘                   └─────────────────┘         └──────┘
```

1. **The station signs in.** A small service on the station (e.g. a Raspberry Pi) keeps an encrypted connection to nodewacht.at. It only tells the server a **fingerprint** of the access token – never the token itself.
2. **You sign in.** The Command Center in your browser also opens an encrypted connection to nodewacht.at and sends the **access token**. The server compares it with the station's fingerprint.
3. **The server connects both.** If the token matches, nodewacht.at passes every message between your browser and the station through **1 : 1** – in both directions, without changing or storing it.
4. **The station talks to the node.** It forwards the commands from your browser to the radio via USB and sends its answers back.

For the Command Center this feels like a **direct connection**: it loads settings and the node list, shows chats, sends messages – just like via Bluetooth. While you are connected the station keeps running normally; the public control room still gets all data.

---

## What you need

- a **browser** – any: Safari, Chrome, Edge, Firefox, on phone, tablet or computer
- an **internet connection** (WiFi or mobile data)
- the station's **access token** – a long random string you get from the station operator

You do **not** need an account, an app or Bluetooth.

---

## Step by step

### iPhone or iPad (Safari)
1. Open Safari and go to **[nodewacht.at/app](https://nodewacht.at/app/)**.
2. Scroll to the card **“Übers Internet”** (over the internet).
3. Paste the **access token** into the field (long press → *Paste*).
4. Tap **“Übers Internet verbinden”** (connect over the internet).
5. *Verbinde …* (connecting) appears briefly; after a second or two you are in – the node's short name with **· Internet** shows at the top right.

> 💡 **Like an app:** in Safari tap *Share* → **Add to Home Screen**. The Command Center then starts full screen with its own icon.

### Android phone
Same as on the iPhone – open **[nodewacht.at/app](https://nodewacht.at/app/)** in Chrome, card **“Übers Internet”**, paste the token, connect. For an app icon: menu ⋮ → **Install app**.

### Computer
Open **[nodewacht.at/app](https://nodewacht.at/app/)** in any browser, card **“Übers Internet”**, paste the token, press **Enter**.

### Direct link (even faster)
Instead of the token the operator can send you a **direct link**:

```
https://nodewacht.at/app/#relay=<access-token>
```

One tap is enough – the Command Center opens and connects right away. The token is only in the part after `#`; browsers **do not send that part to the server**, so it never ends up in a server log.

---

## Next time

The Command Center remembers the access **only in this browser on this device**. On your next visit the card offers:

- **“Mit gespeichertem Zugang verbinden”** (connect with saved access) – one tap and you are in
- **“Zugang vergessen”** (forget access) – removes the token from the browser (e.g. on someone else's device)

---

## What works – and what doesn't

| ✅ Works | Note |
|---|---|
| chats, direct messages, groups, #channels | like via Bluetooth |
| node list, details, traceroute | |
| node settings, band and frequency | changes restart the node – the connection comes back automatically |
| remote admin of other nodes | |
| missed messages, keep screen on | |

| ⛔ Doesn't work | Why |
|---|---|
| flashing firmware | needs a USB cable directly at the computer |
| several browsers on the same station at once | the radio only knows one app connection – the **most recently connected** browser takes over, the previous one is disconnected |

---

## Security

- **Encrypted:** all connections use HTTPS/WSS.
- **Token stays secret:** the server only stores a fingerprint (SHA-256) of the token; the token itself only lives on the station and in your browser.
- **Protection against guessing:** after **ten** wrong attempts an address is blocked for **ten minutes**.
- **No recording:** the server only relays the data and does not store it. Direct messages are additionally end-to-end encrypted.
- **Token = key:** whoever has the token can control the station's node – only share it with people you trust. A new token invalidates the old one immediately.

---

## For station operators

A station consists of three parts:

| Part | Job |
|---|---|
| **Radio (node)** | e.g. Heltec V3, attached via USB |
| **Small computer** | e.g. Raspberry Pi, runs around the clock, needs internet |
| **NODEWACHT station service** | keeps the connection to nodewacht.at, delivers the data for the control room and relays remote access |

**Enable remote access:**
1. Create a **long random access token** (at least 20 characters, better 40+).
2. Put the token into the station service configuration and restart the service.
3. The service automatically reports the fingerprint to nodewacht.at – remote access is active right away.
4. Share the token or the **direct link** with authorised people.

**Revoke access:** create and configure a new token – the old one stops working immediately.

---

## Messages and what they mean

| Message | Meaning | What to do |
|---|---|---|
| **Zugangs-Token ungültig** (token invalid) | token wrong or outdated | check the token (copied completely?), get a new one from the operator if needed |
| **Station offline** | the station is not connected to nodewacht.at right now | try again later; tell the operator if it lasts longer |
| **Fernzugriff an der Station nicht eingerichtet** (not set up) | the station is online but has no token configured | ask the operator to enable remote access |
| **Von einem anderen Gerät übernommen** (taken over) | another browser connected to the same station | simply reconnect (you then take over) |
| **Zu viele Fehlversuche** (too many attempts) | ten wrong tokens from your address | wait ten minutes |
| **Portal antwortet nicht** (portal not responding) | no internet connection or nodewacht.at unreachable | check internet, try again |

If an existing connection drops (dead spot, tunnel, phone locked), the Command Center shows a banner with a countdown and **reconnects on its own**. Messages you write in the meantime wait in the outbox.

---

## FAQ

**Why do I need this – there's Bluetooth?**
Bluetooth only reaches a few metres and does not work in the browser on an iPhone. With remote access you reach the station from the office, on holiday or from the sofa – with any device.

**Does nodewacht.at see my messages?**
The server only relays the data and stores nothing. Messages on the public channel are public anyway; direct messages are end-to-end encrypted.

**Can I reach my own node at home this way?**
Yes – as soon as it is attached to a station running the NODEWACHT station service with remote access enabled.

**What happens if two people connect at the same time?**
The last one to connect takes over; the other is disconnected with the notice *Von einem anderen Gerät übernommen*.

← [Back to overview](../../README.md#-in-english)
