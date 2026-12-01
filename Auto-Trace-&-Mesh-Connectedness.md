# ⚡ Auto-Trace & Mesh Connectedness

Standard Meshtastic node maps only show where nodes are located—not how packets actually travel. MeshMaps actively probes live nodes to replace guesswork with verified, hop-by-hop RF paths and scores your local network's structural resilience.

---

## 🛰️ Running an Auto-Trace Sweep

Open the **Auto-Trace & Sweep** card in the left sidebar:

1. **Select Sweep Mode:**
   * **Untraced Live:** Probes only live nodes within your active time window (default `2 Hours`) that do not yet have a recent verified route.
   * **All Live Nodes:** Re-verifies every online node from scratch for a fresh full-mesh snapshot.
   * **Continuous Monitor:** Periodically re-probes aging routes (`>30m`) in the background.
2. Click **▶ Auto-Trace**.
3. **Firmware Cooldown Compliance:** Meshtastic firmware enforces a strict ~30-second rate limit on `TRACEROUTE_APP` requests. MeshMaps spaces probes automatically (`34s` cooldown), highlights the actively probed node in pulsing amber on the map, and prioritizes any manual single-node trace clicks in a priority queue.
4. As soon as the final live node resolves, the pulsing probe indicator clears automatically and the completed sweep is archived.

---

## 👑 KING Nodes & Multi-Hop Topology

* **Confirmed Traced Routes (Purple Dashed):** Verified end-to-end paths returned by `TRACEROUTE_APP`. Even if an intermediate infrastructure router hasn't broadcast its own `NODEINFO` packet recently, MeshMaps marks any relay that actively forwarded a live traceroute as RF-live so multi-hop chains render unbroken.
* **Assumed Routes (Subtle Slate/Blue):** For online nodes not yet traced, MeshMaps computes a hop-constrained, terrain-LOS-weighted Dijkstra relay tree that prefers proven **KING** relays and neighbor telemetry.
* **👑 KING Relays:** Any intermediate node anchoring **2 or more** confirmed multi-hop destinations (or ≥34% of active multi-hop paths on smaller meshes) earns a **KING crown** on its map bar and appears in the **KING Leaderboard**.

### Useful Map Filters (`Mesh Nodes & Filters`)
* **Live Only:** Hide offline historical nodes outside your selected time window (`2h` optimal `6σ`, `6h`, `24h`, etc.).
* **Traced Only:** Declutter the map down to your origin node and confirmed traced chains.
* **👑 King Only:** Isolate your critical backbone relays.
* **LOS/Graze:** Overlay direct 906.875 MHz Clear LOS (green) and Fresnel Graze (amber) rays from your active origin.

---

## 📊 The 5-Pillar Mesh Connectedness Score (`0–100`)

Located at the top of the left sidebar, **Mesh Connectedness** grades real-world mesh health (`Fragile`, `Moderate`, `Resilient`, `Fortified`) across five weighted pillars:

1. **Live Reachability:** Percentage of online GPS nodes successfully verified via traceroute vs. `NO_CONNECTION` failures.
2. **Relay Redundancy & KING Distribution:** Evaluates whether traffic is balanced across multiple relays or bottlenecked through a single fragile choke point.
3. **Hop Depth Efficiency:** Balances healthy multi-hop extension against excessive hop-limit exhaustion (`6–7` hops).
4. **Link SNR Margin:** Incorporates directional per-hop SNR telemetry reported along traced edges.
5. **906.875 MHz RF Backbone Viability:** Cross-checks inter-node DEM + 3D building line-of-sight links solved by `meshmaps-rf`.

---

## 💥 Single-Point-of-Failure (SPOF) Tower-Drop Simulator

Want to know what happens to your city's mesh if a key rooftop router loses power?
1. Click any **👑 KING** node on the map (or in the KING Leaderboard) and click **Simulate Drop (SPOF)**.
2. MeshMaps marks downstream routes **Severed** unless the Dijkstra RF solver finds a viable multi-hop backup relay with clear/graze terrain sightlines—instantly showing which neighborhoods get isolated.

---

## 🗂️ Past Traces Archive

Click **Past Traces** in the **Auto-Trace & Sweep** card to browse historical sweeps:
* View timestamped reachability tallies, hop counts, and historical KING nodes from prior runs or different base radios, and overlay past sweep topologies directly onto the map.

---

**Next Step:** Find the best location for a new relay in **[[RF Engine & Optimal KING Site Planner]]**.