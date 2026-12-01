# 🚀 Installation & Quick Start

MeshMaps runs locally via Docker Compose paired with a lightweight Windows Host Bluetooth LE (BLE) daemon (or native Linux networking), keeping your node database, traceroute sweeps, and offline map tiles completely under your control.

---

## 📋 Prerequisites

* **Docker Desktop** (Windows/macOS) or **Docker Engine + Compose plugin** (Linux)
* **Git** (for cloning and 1-click self-updates)
* **Windows Host BLE Users:** **Python 3.10+** and a Bluetooth 4.2+ adapter (built-in laptop/desktop Wi-Fi+BT card or USB dongle)

---

## 🪟 One-Click Windows Setup (`Start-MeshMaps.bat`)

Because Docker Desktop on Windows runs inside a WSL2 Linux VM without native Bluetooth LE pass-through, MeshMaps includes a native Windows bootstrapper and background host daemon (`meshmaps-daemon.ps1`) that bridges Windows BLE/Serial radios directly into the UI.

1. Clone the repository:
   ```powershell
   git clone [https://github.com/Prymz1/MeshMaps.git](https://github.com/Prymz1/MeshMaps.git)
   cd MeshMaps
   ```
2. Launch MeshMaps:
   ```powershell
   .\Start-MeshMaps.bat
   ```
3. **What `Start-MeshMaps.bat` handles automatically:**
   * Creates and populates the local `.venv` Python environment (`bridge/requirements.txt`) for Windows BLE (`bleak` + `meshtastic`).
   * Builds and starts the Docker stack (`meshmaps-ui`, `meshmaps-bridge`, `meshmaps-rf`, and `meshmaps-meshtastic-web`).
   * Starts the background `meshmaps-daemon.ps1` watchdog on `127.0.0.1:8651` to manage radio sessions.
   * Opens the MeshMaps dashboard in your default browser once healthy (`http://127.0.0.1:8513/` by default, or your custom `MESHMAPS_PORT` in `.env`).

---

## 🐧 Linux / Docker Compose Deployment

On Linux hosts (x86_64 or Raspberry Pi 5 64-bit), you can bring up the entire stack directly via Docker Compose:

```bash
git clone [https://github.com/Prymz1/MeshMaps.git](https://github.com/Prymz1/MeshMaps.git)
cd MeshMaps
docker compose up -d --build
```

* For TCP/Wi-Fi Meshtastic nodes, connect directly via IP in the **Radio Switcher**.
* For USB Serial nodes on Linux, pass your serial device (e.g., `/dev/ttyACM0` or `/dev/ttyUSB0`) to `meshmaps-bridge` in `docker-compose.yml`.

---

## ⚙️ Customizing Ports (`.env`)

If the default UI port conflicts with another self-hosted service, create or edit `.env` in the repository root:

```ini
MESHMAPS_PORT=8613
```

Then recreate the UI container:

```powershell
docker compose up -d --force-recreate meshmaps-ui
```

---

## 🔄 1-Click GitHub Self-Updates

MeshMaps checks GitHub tags once at page load without polling in the background during your session:

1. When a newer release tag is available on `origin`, a **New Version Available** modal appears with release notes (and an amber `(vX.Y.Z ↑)` link lights up next to the version badge in the top-left header).
2. Click **Update & Restart** to run the automated 3-step updater:
   * **Step 1/3:** Fetches tags, pulls `origin/main` with `--rebase --autostash`, and updates host `.venv` dependencies if `bridge/requirements.txt` changed.
   * **Step 2/3:** Rebuilds and force-recreates `meshmaps-ui`, `meshmaps-bridge`, and `meshmaps-rf` so updated Nginx templates and RF solvers take effect immediately.
   * **Step 3/3:** Recycles the Windows Host BLE bridge (`:8651`) cleanly and reloads the browser tab once `/api/status` returns `200 OK`.

### Manual Update Fallback
If you ever prefer updating from the terminal:

```powershell
git pull --rebase --autostash origin main
docker compose up -d --build --force-recreate meshmaps-ui meshmaps-bridge meshmaps-rf
```

---

**Next Step:** Connect your first node in **[[Radio Connection & Switcher]]**.