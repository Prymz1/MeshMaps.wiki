# 📻 Radio Connection & Switcher

MeshMaps supports connecting to Meshtastic radios over **Bluetooth LE (BLE)**, **Wi-Fi / TCP**, and **USB Serial**, and lets you hot-swap between multiple local or remote radios without restarting Docker.

---

## 🔌 Opening the Radio Switcher

Click the **Switcher** button in the top-left header panel of MeshMaps to open the **Radio Switcher & Pairing** modal, or access the embedded **Meshtastic Web** client directly from the top navigation tabs.

---

## 🔵 Connecting via Bluetooth LE (Windows Host BLE)

1. Make sure Bluetooth is enabled on yourMeshtastic radio and that **no phone app or other Web Bluetooth browser tab** is currently holding an active GATT connection to the node.
2. Click **Switcher** → **Scan BLE** (the host bridge scans nearby advertisements and filters for Meshtastic GATT service UUIDs).
3. Select your node from the discovered list:
   * **Already Paired in Windows:** Connects within ~3–5 seconds using **Fast Cached Sync**, immediately hydrating cached nodes while pulling fresh `lastHeard` / hop counts in the background.
   * **First-Time PIN Pairing:** If the radio displays a 6-digit Bluetooth PIN (or uses a fixed PIN such as `123456` / `000000`), enter the PIN when prompted so Windows bonds the GATT session cleanly.

---

## 🌐 Connecting via Wi-Fi / TCP (or Tailscale)

For Wi-Fi-enabled ESP32/Linux nodes or remote nodes reachable over a Tailscale mesh:

1. Open **Switcher**.
2. Enter `tcp://<NODE_IP>:4403` (or just the IP/hostname) and click **Connect**.
3. MeshMaps maintains persistent session state and automatically reconnects if the radio reboots.

---

## 🔌 Connecting via USB Serial

1. Plug your Meshtastic radio into a USB data cable.
2. In **Switcher**, choose the detected serial port (e.g., `COM5` on Windows or `/dev/ttyACM0` on Linux) and click **Connect**.

---

## 🔄 Live Multi-Radio Switching

If you operate multiple radios—such as a roof-mounted solar base station alongside a portable handheld node:

* Switching radios in **Switcher** increments the session `switch_epoch`, clears stale per-origin route caches, re-centers active origin topology on the newly selected node, and broadcasts a live sync event to the embedded Meshtastic Web UI so chat channels and node lists update in lockstep.
* Each radio's NodeDB cache and broadcast/DM chat history are stored safely under `data/ui/` so switching back is near-instant.

---

## 📍 Origin GPS Fallback

If your active indoor or portable node does not have a live satellite GPS lock (`sats=0`) or fixed position programmed:
* MeshMaps can fall back to **Device/Browser GPS** or a saved local coordinate so distance rings, line-of-sight rays, and traceroute origin lines still render accurately from your location.

---

**Next Step:** Map verified multi-hop paths in **[[Auto-Trace & Mesh Connectedness]]**.