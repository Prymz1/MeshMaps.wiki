# 📻 Radio Connection & Switcher

MeshMaps supports connecting to Meshtastic radios over **Bluetooth LE (BLE)**, **Wi-Fi / TCP**, and **USB Serial**, and lets you hot-swap between multiple local or remote radios without restarting the app or Docker.

---

## 🔌 Opening the Radio Switcher

Click the top-right **`☰`** menu in MeshMaps and choose **Radio Switcher** (or **Tactical Client & Chat** to jump straight into channels, replies, quick chats, Node Details, and full radio/module configuration).

---

## 🔵 Connecting via Bluetooth LE (Android, Windows & Linux/Pi)

1. Wake your Meshtastic radio's screen and make sure **no other phone app or Web Bluetooth browser tab** is currently holding an active GATT connection to that node.
2. Open **`☰` → Radio Switcher** and click **Scan BLE Radios**.
3. Select your node from the discovered list:
   * **Android Standalone App:** Triggers the system BLE bond prompt automatically on first connection if required by firmware, then hydrates instantly from local per-radio storage on future reconnects.
   * **Windows Host BLE & Linux BlueZ (`docker-compose.linux-ble.yml`):** Click **`🔑 PIN`** on first-time pairing to enter the 6-digit code shown on your radio's screen; once bonded, click **Connect** for ~3-second **Fast Cached Sync**.

---

## 🌐 Connecting via Wi-Fi / TCP (or Tailscale)

For Wi-Fi-enabled ESP32/Linux nodes, remote base stations reachable over Tailscale (IPv4 or `[IPv6]:port`), or an on-device `127.0.0.1:4403` TCP relay:

1. Open **`☰` → Radio Switcher**.
2. Under **Add Wi-Fi / TCP Node**, enter `<NODE_IP>:4403` (or just `<NODE_IP>`) and an optional friendly label, then click **Connect TCP**.
3. MeshMaps validates TCP targets against loopback internal ports/metadata endpoints (`127.0.0.1:4403` is explicitly allowed for relay/ADB sharing) and automatically reconnects if the radio reboots.

---

## 🔌 Connecting via USB Serial (Windows, Linux & Raspberry Pi)

1. Plug your Meshtastic radio in with a **data-capable USB cable**.
2. In **Radio Switcher**, click **Scan Radios**, choose the detected serial port (`COMx` on Windows or `/dev/ttyACM0` / `/dev/ttyUSB0` on Linux/Raspberry Pi), and click **Connect**.

---

## 🔄 Live Multi-Radio Switching & Cache Isolation

If you operate multiple radios—such as a rooftop solar base station alongside a handheld field node:

* Switching radios increments the session `switch_epoch`, isolates per-radio NodeDB, chat history, and route/trace caches so topologies and messages never bleed across nodes, re-centers origin LOS rays on the newly active radio, and syncs the native **Tactical Client & Chat** automatically.
* You can clear any individual radio's cached NodeDB/history at any time via **Clear Cache** in Radio Switcher.

---

## 📍 Origin GPS Fallback

If your active portable or indoor node does not have a satellite GPS lock (`sats=0`) or fixed coordinates programmed:
* MeshMaps falls back seamlessly to **Device / Browser GPS** (or a saved local coordinate) so distance rings, Fresnel LOS cross-sections, RF heatmaps, and traceroute origin lines still render accurately from your real location.

---

**Next Step:** Explore messaging and radio configuration in **[[Tactical Client & Chat]]** or verified topology in **[[Auto-Trace & Mesh Connectedness]]**.
