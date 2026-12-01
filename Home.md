# 📡 MeshMaps Wiki

Welcome to the official **MeshMaps** documentation! MeshMaps is a self-hosted, offline-capable Meshtastic LoRa topology mapper, live traceroute analyzer, street-level 906.875 MHz RF engine, and Optimal KING Relay Site Planner.

---

## 🚀 Quick Navigation

* **[[Installation & Quick Start]]** — One-click Windows setup (`Start-MeshMaps.bat`), Linux/Docker Compose deployment, and 1-click GitHub self-updates.
* **[[Radio Connection & Switcher]]** — Connecting Meshtastic nodes over Windows Host Bluetooth LE (BLE), USB Serial, or Wi-Fi/TCP, plus live multi-radio switching.
* **[[Auto-Trace & Mesh Connectedness]]** — Running automated traceroute sweeps, viewing Past Traces, testing Single-Point-of-Failure (SPOF) tower drops, and understanding the 5-pillar Connectedness score.
* **[[RF Engine & Optimal KING Site Planner]]** — 906.875 MHz Digital Surface Model (DEM + 3D buildings) propagation contours, Fresnel cross-sections, mast height optimization (`3m`–`30m`), and Click-to-Audit pins.
* **[[Offline Maps & Routing]]** — Adding regional Protomaps `.pmtiles` basemaps, US Terrarium DEM elevation tiles, and offline Car / Bike / Foot GPS turn-by-turn routing.
* **[[Architecture & Ports]]** — Container layout, Windows Host BLE bridge lifecycle, API endpoints, and troubleshooting logs.
* **[[Community & Support]]** — Disscussion board, issues, community things! 
---

## ✨ Core Capabilities at a Glance

| Module | What It Does |
| :--- | :--- |
| **Live Topology & KING Relays** | Maps verified multi-hop traceroutes alongside Dijkstra RF-weighted assumed paths and automatically crowns high-centrality **KING** backbone relays. |
| **Auto-Trace & Historical Sweeps** | Respects Meshtastic's firmware `TRACEROUTE_APP` cooldown while sweeping live nodes, archiving full sweep snapshots for historical comparison. |
| **906.875 MHz 3D RF Solver** | Uses 2-edge Deygout knife-edge diffraction across DEM terrain + 3D building footprints to render Strong, Moderate, Fringe, and Deadspot zones. |
| **Optimal KING Site Planner** | Evaluates terrain ridges, historical sweeps, and RF deadspots to rank the top #1–#5 relay coordinates and optimal mast heights. |
| **Embedded Meshtastic Web & Chat** | Integrated radio switcher and Meshtastic Web UI with persistent local broadcast/DM history and Store & Forward sync. |
| **1-Click Self-Updater** | Checks GitHub releases on startup and updates Git, Docker containers, Nginx templates, and the host BLE daemon in place. |

---

## 🛠️ Fast Start (Windows)

1. Clone the repository and ensure **Docker Desktop** + **Python 3.10+** are installed:
   ```powershell
   git clone [https://github.com/Prymz1/MeshMaps.git](https://github.com/Prymz1/MeshMaps.git)
   cd MeshMaps
   .\Start-MeshMaps.bat