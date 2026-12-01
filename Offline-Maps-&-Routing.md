# 🗺️ Offline Maps & Routing

MeshMaps uses shared vector **Protomaps (`.pmtiles`)** rendered via MapLibre GL JS—meaning the exact same dark/street/topo map experience works identically across Windows, Linux, Android, and iOS browsers without relying on Google Maps, Apple Maps, or cloud API keys.

---

## 🧱 Adding Offline Protomaps Basemaps (`.pmtiles`)

Place your regional `.pmtiles` vector basemap archives in your configured tiles directory served by `meshmaps-ui` (`/tiles/...`):

* **Vector Basemap Layers Supported:** Roads, highways, water bodies, parks, labels, **3D extruded buildings** (`buildings-3d` at zoom `13.5+`), hiking trails, bikeways, and rail overlays.
* **Online Fallback:** If an offline `.pmtiles` archive is not present for the region you pan to, MeshMaps smoothly falls back to online vector tiles when internet access is available.

---

## ⛰️ US Terrarium DEM Elevation Tiles

High-resolution terrain elevation powers three core MeshMaps systems simultaneously:
1. **3D Hillshade Overlay** (`Map Layers & Basemap → Terrain`)
2. **Live Browser Fresnel LOS Cross-Sections** (inside every Node Popup Card and Dijkstra route weighting)
3. **Backend `meshmaps-rf` 906.875 MHz Contours & Optimal KING Site Planner** (`/tiles/terrain-us/{z}/{x}/{y}` encoded in Terrarium RGB format)

Keeping offline Terrarium DEM tiles loaded locally ensures full RF propagation modeling and site planning work even during internet outages.

---

## 🧭 GPS Navigation & Turn-by-Turn Routing (`Car` / `Bike` / `Foot`)

Open the **GPS Navigation & Routing** card in the left sidebar to navigate directly to nodes, deadspots, or candidate relay sites in the field:

* **Travel Profiles:** Switch between **Car**, **Bike**, and **Foot** profiles depending on whether you are driving to a commercial rooftop or hiking a solar repeater up a trail ridge.
* **1-Click Destinations:**
  * Route from your current **Device GPS** (or selected origin pin) to any **Mesh Node** via its popup card.
  * Route directly to any **👑 Optimal KING Site** or **📍 Audited Pin** with one click.
* **Map Trail Overlays:** Enable **Hiking Trails**, **Bike Paths**, and **3D Buildings** under **Map Layers & Basemap** when scouting mast access on foot.

---

**Next Step:** Explore containers, ports, and logs in **[[Architecture & Ports]]**.