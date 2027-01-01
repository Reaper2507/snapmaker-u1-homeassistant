# OrcaSlicer presets for Snapmaker U1

These [OrcaSlicer 2.5.x](https://github.com/OrcaSlicer/OrcaSlicer/releases) presets cover print settings, matching filaments, LAN printer profiles, custom bed textures, plugin patches, and engineering notes for the **Snapmaker U1** (single-size `0.4 mm`, `0.6 mm`, and mixed `0.4 + 0.6 mm` toolhead setups).

> **Deep dive:** For the OrcaSlicer `2.5.3` / `u1control 0.27.0` / `spooler 0.39.1` upstream audit, adaptive vs. full bed mesh setup, sandbox permissions, Cloud-Sync `.info` pitfall, Spoolman extra fields, and safe update checklist, see **[ADVANCED_GUIDE.md](ADVANCED_GUIDE.md)** and **[patches/](patches/)**.

---

## Key Design Choices (All 8 Process Profiles)

- **Back seam by default:** `seam_position: "aligned_back"` keeps visible front faces clean.
- **Prime tower off by default:** `enable_prime_tower: "0"` — the U1 is a true 4-head toolchanger with no cross-color bleeding inside one nozzle (enable per-project if oozing requires purging).
- **U1 Control hook active:** `slicing_pipeline_plugin: ["U1 print setup"]` so slicing opens the U1 Control pre-print dialog instead of bypassing it.
- **CoreXY kinematics clamped to hardware limits:** Travel ≤ `500 mm/s`, bed temperature ≤ `100 °C`, outer walls tuned to bypass typical CoreXY VFA resonance bands.
- **Decoupled architecture:** Printing goals are strictly separated from filament physics (temperatures, flow ratios, volumetric limits, pressure advance).
- **Built-in hover tooltips:** Every process preset contains descriptive guidance directly in OrcaSlicer.

---

## Process presets (8 consolidated profiles)

### 0.4 mm Nozzle Lineup

| Preset | Layer | Walls / Top / Bottom / Infill | Wall Generator | Best For |
| --- | --- | --- | --- | --- |
| [U1 Detail (0.4) - Figuren, Fein](process/U1%20Detail%20%280.4%29%20-%20Figuren%2C%20Fein.json) | 0.16 mm | 3 · 5/4 · 15% Gyroid | `arachne` | Fine figures, details, visible surfaces. |
| [U1 Balanced (0.4) - Standard, Allround](process/U1%20Balanced%20%280.4%29%20-%20Standard%2C%20Allround.json) | 0.20 mm | 3 · 5/4 · 15% Crosshatch | `arachne` | **Daily Driver:** Balanced all-round standard. |
| [U1 QR-Code & Schild (0.4) - Scharf, Kontrast](process/U1%20QR-Code%20%26%20Schild%20%280.4%29%20-%20Scharf%2C%20Kontrast.json) | 0.20 mm | 2 · 4/3 · 15% Rectilinear | `classic` | Sharp multi-color signs, text, and scannable QR codes. |

### 0.6 mm Nozzle Lineup (High Volumetric Throughput)

| Preset | Layer | Walls / Top / Bottom / Infill | Wall Generator | Best For |
| --- | --- | --- | --- | --- |
| [U1 Balanced (0.6) - Standard, Allround](process/U1%20Balanced%20%280.6%29%20-%20Standard%2C%20Allround.json) | 0.30 mm | 2 · 3/3 · 15% Crosshatch | `arachne` | **0.6 mm Standard:** Enclosures and everyday parts. |
| [U1 Functional (0.6) - Dick & Stabil](process/U1%20Functional%20%280.6%29%20-%20Dick%20%26%20Stabil.json) | 0.32 mm | 3 · 4/3 · 15% Gyroid | `arachne` | Heavy-duty workshop brackets, adapters, and structural parts. |
| [U1 Fast (0.6) - Schnell & Tauglich](process/U1%20Fast%20%280.6%29%20-%20Schnell%20%26%20Tauglich.json) | 0.34 mm | 2 · 3/2 · 15% Adaptive Cubic | `arachne` | Fast, sturdy bins, crates, trays, and organizers. |

### 0.4 + 0.6 mm Mix Lineup (T1/T3 = 0.4 mm · T2/T4 = 0.6 mm)

| Preset | Layer | Walls / Top / Bottom / Infill | Wall Generator | Best For |
| --- | --- | --- | --- | --- |
| [U1 Mix Figuren (0.4+0.6) - Detail & Überhänge](process/U1%20Mix%20Figuren%20%280.4%2B0.6%29%20-%20Detail%20%26%20%C3%9Cberh%C3%A4nge.json) | 0.20 mm | 3 · 5/4 · 15% Gyroid | `arachne` | Detail prints combining `0.4 mm` & `0.6 mm` toolheads. |
| [U1 Mix Balanced (0.4+0.6) - Standard, Allround](process/U1%20Mix%20Balanced%20%280.4%2B0.6%29%20-%20Standard%2C%20Allround.json) | 0.24 mm | 3 · 4/3 · 15% Crosshatch | `arachne` | All-round mixed-nozzle standard using percentage line widths. |

---

## Filament presets (81 JSONs across 0.4 & 0.6 mm)

Tuned for the Snapmaker U1 high-flow hotend and CoreXY motion system. Volumetric flow limits automatically clamp toolhead speeds safely. Key highlights (full interactive picker on the [project website](https://reaper2507.github.io/snapmaker-u1-homeassistant/orcaslicer.html)):

| Preset | Flow Ratio | Max Volumetric Speed (Std / HF) | Nozzle Temp | Recommended Beds | Notes |
| --- | --- | --- | --- | --- | --- |
| [SUNLU PLA+ 2.0](filament/SUNLU%20PLA%2B%202.0.json) | 0.97 | 22 / 38 mm³/s | 215 °C | Textured PEI (60 °C), Cool/Glacier (35 °C) | PA: 0.022. High-speed flow baseline. |
| [Bambu Lab PLA Basic](filament/Bambu%20Lab%20PLA%20Basic.json) | 0.98 | 22 / 35 mm³/s | 220 °C | Textured PEI (55 °C), Cool/Glacier (35 °C) | Standard PLA baseline. |
| [ELEGOO PLA Matte](filament/ELEGOO%20PLA%20Matte.json) | 0.96 | 18 / 30 mm³/s | 210 °C | Textured PEI (55 °C), Cool/Glacier (35 °C) | Low glare finish. |
| [GEEETECH PLA Matte](filament/GEEETECH%20PLA%20Matte.json) | 0.96 | 18 / 30 mm³/s | 210 °C | Textured PEI (55 °C), Cool/Glacier (35 °C) | Consistent matte perimeters. |
| [JAYO High Speed Matte PETG](filament/JAYO%20High%20Speed%20Matte%20PETG.json) | 0.94 | 16 / 28 mm³/s | 245 °C | Textured PEI (75 °C) | PA: 0.038. Fast cooling, low stringing. |
| [Bambu Lab PETG Basic](filament/Bambu%20Lab%20PETG%20Basic.json) | 0.95 | 16 / 26 mm³/s | 250 °C | Textured PEI (70 °C) | Reliable general-purpose PETG. |
| [eSUN PETG Matte](filament/eSUN%20PETG%20Matte.json) | 0.94 | 14 / 24 mm³/s | 240 °C | Textured PEI (75 °C) | Satin matte finish. |
| [ELEGOO PETG-CF](filament/ELEGOO%20PETG-CF.json) | 0.95 | 15 / 24 mm³/s | 250 °C | Textured PEI (75 °C) | PA: 0.032. `required_nozzle_HRC: 3`. **Hardened Steel only — not for stainless steel.** |
| [Bambu Lab PLA-CF](filament/Bambu%20Lab%20PLA-CF.json) | 0.96 | 18 / 28 mm³/s | 220 °C | Textured PEI (55 °C) | `required_nozzle_HRC: 3`. **Hardened Steel only — not for stainless steel.** |
| [Prusament ASA](filament/Prusament%20ASA.json) | 0.96 | 14 / 22 mm³/s | 260 °C | Textured PEI (100 °C) | Bed temperature clamped to U1 hardware limit (`100 °C`). |
| [GEEETECH TPU 95A](filament/GEEETECH%20TPU%2095A.json) | 1.00 | 3.5 / 5.0 mm³/s | 225 °C | Textured PEI (45 °C) | Volumetric cap prevents toolhead jams. |

> **Abrasive filaments (`-CF` / `-GF`):** Always print with **Hardened Steel (HRC ≥ 40)** nozzles. The CF presets here intentionally set `required_nozzle_HRC: ["3"]` and exclude stainless-steel printer profiles.

---

## Machine presets (LAN mode) & Custom Bed Textures

- [Snapmaker U1 (0.4 nozzle) - Edelstahl LAN](machine/Snapmaker%20U1%20%280.4%20nozzle%29%20-%20Edelstahl%20LAN.json) (4× `0.4 mm` Stainless Steel)
- [Snapmaker U1 (0.4+0.6 nozzle) - Mix LAN](machine/Snapmaker%20U1%20%280.4%2B0.6%20nozzle%29%20-%20Mix%20LAN.json) (T1/T3 = `0.4 mm` Stainless Steel, T2/T4 = `0.6 mm` Hardened Steel)
- [Snapmaker U1 (0.6 nozzle) - Hardened Steel LAN](machine/Snapmaker%20U1%20%280.6%20nozzle%29%20-%20Hardened%20Steel%20LAN.json) (4× `0.6 mm` Hardened Steel)

> **Important:** After importing, replace `"print_host": "http://192.168.x.x:7125"` with your own printer's LAN IP/URL. All three presets include `layer_change_gcode` (`SET_PRINT_STATS_INFO`) for Klipper/Home Assistant progress tracking and smart bed-type Z-offset detection.

Included bed texture PNGs in [`machine/`](machine/):
- [`Snapmaker U1_original_bed.png`](machine/Snapmaker%20U1_original_bed.png) — Textured PEI
- [`Snapmaker U1_carbon_bed.png`](machine/Snapmaker%20U1_carbon_bed.png) — Carbon-Fiber (`High Temp Plate`)
- [`Snapmaker U1_glacier_bed.png`](machine/Snapmaker%20U1_glacier_bed.png) — BIQU CryoGrip Glacier (`Cool Plate`)
- [`Snapmaker U1_smooth_bed.png`](machine/Snapmaker%20U1_smooth_bed.png) — Smooth Plate

---

## Install the presets

### Option 1: Copy to your OrcaSlicer User Directory (Recommended)

1. Close OrcaSlicer.
2. Copy [`process/`](process/), [`filament/`](filament/), and [`machine/`](machine/) into your OrcaSlicer user folder:
   - **Windows:** `%APPDATA%\OrcaSlicer\user\default\`
   - **macOS:** `~/Library/Application Support/OrcaSlicer/user/default/`
   - **Linux:** `~/.config/OrcaSlicer/user/default/`
3. Set your U1 LAN IP in the machine preset (`print_host`) and restart OrcaSlicer.

> **Using Orca Cloud?** If `sync_user_preset` is enabled, keep presets synced with your account UUID folder too, and ensure companion `.info` files for locally added presets use `sync_info = create` with an empty `setting_id = ` (details in [`ADVANCED_GUIDE.md`](ADVANCED_GUIDE.md)).

### Option 2: Import via OrcaSlicer UI

1. Open OrcaSlicer.
2. Go to **File → Import → Import Configs...** (`Ctrl + I`).
3. Select the desired `.json` preset files from the repository.

---

<sub>*Note: Process and filament presets in this repository were AI-assisted and validated for the Snapmaker U1. Verify results on your specific machine, nozzles, and build plates.*</sub>
