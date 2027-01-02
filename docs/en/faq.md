# FAQ

🇩🇪 [Deutsche Fassung](../faq.md)

**Do I need an account?**
No. Neither the control room nor the Command Center has a login.

**What data does nodewacht.at store?**
The station stores what it hears on the **public** channel (nodes, packets of the last 48 hours, the latest public messages). The content of direct messages is stored nowhere. Chats in the Command Center stay in your browser.

**The Command Center says the page is not encrypted.**
Bluetooth and USB are only available in the browser over **https**. Open [https://nodewacht.at/app/](https://nodewacht.at/app/).

**I can't connect via Bluetooth on my iPhone.**
Apple does not allow Bluetooth in the browser. Use **over the internet** ([Remote access](remote-access.md)) or a Web Bluetooth browser such as *Bluefy*.

**Pairing fails.**
Remove the device in the Bluetooth settings of your phone/computer and pair again. A **fixed PIN** (Device → Settings) helps.

**The connection drops when the phone locks.**
Enable **keep screen on while connected** under *Device → Connection*. The Command Center reconnects on its own after drops anyway.

**I don't see any other nodes.**
Check the antenna, place the device higher, wait a few minutes. Band must be **EU_868**, preset **LongFast**, slot **automatic** – otherwise you are on a network of your own.

**The flasher can't find my device.**
Try another USB cable (data cable!), on Windows the *CP210x* driver. Heltec V3: hold PRG, press RST, release PRG. Heltec V4: hold BOOT while plugging in.

**I set up WiFi and can no longer reach the device via Bluetooth.**
On ESP32 devices WiFi turns Bluetooth off. With the NODEWACHT Edition, Bluetooth comes back as a fallback after 5 minutes without WiFi. Otherwise: connect via USB and fix WiFi under *More settings → WiFi*.

**Where is the source code?**
Command Center → **Info** → *download source code*. The firmware and its source are linked in the flasher.

**How do I report a problem or suggest an idea?**
Everything is in the [**Contributing guide**](../CONTRIBUTING.md#-in-english): bugs and ideas as a [new issue](https://github.com/oe3julian-lab/nodewacht/issues/new) using the template there, questions, experiences and your stations in [Discussions](https://github.com/oe3julian-lab/nodewacht/discussions). Please don't include message contents, keys or exact locations.

← [Back to overview](../../README.md#-in-english)
