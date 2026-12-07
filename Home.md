# 📡 MeshMaps Wiki (`v3.9.0`)

Welcome to the official **MeshMaps** documentation! MeshMaps is an offline-capable Meshtastic LoRa topology mapper, live traceroute & spiderweb analyzer, **906.875 MHz 3D Terrain RF engine**, **Optimal KING Relay Site Planner**, and native **Tactical Client & Chat** available across **Android (Standalone `.apk`)**, **Raspberry Pi (`arm64`)**, and **Windows / Linux / macOS Desktop**.

---

## 🚀 Quick Navigation

* **[[Installation & Quick Start]]** — Independent setup for **Android Standalone (`.apk`)**, **Raspberry Pi / CasaOS / Portainer (`ghcr.io`)**, **1-Click Windows (`Start-MeshMaps.bat`)**, and **Linux/macOS** (pull only the platform you need).
* **[[Android Standalone App]]** — On-device 906.875 MHz RF Web Worker, BLE & TCP radio manager, screen-off 34s Auto-Trace foreground service, foldable & split-screen UX, and offline DEM/`.pmtiles` caching.
* **[[Radio Connection & Switcher]]** — Connecting Meshtastic nodes over Bluetooth LE (BLE), USB Serial, or Wi-Fi/TCP, live multi-radio hot-swapping, and optional local `:4403` TCP relay.
* **[[Tactical Client & Chat]]** — Native offline channels & DMs, quote-jump replies, Bell radial quick-chat, 5-section **Node Details** modal, and full Meshtastic config/admin parity (**8** Radio + **13** Module + **17** Admin actions).
* **[[Auto-Trace & Mesh Connectedness]]** — Running 34s firmware-safe sweeps, **Past Node Tracing `All(x)` sweeps timeline** & **`Plot Last Sweep`**, **Node Connectedness Spiderweb**, custom per-node battery **`mAh`** sizing, and SPOF tower-drop simulation.
* **[[RF Engine & Optimal KING Site Planner]]** — **Dark Tactical** default 3D map, **smooth iso-dBm RF contours**, **dynamic live-horizon RF auto-updates**, single-node **`📡 Viewshed`** mode, Fresnel cross-sections, mast height optimization (`3m`–`30m`), and Click-to-Audit pins.
* **[[Offline Maps & Routing]]** — Regional Protomaps `.pmtiles` basemaps, Terrarium DEM elevation caching (`~35km` 1-tap cache on Android), global **`Mi` / `Km`** unit toggle + dynamic `ScaleControl`, and Car / Bike / Foot turn-by-turn routing.
* **[[Architecture & Ports]]** — Streamlined 3-container Desktop/Pi layout, Android standalone runtime architecture, API endpoints, security hardening, and diagnostic logs.
* **[[Community & Support]]** — Discussions board, bug report checklist, and troubleshooting guides.

---

## ✨ Core Capabilities at a Glance

| Module | What It Does |
| :--- | :--- |
| **3 Independent Editions** | Run natively on **Android** ([`MeshMaps-Android.apk`](https://github.com/Prymz1/MeshMaps/releases/latest/download/MeshMaps-Android.apk)), deploy prebuilt **`arm64`/`amd64` GHCR containers** on Raspberry Pi / CasaOS, or run the **1-Click Windows / Linux Desktop** stack — with zero cross-platform bloat. |
| **Native Tactical Client & Chat** | Replaces the legacy `:8450` `@meshtastic/web` proxy with an ultra-fast native client featuring quote-jump replies, Bell radial quick-chat, a 5-section **Node Details** modal, and full **8 Radio + 13 Module + 17 Admin** Meshtastic config parity. |
| **Live Topology & 👑 KING Relays** | Maps verified multi-hop traceroutes alongside Dijkstra RF-weighted assumed paths, crowns high-centrality **KING** backbone relays, and surfaces a clickable top-left node status bar dropdown. |
| **Traceroute Timeline & Spiderweb** | Collision-free **Hop Timeline** (`Fit`, `2×`, `4×`, `Spaced`) with **`All(x)` sweeps** & **`Plot Last Sweep`**, interactive **Node Connectedness Spiderweb**, **5-Axis Radar**, and 1-tap CSV export/share. |
| **906.875 MHz 3D RF & Dynamic Horizon** | Opens on **Dark Tactical** with 3D buildings/terrain, renders **smooth iso-dBm contours**, dynamically updates RF coverage when the Nodes live time horizon (`1hr`…`all cached`, default `2hrs Optimal`) changes, and supports 1-tap **`📡 Viewshed`** isolation. |
| **Global `Mi` / `Km` & Power Estimator** | Single dynamic `ScaleControl` + global **`Mi` / `Km`** toggle across Map, Traces, Relay Planner, Mobile UX, and Tactical Client, plus per-node battery/solar runtime and custom **`<N>mAh ✎`** sizing (`100`–`500,000 mAh`). |
| **Optimal KING Site Planner** | Evaluates terrain ridges, historical sweeps, live-horizon nodes, and RF deadspots to rank the top `#1–#5` relay coordinates and optimal mast heights (`3m–30m`). |

---

## ⚡ Fast Start by Platform

* **📱 Android (Phones, Tablets & Foldables):** Download **[`MeshMaps-Android.apk`](https://github.com/Prymz1/MeshMaps/releases/latest/download/MeshMaps-Android.apk)** from [GitHub Releases](https://github.com/Prymz1/MeshMaps/releases/latest) and install directly.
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
