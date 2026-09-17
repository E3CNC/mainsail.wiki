# Quick Start

Get this fork running on your own machine in a few minutes.
Pick the path that matches your setup:

- **Upstream Mainsail already installed** → [[Replace Mainsail]]
- **No Mainsail installed yet** → [[Fresh Install]]

## Either way, you need

- A machine running Klipper + Moonraker with network access to github.com
- SSH access to edit `moonraker.conf` and restart Moonraker
- The web UI installed (or to be installed) at a known path
  (default `~/mainsail`)

## Heads up before you start

- Do not run an update mid-print; Moonraker refuses, but check first.
- This UI has no built-in update screen. Manage updates through the
  Moonraker API or another client until update UI lands here.
- This is a different product, not a newer upstream: a CNC interface
  without the printer-only panels (AFC, MMU, Spoolman, heightmap).
