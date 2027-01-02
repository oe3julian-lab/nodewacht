# Web Flasher

Install firmware on your device straight from the browser – no installation, no command line.
**Address:** [nodewacht.at/app/#flasher](https://nodewacht.at/app/#flasher) · **Browser:** Chrome or Edge on a computer.

🇩🇪 [Deutsche Fassung](../flasher.md)

## Step by step

### 1 · Device
| Choice | For |
|---|---|
| **Heltec V4 (OLED / TFT, also R8)** | latest Heltec generation (ESP32-S3, native USB, also with GPS) |
| **Heltec V3** | ESP32-S3 with CP2102 USB bridge |
| **Heltec V2.1 / V2.0** | older Heltec boards (ESP32) |
| **Heltec V4 / V3 · NODEWACHT Edition** | modified build with Bluetooth improvements and WiFi fallback (see below) |

Before writing, the flasher checks the chip and the USB connection (V4 = native USB, V3/V2 = USB bridge). If your choice does not match the connected device, it stops without changing anything.

### 2 · Mode
- **Update** – settings, channels and keys are kept.
- **Fresh install** – erases everything; for new devices or when something is wrong.

### 3 · Setup
After flashing, the flasher sets up the device right away:
- **Band (region)** – EU_868 (standard in Europe) or EU_433
- **Radio preset** – LongFast is the mesh standard
- **Frequency slot** – *Automatic* = same as everyone else; the frequency of each slot is shown
- **Transmit power** – 0 = maximum for the region
- **Device name** – how others see you (optional)

> ⚠️ Changing band, preset or slot puts you on a separate network – you will no longer hear the public mesh.

### 4 · Operating mode
- **Bluetooth** – phone or computer connect via Bluetooth (default).
- **WiFi (Bluetooth as fallback)** – the node joins your WiFi, e.g. for permanent operation. Enter the WiFi name and password right away or add them later in the Command Center. The data only goes to your device.

With the **NODEWACHT Edition** the node turns Bluetooth back on after 5 minutes without WiFi – so you never lock yourself out.

## Troubleshooting
- **Device not detected:** try another cable; on Windows install the *CP210x* driver (Silicon Labs) if needed.
- **Heltec V3 does not respond:** hold PRG, press RST briefly, release PRG – then flash again.
- **Heltec V4 (“Failed to connect”):** unplug USB, hold **BOOT**, plug USB back in, release BOOT, then flash and choose the port again. After flashing the V4 shows up as a new USB device – set it up afterwards in the Command Center via *Connect via USB*.
- **Aborts while writing:** enable “Slow mode”.

## NODEWACHT Edition
A clearly labelled, modified firmware build (version tag `….nodewachtN`):
- more generous Bluetooth connection parameters and no stalls on slow reads
- **WiFi with Bluetooth as fallback**
- neutral boot screen

Source code and origin of all files are linked in the flasher (*Source code and origin of the files*).

← [Back to overview](../../README.md#-in-english)
