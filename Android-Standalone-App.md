# 📱 Android Standalone App (`v3.8.0`)

The **MeshMaps Standalone Android App** (`com.prymz.meshmaps`) packages the entire MeshMaps ecosystem into a single **`15.3 MB` offline-capable `.apk`**—requiring zero external servers, Docker containers, or internet connectivity in the field.

📦 **Direct Download:** **[`MeshMaps-Android.apk`](https://github.com/Prymz1/MeshMaps/releases/latest/download/MeshMaps-Android.apk)** *(Android 7.0+, `minSdk 24` / `targetSdk 36`)*

---

## ✨ What Runs On-Device

* **906.875 MHz RF SPLAT Web Worker:** Computes 2-edge Deygout knife-edge terrain diffraction on a dedicated background Web Worker and drapes non-power-of-two Mercator quads seamlessly across both flat **2D** and **3D Terrain** without dropping UI frames.
* **Single-Node `📡 Viewshed` Mode:** Tap any node on the map and press **`📡 Viewshed`** to isolate that specific node's 906.875 MHz terrain propagation footprint; tap **`✕ Full Mesh`** on the top status pill to return to multi-emitter mesh coverage.
* **Native Bluetooth LE & Wi-Fi/TCP Radio Manager:** Connects directly to Meshtastic GATT (`6ba1b218-...`) or TCP (`:4403`) nodes, caches each radio's NodeDB, channels, traces, and chat history locally per `switch_epoch`, and auto-reconnects cleanly.
* **Screen-Off `34s` Auto-Trace Foreground Service:** Keeps your BLE LoRa connection and automated 34-second traceroute sweeps running reliably with the phone screen off, displaying live battery %, online node count, and GNSS satellites in a compact monochrome status notification.
* **100% Offline Embedded `@meshtastic/web` (`127.0.0.1:8450`):** Ships a token-authenticated loopback bridge serving `@meshtastic/web v2.8.1` + SQLite WASM directly from APK assets so messaging, channel QR codes, and full radio/module configuration work completely off-grid.
* **Foldable & Android OS Multi-Window Ready:** Auto-expands edge-to-edge when unfolding devices like the Samsung Galaxy Z Fold series (switching smoothly between a thumb-friendly 5-tab bottom sheet on cover screens and a floating side-docked card on wide/landscape displays) and works side-by-side with other apps in Android OS Split-Screen.

---

## 📲 Installation & Permissions

1. Download **[`MeshMaps-Android.apk`](https://github.com/Prymz1/MeshMaps/releases/latest/download/MeshMaps-Android.apk)** from **[GitHub Releases](https://github.com/Prymz1/MeshMaps/releases/latest)** and open it to install.
2. On first launch, allow:
   * **Nearby Devices (`BLUETOOTH_SCAN` / `BLUETOOTH_CONNECT`):** Required to scan and connect to Meshtastic BLE radios (`neverForLocation` flag enabled).
   * **Location (`ACCESS_FINE_LOCATION`):** Optional — used only when placing your local field GPS marker or computing Car/Bike/Foot routes from your phone's position.
   * **Notifications (`POST_NOTIFICATIONS`):** Displays the live radio status notification during screen-off Auto-Trace sweeps and background incoming LoRa messages (redacted automatically on the lockscreen for privacy).

---

## 🗺️ Preparing for 100% Off-Grid Field Use

Before heading into an area without cellular coverage:

1. Pan the map over your operating area while on Wi-Fi or cellular.
2. Tap the **`🗺️ Layers`** tab → **`💾 Offline Maps & DEM Cache`**.
3. Tap **`⛰ Cache ~35km DEM`** to pre-download `z=10` & `z=11` Terrarium elevation tiles into on-device storage (powering 3D Terrain, Fresnel LOS profiles, and the 906.875 MHz RF heatmap offline).
4. *(Optional)* Tap **`📥 Import .pmtiles`** to import a regional Protomaps `.pmtiles` vector basemap archive directly into IndexedDB, then select `Offline PMTiles (<name>)` under **Basemap**.

---

## 🔗 Optional `:4403` Local TCP Relay (Companion App Sharing)

Inside **`☰` → Radio Switcher**, you can toggle the opt-in **`127.0.0.1:4403` Local TCP Relay** (disabled by default for security). When enabled, external Meshtastic clients on the same phone can connect via `127.0.0.1:4403` while MeshMaps holds the primary BLE link.

---

## 🛠️ Building from Source

To compile the Android app locally from a clean clone (**Node.js 20+**, **Python 3.10+**, **JDK 21**, and **Android SDK**):

```bash
cd mobile
npm ci
npm run apk:debug     # Debug APK -> mobile/android/app/build/outputs/apk/debug/app-debug.apk
npm run apk:release   # R8-minified Release APK
npm run aab:release   # Play Store Android App Bundle (.aab)
```

*(Note: `npm run build:web` automatically downloads and verifies SHA-256 digests for `@meshtastic/web v2.8.1` before packaging.)*
