# OrcaSlicer 2.5.x + Snapmaker U1 — Advanced Engineering & Update Guide

Field-tested engineering notes for running **OrcaSlicer 2.5.x**, **U1 Control (`bloodf/u1control`)**, **Spooler (`bloodf/spooler`)**, **Spoolman**, and **mixed-nozzle (`0.4 + 0.6 mm`)** setups reliably on the Snapmaker U1.

*Last upstream audit: **2026-12-02** against OrcaSlicer `v2.5.3`, `u1control v0.27.0`, and `spooler v0.39.1`.*

---

## 1. Upstream Audit Matrix (What Is Fixed Upstream vs. What Still Needs Care)

| Area / Issue | Upstream Status (Dec 2026) | Action Needed? | Notes |
| --- | --- | :---: | --- |
| **U1 Rod Clearance** (`26 / 41.2 mm`) | Fixed in OrcaSlicer ≥ `2.5.2` (PR #17276 / #17099) | No | Comes automatically via system preset `fdm_U1`. |
| **Calibration Tab Crash (Multi-Nozzle / U1)** | Fixed in OrcaSlicer `v2.5.3` (PR #17817) | No | Core slicer fix. |
| **Flush Multiplier & Move Gizmo Crash** | Fixed in OrcaSlicer `v2.5.3` | No | Core slicer fix. |
| **Per-file Network Popups for Thumbnails** | Fixed in `u1control ≥ 0.17.1` | No | Origin is granted per host. |
| **Cool Plate / CryoGrip (`35 °C`) Overridden by Spoolman** | Fixed in `spooler ≥ 0.32.6` (`bed_temps(bed, parent_config)`) | Optional | Keep explicit `35 °C` guard for non-abrasive PLA as belt-and-suspenders. |
| **Adaptive Bed Mesh vs. Full 11×11 Mesh** | Upstream default stays `whole_bed_mesh = true` | **Yes** | Set `whole_bed_mesh = false` for fast adaptive mesh per print (see §2). |
| **Automap `PLA` vs. `PLA+` (1,000,000 penalty)** | Still unpatched in `u1.py` (`match_cost`) | **Yes** | See [`patches/u1control_automap.patch`](patches/u1control_automap.patch). |
| **Mixed-Nozzle Sync (`0.4 + 0.6 mm`)** | Still passes only `printer_model` | **Yes** | See [`patches/u1control_sync_mixed_nozzle.patch`](patches/u1control_sync_mixed_nozzle.patch). |
| **Spooler LAN / Mix Compatibility & Unspooled Filaments** | Still sets `compatible_printers = [target]` only | **Yes** | See [`patches/spooler_filament_profiles.patch`](patches/spooler_filament_profiles.patch). |
| **`layer_change_gcode` in Machine Profile** | Still missing upstream in `fdm_U1` | **Yes** | Included in the LAN machine profiles here (`SET_PRINT_STATS_INFO TOTAL_LAYER=... CURRENT_LAYER=...`) so Klipper & Home Assistant track layer progress accurately. |
| **Plugin Sandbox Permissions (`.install_state.json`)** | Strict audit remains active in Orca `2.5.3` | **Yes** | Merge (do not overwrite) `threading`, `full_access`, and your printer/Spoolman HTTP hosts after plugin updates. |
| **`filament_colour` API Write Block** | Blocked by OrcaSlicer `2.5.x` plugin API (`set_slot_color` pending PR #17114) | Observe | `u1control ≥ 0.22.0` uses `set_slot_color` automatically once OrcaSlicer enables it; verify slot colors in the **Prepare** tab until then. |

---

## 2. Adaptive Bed Mesh vs. Full 11×11 Calibration

You usually want **both** behaviors depending on what changed:

1. **Daily Printing (Adaptive Mesh — Fast):**
   - Set `whole_bed_mesh = false` in U1 Control settings (`plugin_data/.../settings.json`, `spooler/u1_settings.json`, and `orca_plugins/config.json`).
   - U1 Control keeps OrcaSlicer's adaptive `BED_MESH_CALIBRATE mesh_min=... mesh_max=...` probe area instead of probing all 121 points every time.
2. **After Swapping Build Plates (Full 11×11 Mesh):**
   - Run **Calibration → Bed Leveling** directly on the U1 touchscreen, **or** temporarily toggle *"Whole-bed bed mesh"* on in **U1 Control → Settings**.

---

## 3. Why `U1 print setup` Sometimes Gets Skipped

The U1 Control pre-print dialog (`U1 print setup`) is attached to the **Process Preset** under *Others → Slicing Pipeline Plugin*:

```json
"slicing_pipeline_plugin": ["U1 print setup"]
```

If you open a foreign `.3mf` file or switch back to a built-in system preset (e.g. `0.28 Extra Draft @Snapmaker U1`), that hook is missing and OrcaSlicer uploads directly to Moonraker (`start_print=true`) without showing the U1 Control dialog. Always double-check that one of the `U1 ...` user process presets is active before slicing.

---

## 4. Importing Third-Party `.3mf` Files Safely

1. Set **Load behavior → Import geometry only** in OrcaSlicer so downloaded project files do not silently overwrite your U1 machine limits, G-code, temperatures, flow, or retract values.
2. Note that `.gcode.3mf` files are already sliced—use the model file or un-sliced project `.3mf` instead.
3. For multi-color `.3mf` files where you want to keep designer color painting while switching to your own U1 profiles, inspect or use a conversion helper such as **Munch-3MF** alongside manual review of:
   - Orientation & seam placement
   - Support type, painted support blockers/enforcers, and top Z distance
   - Brim, wall count, local modifiers, and filament-to-toolhead assignment
4. Never trust foreign printer accelerations or speeds blindly. Keep toolhead travel ≤ `500 mm/s` and bed temperature ≤ `100 °C` for the Snapmaker U1.

---

## 5. Build Plate Textures & Smart Bed Detection

The LAN machine profiles include smart bed-type detection in `machine_start_gcode` and pair with the 4 custom bed textures in [`machine/`](machine/):

| Plate / OrcaSlicer Bed Type | Texture PNG | Typical PLA Bed Temp | Z-Offset Applied |
| --- | --- | :---: | :---: |
| **Textured PEI Plate** (Original) | [`Snapmaker U1_original_bed.png`](machine/Snapmaker%20U1_original_bed.png) | `55–65 °C` | `0.00 mm` |
| **High Temp Plate** (Carbon-Fiber) | [`Snapmaker U1_carbon_bed.png`](machine/Snapmaker%20U1_carbon_bed.png) | `55–60 °C` | `-0.07 mm` |
| **Cool Plate / CryoGrip Glacier** | [`Snapmaker U1_glacier_bed.png`](machine/Snapmaker%20U1_glacier_bed.png) | `35 °C` (or `45–55 °C` per BIQU spec) | `-0.07 mm` |
| **Smooth Plate** | [`Snapmaker U1_smooth_bed.png`](machine/Snapmaker%20U1_smooth_bed.png) | `55–60 °C` | `-0.07 mm` |

> **Safety:** Always verify your first layer visually when switching between Textured PEI, Carbon, and CryoGrip Glacier plates. BIQU's official Fine Texture Glacier spec lists `45–55 °C` for PLA and `60–75 °C` for PETG; `35 °C` is a Cool Plate starting point for strong adhesion on clean Glacier sheets.

---

## 6. Recommended Plugin Stack & Known Pitfalls

- **U1 Control (`bloodf/u1control`)** — printer status, 3D bed mesh, pre-print mapping, Spoolman consumption tracking.
- **Spooler (`bloodf/spooler`)** — live Spoolman inventory & generated filament presets.
- **Shape-Aware Arrange / Organizer** — contour-aware build plate packing.
- **Munch-3MF** — converts foreign `.3mf` projects while keeping colors and your U1 profiles.
- **Print Calculator** & **BumpMesh Textures** — optional utility plugins.
- **Do NOT activate SnapSend alongside U1 Control** (keep SnapSend inactive to avoid overlapping print hooks).

### Common Pitfalls

1. **OrcaSlicer Sandbox Errors (`PermissionError: Plugin attempted audited operation`)**
   - After plugin updates, ensure `.install_state.json` keeps `threading: true`, `full_access: true`, and your local HTTP endpoints (e.g. `http://192.168.x.x` for Moonraker and `http://127.0.0.1:7912` for Spoolman). Merge permissions rather than replacing the file so new plugin capabilities stay intact.
2. **Dual User Directories (Local + Orca Cloud)**
   - If you sign into Orca Cloud, OrcaSlicer maintains presets separately under `user/default/` and `user/<cloud-account-uuid>/` (including `_local/spooler/filament/`). Keep intentional edits synced in both locations.
3. **Orca Cloud-Sync `.info` Trap (`HTTP 409`)**
   - When placing local `.json` presets into a Cloud-synced account folder (`sync_user_preset: true`), the companion `.info` file needs `sync_info = create` and an **empty** `setting_id = `. Reusing a stale or unknown `setting_id` with an empty `sync_info` triggers `HTTP 409` and can cause OrcaSlicer to prune local presets on startup.
4. **Empty Toolheads During Sync**
   - Toolheads with no loaded filament are skipped by `u1control`'s `sync_project`; the corresponding slot in the **Prepare** tab retains whatever came from the `.3mf`.
5. **Abrasive Filaments (CF / GF)**
   - Always use **Hardened Steel (HRC ≥ 40)** hotends for `PLA-CF`, `PETG-CF`, or any glass/carbon-fiber filament—**never** stainless steel nozzles.

---

## 7. Recommended Spoolman Extra Fields

If you pair Spooler + U1 Control with **Spoolman**, these 5 extra fields keep slicer tuning values cleanly attached to each filament/spool:

| Entity | Key | Type | Unit | Purpose |
| --- | --- | --- | --- | --- |
| `filament` | `orca_filament_preset` | `text` | — | Matching OrcaSlicer preset name |
| `filament` | `orca_flow_ratio` | `float` | — | Calibrated flow ratio |
| `filament` | `orca_pressure_advance` | `float` | — | Calibrated PA value |
| `filament` | `orca_max_volumetric_speed` | `float` | `mm³/s` | Max volumetric flow limit |
| `spool` | `dried` | `datetime` | — | Last drying timestamp |

---

## 8. Safe Update Checklist (OrcaSlicer & Plugins)

1. Confirm no print is active and close OrcaSlicer completely.
2. Back up `%APPDATA%\OrcaSlicer` (`OrcaSlicer.conf`, `user\`, `orca_plugins\`, `spooler\`, `u1control\`).
3. Check GitHub release notes/diffs to see whether any patch in [`patches/`](patches/) is now fixed upstream.
4. Install the OrcaSlicer update, start once, update plugins via **Plugins → Refresh**, then **close OrcaSlicer again**.
5. Re-apply any still-needed patches from [`patches/`](patches/), delete stale `__pycache__/*.pyc` files, and merge `.install_state.json` permissions.
6. Verify `whole_bed_mesh = false`, run `python tools/verify_orcaslicer_profiles.py`, restart OrcaSlicer, and test:
   - Spooler tab loads inventory
   - U1 Control connects & shows bed mesh
   - Mixed-nozzle (`0.4+0.6`) dropdown & *"Apply to project filaments"* work without errors
   - Slicing opens the `U1 print setup` dialog and maps `PLA+` cleanly
   - No `PermissionError` in `%APPDATA%\OrcaSlicer\log\debug_*.log.0`
