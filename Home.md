# 📡 MeshMaps Wiki (`v3.8.0`)

Welcome to the official **MeshMaps** documentation! MeshMaps is an offline-capable Meshtastic LoRa topology mapper, live traceroute & spiderweb analyzer, **906.875 MHz 3D Terrain RF engine**, and **Optimal KING Relay Site Planner** available across **Android (Standalone `.apk`)**, **Raspberry Pi (`arm64`)**, and **Windows / Linux / macOS Desktop**.

---

## 🚀 Quick Navigation

* **[[Installation & Quick Start]]** — Independent setup for **Android Standalone (`.apk`)**, **Raspberry Pi / CasaOS / Portainer (`ghcr.io`)**, **1-Click Windows (`Start-MeshMaps.bat`)**, and **Linux/macOS** (pull only the platform you need).
* **[[Android Standalone App]]** — On-device 906.875 MHz RF Web Worker, BLE & TCP radio manager, screen-off 34s Auto-Trace foreground service, foldable & split-screen UX, and offline DEM/`.pmtiles` caching.
* **[[Radio Connection & Switcher]]** — Connecting Meshtastic nodes over Bluetooth LE (BLE), USB Serial, or Wi-Fi/TCP, live multi-radio hot-swapping, and optional local `:4403` TCP relay.
* **[[Auto-Trace & Mesh Connectedness]]** — Running 34s firmware-safe sweeps, exploring the **Traceroute Hop Timeline** (`Fit | 2× | 4× | Spaced`) & **Node Connectedness Spiderweb**, custom per-node battery **`mAh`** sizing, and SPOF tower-drop simulation.
* **[[RF Engine & Optimal KING Site Planner]]** — 906.875 MHz 2D/3D terrain propagation contours, single-node **`📡 Viewshed`** mode, Fresnel cross-sections, mast height optimization (`3m`–`30m`), and Click-to-Audit pins.
* **[[Offline Maps & Routing]]** — Regional Protomaps `.pmtiles` basemaps, Terrarium DEM elevation caching (`~35km` 1-tap cache on Android), and Car / Bike / Foot turn-by-turn routing.
* **[[Architecture & Ports]]** — Desktop/Pi container layout, Android standalone runtime architecture, API endpoints, and diagnostic logs.
* **[[Community & Support]]** — Discussions board, bug report checklist, and troubleshooting guides.

---

## ✨ Core Capabilities at a Glance

| Module | What It Does |
| :--- | :--- |
| **3 Independent Editions** | Run natively on **Android** ([`MeshMaps-Android.apk`](https://github.com/Prymz1/MeshMaps/releases/latest/download/MeshMaps-Android.apk)), deploy prebuilt **`arm64`/`amd64` GHCR containers** on Raspberry Pi / CasaOS, or run the **1-Click Windows / Linux Desktop** stack — with zero cross-platform bloat. |
| **Live Topology & 👑 KING Relays** | Maps verified multi-hop traceroutes alongside Dijkstra RF-weighted assumed paths and automatically crowns high-centrality **KING** backbone relays. |
| **Traceroute Timeline & Spiderweb** | Collision-free **Hop Timeline** (`Fit`, `2×`, `4×`, `Spaced`), interactive **Node Connectedness Spiderweb**, **5-Axis Radar**, and 1-tap CSV export/share. |
| **906.875 MHz 3D RF & Viewshed** | Uses 2-edge Deygout knife-edge diffraction across DEM terrain (draped cleanly over both flat 2D and 3D Terrain) plus 1-tap single-node **`📡 Viewshed`** isolation. |
| **Power, Solar & Custom `mAh`** | Estimates remaining runtime and solar charge rates per node, with inline **`<N>mAh ✎`** presets and custom pack sizing (`100`–`500,000 mAh`). |
| **Optimal KING Site Planner** | Evaluates terrain ridges, historical sweeps, and RF deadspots to rank the top `#1–#5` relay coordinates and optimal mast heights (`3m–30m`). |
| **Embedded Meshtastic Web** | Full offline `@meshtastic/web` client inside the **`☰`** menu for channels, broadcast/DM chat, and radio configuration without dropping your connection. |

---

## ⚡ Fast Start by Platform

* **📱 Android (Phones, Tablets & Foldables):** Download **[`MeshMaps-Android.apk`](https://github.com/Prymz1/MeshMaps/releases/latest/download/MeshMaps-Android.apk)** (`15.3 MB`) from [GitHub Releases](https://github.com/Prymz1/MeshMaps/releases/latest) and install directly.
* **🍓 Raspberry Pi / Docker (`ghcr.io`):**
  ```bash
  curl -fsSL https://raw.githubusercontent.com/Prymz1/MeshMaps/main/docker-compose.ghcr.yml -o docker-compose.yml
  docker compose up -d
  ```
* **🪟 Windows Desktop (1-Click):**
  ```powershell
  git clone https://github.com/Prymz1/MeshMaps.git
  cd MeshMaps
  .\Start-MeshMaps.bat
  ```
