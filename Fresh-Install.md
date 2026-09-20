# Fresh Install

Register this fork with Moonraker's update manager on a machine with
no web UI managed yet. Coming from upstream Mainsail? See
[[Replace Mainsail]] instead.

## 1. Download and extract the release

**Do NOT `git clone`** — it gives TypeScript source files that fail to serve
with correct MIME types (Nginx serves `.ts` as `video/mp2t`, browser rejects them).

Use the pre-built release zip instead:

```sh
mkdir -p ~/mainsail
cd ~/mainsail
wget -O mainsail.zip https://github.com/E3CNC/mainsail/releases/download/e3cnc-mainsail-v0.10.5/mainsail.zip
unzip -o mainsail.zip && rm mainsail.zip
```

Verify the install:

```sh
cat ~/mainsail/release_info.json
# Must show: "project_owner": "E3CNC"
# If it shows "mainsail-crew", Moonraker will ignore repo: E3CNC/mainsail
# and pull upstream Mainsail instead — wipe the dir and re-extract.
```

*Important*: The directory must contain files (not be empty). Moonraker's
update_manager will abort with "Invalid install detected" on an empty directory.

## 2. Register the fork

Open `~/printer_data/config/moonraker.conf` and add:

```ini
[update_manager client mainsail]
type: web
channel: stable
repo: E3CNC/mainsail
path: /home/pi/mainsail   # absolute path preferred
```

Use your real install path if it differs from `/home/pi/mainsail`.
Full details and the git-clone alternative: [[Update Manager]].

## 3. Restart Moonraker

```sh
sudo systemctl restart moonraker
```

## 4. Verify

Query the update status:

```sh
curl -s http://localhost:7125/machine/update/status | python3 -m json.tool
```

**Note**: Use `GET`, not `POST` — POST returns `405 Method Not Allowed`.

Look for a `mainsail` entry owned by `E3CNC` under `version_info`.

## 5. Update

Trigger the upgrade to pull the latest release:

```sh
curl -s -X POST http://localhost:7125/machine/update/upgrade \
  -H 'Content-Type: application/json' -d '{"name": "mainsail"}'
```

## 6. Open the UI

Open the browser at your machine's address (e.g. `http://<printer-ip>/`).
The UI should load fully — no black screen, no console errors.

If you see a black screen, check the browser console for:
- `Failed to load module script: MIME type "video/mp2t"` — you cloned the repo
  instead of downloading the release zip. Re-extract the zip.
- `WebSocket connection failed` — Moonraker is not running or not reachable on port 7125.