# 🏗️ Architecture & Ports

MeshMaps shares a unified MapLibre GL JS + topology frontend (`ui/`) across two clean runtime architectures: a **4-container Docker + Host Bridge stack** for Desktop & Raspberry Pi, and a **100% self-contained Capacitor + Web Worker + Loopback Java Bridge** for Standalone Android.

---

## 🖥️ Desktop & Raspberry Pi Service Layout

| Component | Default Port | Role |
| :--- | :--- | :--- |
| **`meshmaps-ui`** *(Nginx)* | `8513` -> `80` *(or `.env` `MESHMAPS_PORT`)* | Serves `ui/`, `.pmtiles` & cached Terrarium DEM tiles, and reverse-proxies `/api/*` routes. |
| **`meshmaps-meshtastic-web`** | `8450` / `8650` -> `8080` | Embedded `@meshtastic/web` container synced with MeshMaps radio switching. |
| **Host BLE Daemon** *(`bridge/mesh_talker.py`)* | `127.0.0.1:8651` *(Windows Host)* | Native Python process managing Windows BLE GATT (`bleak`), USB Serial, TCP sessions, 34s Auto-Trace sweeps, and self-updates. |
| **`meshmaps-bridge`** | `8451` *(Internal Docker)* | Containerized Python bridge for Raspberry Pi (`linux/arm64`) and Linux/macOS (`linux/amd64`) USB Serial & TCP deployments. |
| **`meshmaps-rf`** *(`rf_engine.py` + `relay_planner.py`)* | `8460` *(Internal Docker)* | Continuous 906.875 MHz DSM propagation solver + Optimal KING Relay Site Planner API (`/api/relay-planner`). |

---

## 📱 Android Standalone Architecture (`com.prymz.meshmaps`)

Inside the standalone **`15.3 MB` `.apk`**, zero external servers or containers are used:

| Component | Endpoint / Thread | Role |
| :--- | :--- | :--- |
| **Capacitor WebView Shell** | `https://localhost` | Hosts shared `ui/` + responsive foldable/mobile UX (`foldable-ux.ts`), intercepting `/api/*` in-process (`native-entry.ts`). |
| **BLE & TCP Radio Engine** | `ble-radio-manager.ts` + `MeshMapsSweepPlugin` | Direct Meshtastic Protobuf encoding/decoding over Capacitor BLE GATT and native Java TCP sockets, with per-radio `switch_epoch` cache isolation. |
| **906.875 MHz RF Worker** | Dedicated Web Worker (`rf-worker.ts`) | Off-main-thread 2-edge Deygout diffraction + KING Site Planner projecting `480×480` Mercator quads onto 2D & 3D Terrain. |
| **`MeshMapsLocalWebServer`** | `127.0.0.1:8450` *(Loopback only)* | Token-authenticated (`256-bit` CSPRNG) HTTP/1.1 bridge serving offline `@meshtastic/web v2.8.1` + SQLite WASM from APK assets (plus opt-in `127.0.0.1:4403` TCP stream relay). |
| **`MeshMapsSweepService`** | Android Foreground Service | `connectedDevice` foreground service holding a renewable partial WakeLock so BLE keepalives and 34s Auto-Trace sweeps continue cleanly with the screen off. |
| **Service Worker + IndexedDB** | `sw.js` + `offline-tiles.ts` | Caches Terrarium DEM tiles (`meshmaps-dem-v1`), OpenFreeMap styles/sprites, and imported `.pmtiles` blobs offline. |

---

## 🔗 Core Internal API Routes

* `GET /api/status` — Bridge health, active radio metadata, and `autoTrace` state (`idle`, `probing`, `cooldown`, `complete`).
* `GET /api/v1/session` — Active radio address, node ID, and `switch_epoch` for instant multi-frame sync.
* `GET /api/v1/connectedness` — 5-pillar Mesh Connectedness score breakdown (`0–100`), KING count, and link tallies.
* `GET /api/trace-history` & `POST /api/trace-history/clear` — Historical Auto-Trace sweeps and confirmed single-trace log.
* `GET /api/relay-planner` & `POST /api/relay-planner/audit` — Optimal KING Site ranking and custom coordinate mast-height audit.

---

## 📂 Diagnostic Logs

* **Android:** Open **`☰` → Radio Switcher** to inspect the live on-device bridge & traceroute event log (or run `adb logcat -s MeshWeb8450 Capacitor`).
* **Windows Host BLE Daemon:** `data/ui/host_ble_daemon.log` & `data/ui/host_ble_daemon.log.err`.
* **Docker Containers (Desktop / Raspberry Pi):**
  ```bash
  docker logs --tail 60 meshmaps-ui
  docker logs --tail 60 meshmaps-rf
  docker logs --tail 60 meshmaps-bridge
  ```
