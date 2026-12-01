# 💬 MeshMaps Community & Support

Need help getting **MeshMaps** up and running, troubleshooting a Bluetooth LE radio connection, or planning a new LoRa relay site? Use the channels below so your question or report lands in the right place.

---

## 🧭 Where to Go

| Need | Best Place | What to Include |
| :--- | :--- | :--- |
| **Setup Help & Q&A** | [GitHub Discussions — Q&A](https://github.com/Prymz1/MeshMaps/discussions) | OS, connection type (BLE / USB / TCP), and what you see in the UI |
| **Feature Ideas & RF Requests** | [GitHub Discussions — Ideas](https://github.com/Prymz1/MeshMaps/discussions) | Use case, radio hardware, and how it helps field or desktop mapping |
| **Mesh Show & Tell** | [GitHub Discussions — Show & Tell](https://github.com/Prymz1/MeshMaps/discussions) | Screenshots of your topology, Connectedness score, or KING site plans |
| **Documentation & Guides** | [MeshMaps Wiki](https://github.com/Prymz1/MeshMaps/wiki) | Step-by-step setup, offline `.pmtiles` maps, Auto-Trace, and RF solver docs |
| **Reproducible Bugs** | [GitHub Issues](https://github.com/Prymz1/MeshMaps/issues) | Installed version (`VERSION`), steps to reproduce, and relevant log output |

---

## 🛠️ Quick Self-Checks Before Posting

### 1. Update to the Latest Release
Click the version badge in the top-left MeshMaps header (or restart via `Start-MeshMaps.bat`) to check for a **1-click self-update**. If updating manually:

```powershell
git pull --rebase --autostash origin main
docker compose up -d --build --force-recreate meshmaps-ui meshmaps-bridge meshmaps-rf
```

### 2. Windows Host BLE Bridge (`:8651`) Not Responding / `502 Bad Gateway`
* Confirm your Meshtastic node is **not** actively held open by another app (such as a phone app or a separate browser Web Bluetooth tab) blocking GATT connections.
* Run `Start-MeshMaps.bat` to ensure `meshmaps-daemon.ps1` is running and listening on `http://127.0.0.1:8651/api/status`.
* Check if a stale `.updating_lock` file exists in `data/ui/` from an interrupted update and remove it if no update is running.

### 3. Optimal KING Site Planner or RF Contours Still Warming Up
* On initial boot or after adding new nodes, `meshmaps-rf` solves DEM terrain + 3D building rays (~30–65 seconds depending on node count). Check progress with:

```powershell
docker logs --tail 40 meshmaps-rf
```

---

## 📋 Diagnostic Logs for Bug Reports

When opening a [GitHub Issue](https://github.com/Prymz1/MeshMaps/issues), attaching the tail of the relevant log speeds up fixes significantly (strip any personal GPS coordinates if you prefer privacy):

* **Windows Host BLE & Traceroute Daemon:** `data/ui/host_ble_daemon.log` (and `host_ble_daemon.log.err`)
* **1-Click Self-Updater:** `data/ui/self_update.log` and `data/ui/update-progress.json`
* **Container Logs:**

```powershell
docker logs --tail 60 meshmaps-ui
docker logs --tail 60 meshmaps-bridge
docker logs --tail 60 meshmaps-rf
```

---

## 🤝 Community Guidelines

* **Protect Node Privacy:** Avoid posting someone else's exact residential coordinates without permission—crop screenshots or use Meshtastic's position precision settings when sharing public maps.
* **Share Hardware Context:** Mentioning your radio model, firmware version, antenna/mast setup, and terrain type helps others give accurate LoRa and RF advice.
* **Keep Issues Focused on Code Bugs:** General configuration questions and RF planning discussions belong in [Discussions](https://github.com/Prymz1/MeshMaps/discussions) so the issue tracker stays clean and actionable.