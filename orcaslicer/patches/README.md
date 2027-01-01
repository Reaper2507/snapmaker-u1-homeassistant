# Community Plugin Patches for OrcaSlicer 2.5.x + Snapmaker U1

Reference patches solving real-world issues with mixed-nozzle setups (`0.4 + 0.6 mm`), LAN printer profiles, and Spoolman integration on the Snapmaker U1.

> **Important:** When updating a plugin via OrcaSlicer's Plugin Manager, OrcaSlicer extracts the `.whl` archive fresh and overwrites manual edits inside `%APPDATA%\OrcaSlicer\orca_plugins\`. Re-apply the relevant patch after updates and delete old `.pyc` files in `__pycache__` before restarting OrcaSlicer.

| Patch | Target Plugin / File | Tested Versions | Problem Solved | Upstream Status (Dec 2026) |
| --- | --- | --- | --- | --- |
| [`u1control_automap.patch`](u1control_automap.patch) | `bloodf/u1control` → `u1control/u1.py` | `0.15.x – 0.27.0` | `match_cost` treats `PLA` vs. `PLA+` as a 1,000,000-point mismatch and has no slot-index bonus. Patch normalizes `+` / `_MATTE` / ` MATTE` variants and adds a `-500` bonus when filament slot index matches toolhead index (`Slot 4 → T4`). | Still needed (`agent.py` maps matte/high-speed since `0.22.0`, but `u1.py` still compares strings verbatim). |
| [`u1control_sync_mixed_nozzle.patch`](u1control_sync_mixed_nozzle.patch) | `bloodf/u1control` → `u1control/__init__.py` (and `filmatch.py` on `0.24.0+`) | `0.15.x – 0.27.0` | *"Apply to project filaments"* only passes `printer_model`, forcing `0.4 mm` presets onto `0.6 mm` toolheads (e.g. T2/T4). Patch splits `nozzle_diameter` per toolhead and adds bare-name matching for `_local/spooler/` presets. | Still needed. |
| [`spooler_filament_profiles.patch`](spooler_filament_profiles.patch) | `bloodf/spooler` → `spooler/filament_profiles.py` | `0.32.x – 0.39.1` | Generated Spooler presets only list `[target]` in `compatible_printers` (hiding LAN & Mix profiles), skip unspooled Spoolman filaments, and lack safety flags. Patch adds Mix/LAN compatibility, `required_nozzle_HRC: ["3"]` for CF/GF, `+5 °C` on `0.6 mm` presets, `35 °C` Cool/SuperTack bed for non-abrasive PLA, and `/api/v1/filament` fallback in `stocked_filaments`. | Still needed (`bed_temps` for Cool Plate was fixed upstream in `0.32.6`; compatibility & unspooled fallback remain open). |

## Quick Notes

- Always check the upstream diff after a new plugin release before re-applying a patch—function names and modules can move (for example, `pick_filament_preset` moved into `filmatch.py` in `u1control 0.24.0`).
- Remove stale `__pycache__/*.pyc` files after patching so Python picks up the modified source files immediately on restart.
- See [`../ADVANCED_GUIDE.md`](../ADVANCED_GUIDE.md) for the full upstream audit, sandbox permission notes, Cloud-Sync `.info` pitfall, and update checklist.
