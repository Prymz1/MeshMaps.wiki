# 💬 Tactical Client & Chat (`v3.9.0`)

Starting in **`v3.9.0`**, MeshMaps ships its own 100% offline **Native Tactical Client & Chat** (`mobile-chat.html`), completely replacing the legacy `@meshtastic/web` container/server (`:8450`) across Desktop, Raspberry Pi, and Standalone Android.

Open it anytime from **`☰` → Tactical Client & Chat** without dropping your active BLE, USB, or Wi-Fi/TCP radio link.

---

## 💬 Channels, DMs & Quote-Jump Replies

* **Unified Broadcast & Direct Messages:** Switch seamlessly between configured LoRa channels and per-node Direct Message (`DM`) threads with unread badges and per-radio cache isolation.
* **Meshtastic Web-Style Replies (`reply_id`):** Reply directly to any incoming or peer message—rendering a reply banner above the composer and clickable quote blocks inside bubbles that jump and highlight the referenced message.
* **Self-Reply Protection:** Attempting to send a `reply_id` referencing your own local node's message is blocked consistently across the UI, Android BLE/TCP manager, and Python bridge.
* **Reliable Mobile Past-Chat Loading:** On Android reconnects, multi-wave Store & Forward (`S&F`) history drains, `clampMeshTs` timestamp normalization, and `hydrationPromise` sequencing preserve past chats reliably across radio switches and app restarts.

---

## 🔔 Bell Radial Quick-Chat Menu

Tap or hold the **Bell** icon beside the message composer to launch the radial quick-chat palette:

* **Default Star Quick-Slot & `<260ms` Auto-Print:** A quick tap (`<260ms`) immediately prints/sends your starred quick-chat preset; holding or dragging opens the radial ring to select another slot.
* **Live Node Count Variable (`{{total_nodes}}`):** Include `{{total_nodes}}` in quick-chat templates (for example, the `+ Mesh Nodes` preset) to inject your current active node tally automatically.
* **Clean Non-Repeating Format:** Quick-chat broadcasts strip duplicate leading node-name prefixes so messages stay concise over LoRa airtime.

---

## 🔍 Simplified Node Cards & 5-Section Node Details Modal

The **Nodes** list keeps each row clean with only **`DM`** and **`Trace`** quick actions on the card, while tapping any node opens the full **Node Details** modal (`#mcNodeDetailModal`):

1. **Identity & PKI:** Long/short name, hex/decimal node ID, hardware model, role, firmware metadata, and public-key (`publicKey` / `PKI`) verification status.
2. **RF, Neighbors & Traces:** Live `SNR`, `RSSI`, hop count (`hopsAway`, preserving `0` Direct), neighbor links, and traceroute actions.
3. **GPS, Distance & Bearing:** Coordinates, altitude (preserving `0m` sea level), `precisionBits`, and bearing/distance rendered in your active global **`Mi` / `Km`** unit.
4. **Battery, Power Sparkline & Environment:** Battery `%` / external power indicator (`extPower`), voltage curve sparkline, channel/air utilization (`chUtil` / `airUtilTx`), uptime, and decoded `EnvironmentMetrics` (temperature including `0.0°C`, humidity, barometric pressure, `lux`, `uv_lux`, IAQ).
5. **Timestamps & State:** Last heard formatting showing seconds/minutes under 60 minutes and switching to **2-decimal `hrs ago`** at `>= 60` minutes (`1.25 hrs ago`), plus per-node admin actions (**Favorite / Unfavorite**, **Ignore / Unignore**, **Remove Node**, **Viewshed**, **Route**).

---

## ⚙️ Full Meshtastic Parity Config & Admin Stack

Manage your connected radio completely offline across both the Python bridge and standalone Android BLE/TCP:

* **User / Owner Config:** Long name, short name, licensed ham toggle, and unmessagable flag.
* **All 8 Radio Config Sections:** `Device`, `Position`, `Power`, `Network`, `Display`, `LoRa`, `Bluetooth`, and `Security` (`isManaged`, `adminChannelEnabled`, `serialEnabled`, `debugLogApiEnabled`, `privateKey` / `adminKeys` dirty-only patching with `hasPrivateKey` redaction on `GET /api/radio-config`).
* **All 13 Module Config Sections:** `MQTT`, `Serial`, `External Notification`, `Store & Forward`, `Range Test`, `Telemetry`, `Canned Message`, `Audio`, `Remote Hardware`, `Neighbor Info`, `Ambient Lighting`, `Detection Sensor`, and `Paxcounter`.
* **`SESSIONKEY_CONFIG` & Key Preservation:** Admin transactions automatically request and attach firmware `sessionPasskey` tokens (clearing on reboot, disconnect, or reconnect) and preserve existing private/admin keys unless explicitly modified.
* **17 `AdminMessage` Actions:** Reboot, Reboot OTA, Shutdown, Enter DFU, Set Fixed Position, Remove Fixed Position, Set Time, Favorite / Unfavorite Node, Ignore / Unignore Node, Remove Node, Set/Get Canned Messages, Factory Reset Config, Factory Reset Device, NodeDB Reset, and Refresh Config.
