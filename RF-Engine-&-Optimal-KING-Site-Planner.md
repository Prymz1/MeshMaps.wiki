# 🏔️ RF Engine & Optimal KING Site Planner

MeshMaps includes a dedicated containerized Python/NumPy physics engine (`meshmaps-rf`) modeled for **US 906.875 MHz LoRa (LongFast Slot 20)** that combines Digital Elevation Model (DEM) terrain tiles with 3D building footprints.

---

## 📡 Street-Level 906.875 MHz Propagation Contours

Every time your active node topology updates, `meshmaps-rf` builds a `300×300` Digital Surface Model (`DSM = DEM Terrain + 3D Building Height`) across your local cluster and casts `56-step` rays using **2-edge Deygout knife-edge diffraction**, urban canyon scatter loss, water reflection allowances, and building footprint penetration penalties.

Toggle coverage layers under **Live Mesh Key & RF / Map Layers**:
* **Strong (`> -105 dBm`):** Reliable handheld/indoor street-level margin.
* **Moderate (`-118 to -105 dBm`):** Solid outdoor / vehicle roof-mount coverage.
* **Fringe (`-126 to -118 dBm`):** Edge-of-sensitivity LoRa link budget; elevation or high-gain antenna recommended.
* **Deadspot (`< -126 dBm`):** Terrain-shadowed valleys or dense urban canyons within range of the mesh that lack viable signal.

### Node-to-Node Fresnel Cross-Sections
Click any node bar on the map to open its **Node Card**, complete with an interactive **Terrain LOS & 1st Fresnel Zone SVG cross-section** showing ground elevation, obstructions, distance, and clearance status (`Clear`, `Fresnel Graze`, or `Blocked`) from your active radio.

---

## 👑 Optimal KING Site Planner

Located in the left sidebar, the **Optimal KING Site Planner** answers the hardest question in mesh deployment: *"If I put up one new solar/rooftop relay, where does it rescue the most nodes and how high does the mast actually need to be?"*

### How It Works
1. Click **👑 Find Optimal KING Sites**.
2. The solver analyzes:
   * **All GPS Nodes** (weighting unreachable/failed and fringe nodes higher so new relays bridge real gaps),
   * **All Historical Auto-Trace Sweeps** (`trace-history`),
   * **RF Deadspot Polygons**, and
   * **DEM Terrain Ridges + 3D Building Rooftops**.
3. Within seconds, MeshMaps ranks and plots the **Top #1–#5 Optimal Relay Sites** (`👑 #1` through `#5`) on the map, drawing **Clear LOS (green)** and **Fresnel Graze (amber)** sightlines plus rescued deadspot rings.

### Interactive Mast Height Scrubber (`3m` – `30m`)
* Each recommended site computes an automatic **Optimal Mast Height (`★`)**—finding the knee-of-the-curve height (e.g., `6m / 20ft` vs. `15m / 49ft`) where clearing local trees/rooftops unlocks maximum node sightlines without over-building.
* Drag the **Mast Height** slider (`3m` to `30m`) to watch Clear LOS counts, Fresnel Graze links, Rescued Nodes, and **Estimated Mesh Connectedness Gain (`+Pts`)** recalculate dynamically.

### 📍 Click-to-Audit Pin & 🧭 1-Click GPS Routing
* **📍 Audit Pin:** Have access to a specific rooftop, water tower, or park hill? Click **Audit Pin**, then click anywhere on the map to run the exact same 906.875 MHz terrain + mast-height audit on that exact coordinate.
* **🧭 Route Here:** Click **Route Here** on any candidate site or audited pin to generate turn-by-turn **Car, Bike, or Foot** directions straight to the deployment spot.

---

**Next Step:** Configure regional basemaps and elevation data in **[[Offline Maps & Routing]]**.