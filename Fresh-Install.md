# Fresh Install

Register this fork with Moonraker's update manager on a machine with
no web UI managed yet. Coming from upstream Mainsail? See
[[Replace Mainsail]] instead.

## 1. Register the fork

Open `~/printer_data/config/moonraker.conf` and add:

```ini
[update_manager client mainsail]
type: web
channel: stable
repo: E3CNC/mainsail
path: ~/mainsail
```

Use your real install path if it differs from `~/mainsail`.
Full details and the git-clone alternative: [[Update Manager]].

## 2. Restart Moonraker

```sh
sudo systemctl restart moonraker
```

## 3. Verify

Query the update status (via another client, or SSH + curl):

```sh
curl -s -X POST http://localhost:7125/machine/update/status \
  -H 'Content-Type: application/json' -d '{}' | python3 -m json.tool
```

Look for a `mainsail` entry owned by `E3CNC` under `version_info`.

## 4. Update

Trigger the upgrade to pull the latest release:

```sh
curl -s -X POST http://localhost:7125/machine/update/upgrade \
  -H 'Content-Type: application/json' -d '{"name": "mainsail"}'
```

Then open the UI in your browser at your machine's address
(e.g. `http://<printer-ip>/`).
