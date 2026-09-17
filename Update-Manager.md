# Update Manager

To receive this fork through Moonraker's update manager, add the snippet
below to `moonraker.conf` (`~/printer_data/config/moonraker.conf`) and
restart Moonraker.

The same snippet lives in the repo at `docs/examples/update-manager.conf`.

## Recommended: release tracking

This fork publishes `mainsail.zip` to GitHub Releases (tags like
`e3cnc-mainsail-v0.2.0`), which is the artifact shape Moonraker's web
updater consumes. No manual clone needed.

```ini
[update_manager]
refresh_interval: 168
enable_auto_refresh: True

[update_manager client mainsail]
type: web
channel: stable
repo: E3CNC/mainsail
path: ~/mainsail
```

- `channel: stable` follows the Latest release. Use `beta` for pre-releases.
- `path` must be the actual install location of the UI.
  If yours differs from `~/mainsail`, use that path instead.
- After restarting, `machine.update.status` lists a `mainsail` entry owned
  by E3CNC. Upgrade with `machine.update.upgrade`.

## Alternative: git tracking

Only for installs cloned with git. This fails on zip installs because
Moonraker validates the local path as a git repo. Match `primary_branch`
to the branch you have checked out (`git branch --show-current`).

```ini
[update_manager mainsail]
type: git_repo
channel: dev
path: ~/mainsail
origin: https://github.com/E3CNC/mainsail.git
primary_branch: develop
```

## Note

This UI has no update screen, so updates apply through the Moonraker API
or another client that renders update status.
