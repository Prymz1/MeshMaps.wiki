# 📻 Radio Connection & Switcher

MeshMaps supports connecting to Meshtastic radios over **Bluetooth LE (BLE)**, **Wi-Fi / TCP**, and **USB Serial**, and lets you hot-swap between multiple local or remote radios without restarting the app or Docker.

---

## 🔌 Opening the Radio Switcher

Click the top-right **`☰`** menu in MeshMaps and choose **Radio Switcher** (or **Meshtastic Web** to jump straight into channels, messaging, and device settings).

---

## 🔵 Connecting via Bluetooth LE (Android & Windows)

1. Wake your Meshtastic radio's screen and make sure **no other phone app or Web Bluetooth browser tab** is currently holding an active GATT connection to that node.
2. Open **`☰` → Radio Switcher** and click **Scan BLE Radios**.
3. Select your node from the discovered list:
   * **Android Standalone App:** Triggers the system BLE bond prompt automatically on first connection if required by firmware, then hydrates instantly from local per-radio storage on future reconnects.
   * **Windows Host BLE:** Click **`🔑 PIN`** on first-time pairing to enter the 6-digit code shown on your radio's screen; once bonded, click **Connect** for ~3-second **Fast Cached Sync**.

---

## 🌐 Connecting via Wi-Fi / TCP (or Tailscale)

For Wi-Fi-enabled ESP32/Linux nodes or remote base stations reachable over Tailscale (IPv4 or `[IPv6]:port`):

1. Open **`☰` → Radio Switcher**.
2. Under **Add Wi-Fi / TCP Node**, enter `<NODE_IP>:4403` (or just `<NODE_IP>`) and an optional friendly label, then click **Connect TCP**.
3. MeshMaps maintains persistent session state and automatically reconnects if the radio reboots.

---

## 🔌 Connecting via USB Serial (Windows, Linux & Raspberry Pi)

1. Plug your Meshtastic radio in with a **data-capable USB cable**.
2. In **Radio Switcher**, click **Scan Radios**, choose the detected serial port (`COMx` on Windows or `/dev/ttyACM0` / `/dev/ttyUSB0` on Linux/Raspberry Pi), and click **Connect**.

---

## 🔄 Live Multi-Radio Switching & Cache Isolation

If you operate multiple radios—such as a rooftop solar base station alongside a handheld field node:

* Switching radios increments the session `switch_epoch`, isolates per-radio route/trace caches so topologies never bleed across nodes, re-centers origin LOS rays on the newly active radio, and syncs the embedded **Meshtastic Web** client automatically.
* You can clear any individual radio's cached NodeDB/history at any time via **Clear Cache** in Radio Switcher.

---

## 📍 Origin GPS Fallback

If your active portable or indoor node does not have a satellite GPS lock (`sats=0`) or fixed coordinates programmed:
* MeshMaps falls back seamlessly to **Device / Browser GPS** (or a saved local coordinate) so distance rings, Fresnel LOS cross-sections, RF heatmaps, and traceroute origin lines still render accurately from your real location.

---

**Next Step:** Map verified multi-hop paths and inspect battery telemetry in **[[Auto-Trace & Mesh Connectedness]]**.
