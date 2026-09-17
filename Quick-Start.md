# Quick Start

Get this fork running on your own machine in a few minutes.

## Prerequisites

- A machine running Klipper + Moonraker with network access to github.com
- SSH access to edit `moonraker.conf` and restart Moonraker
- The web UI installed at a known path (default `~/mainsail`)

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

## Notes

- Do not run an update mid-print; Moonraker refuses, but check first.
- This UI has no built-in update screen. Manage updates through the
  Moonraker API or another client until update UI lands here.

## Replacing an existing Mainsail install

If Moonraker already manages upstream Mainsail, you do not reinstall
anything. Repoint the existing entry at this fork:

1. Find your current section in `moonraker.conf`. It looks like this:

```ini
[update_manager client mainsail]
type: web
channel: stable
repo: mainsail-crew/mainsail
path: ~/mainsail
```

2. Change only the `repo` line:

```ini
repo: E3CNC/mainsail
```

Keep the same `path` so the new files land over the old install.

3. Restart Moonraker, refresh update status, and upgrade (steps 2–4 above).
   Moonraker downloads this fork's release zip and replaces the contents
   of the install path. Hard-refresh your browser (`Ctrl+Shift+R`) to
   drop the cached old UI.

4. If anything breaks, roll back from the API (Moonraker keeps the
   previous version):

```sh
curl -s -X POST http://localhost:7125/machine/update/rollback \
  -H 'Content-Type: application/json' -d '{"name": "mainsail"}'
```

Two caveats:

- Version comparison: your installed version (e.g. upstream `v2.17.0`)
  and this fork's tags (e.g. `e3cnc-mainsail-v0.2.0`) use different
  schemes. If update status reports no update available after repointing,
  use the manual fallback below instead of fighting version detection.
- This is a different product, not a newer upstream: a CNC interface
  with no update screen and without the printer-only panels (AFC, MMU,
  Spoolman, heightmap). Make sure that is what the machine needs before
  replacing a working setup.

### Manual fallback

Deterministic, no version detection involved:

```sh
cp -r ~/mainsail ~/mainsail.backup
curl -sL -o /tmp/mainsail.zip \
  https://github.com/E3CNC/mainsail/releases/latest/download/mainsail.zip
unzip -o /tmp/mainsail.zip -d ~/mainsail
```

Restore from `~/mainsail.backup` if needed. No Moonraker restart required
for static UI files, but hard-refresh the browser.
