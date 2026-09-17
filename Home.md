# Mainsail (E3CNC fork)

CNC web interface for Klipper-based machines, forked from
[mainsail-crew/mainsail](https://github.com/mainsail-crew/mainsail).
Vue 3 + Vuetify 3 frontend talking to Moonraker over WebSocket.

**Stack:** Vue 3.5, Vuetify 3, Vuex 4, vue-router 4, TypeScript (strict), Vite 7.

## Features

- Dashboard with CNC panels: WCS preview (G54–G59) with click-to-move,
  DRO, jog controls, MDI console, spindle and coolant control, CNC status
- G-code files and 3D viewer, print history, timelapse, webcam, machine pages
- CNC Machines view (multi-machine farm)

## Releases

Tagged `e3cnc-mainsail-v*` releases ship `mainsail.zip`, built by the
"E3CNC Release" workflow. Latest:
[releases](https://github.com/E3CNC/mainsail/releases).

## Using this fork

New here? Start with [[Quick Start]]. See [[Update Manager]] for pointing
Moonraker's update manager at this fork.

## Source

- Repo: [E3CNC/mainsail](https://github.com/E3CNC/mainsail)
- Issues: [E3CNC/mainsail/issues](https://github.com/E3CNC/mainsail/issues)
