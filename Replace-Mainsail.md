# Replace Mainsail

Switch a machine that already runs upstream Mainsail over to this fork.
Starting from scratch? See [[Fresh Install]] instead.

You do not reinstall anything. Repoint the existing entry at this fork:

## 1. Change the repo line

Find your current section in `moonraker.conf`. It looks like this:

```ini
[update_manager client mainsail]
type: web
channel: stable
repo: mainsail-crew/mainsail
path: ~/mainsail
```

Change only the `repo` line:

```ini
repo: E3CNC/mainsail
```

Keep the same `path` so the new files land over the old install.

## 2. Restart, refresh, upgrade

Restart Moonraker, refresh update status, and upgrade
(same as [[Fresh Install]] steps 2–4).
Moonraker downloads this fork's release zip and replaces the contents
of the install path. Hard-refresh your browser (`Ctrl+Shift+R`) to
drop the cached old UI.

## 3. Roll back if needed

If anything breaks, roll back from the API (Moonraker keeps the
previous version):

```sh
curl -s -X POST http://localhost:7125/machine/update/rollback \
  -H 'Content-Type: application/json' -d '{"name": "mainsail"}'
```

## Caveats

- Version comparison: your installed version (e.g. upstream `v2.17.0`)
  and this fork's tags (e.g. `e3cnc-mainsail-v0.2.0`) use different
  schemes. If update status reports no update available after repointing,
  use the manual fallback below instead of fighting version detection.
- Confirm this is what the machine needs before replacing a working
  setup: a CNC interface with no update screen and without the
  printer-only panels (AFC, MMU, Spoolman, heightmap).

## Manual fallback

Deterministic, no version detection involved:

```sh
cp -r ~/mainsail ~/mainsail.backup
curl -sL -o /tmp/mainsail.zip \
  https://github.com/E3CNC/mainsail/releases/latest/download/mainsail.zip
unzip -o /tmp/mainsail.zip -d ~/mainsail
```

Restore from `~/mainsail.backup` if needed. No Moonraker restart required
for static UI files, but hard-refresh the browser.
