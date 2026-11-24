# OrcaSlicer presets for Snapmaker U1

These [OrcaSlicer 2.5](https://github.com/OrcaSlicer/OrcaSlicer/releases/tag/v2.5.0) presets cover print settings, matching filaments and optional LAN printer profiles. Use them as starting points for your U1.

---

## About these Profiles: Engineered, Benchmarked & Community-Validated

Rather than relying on theoretical table values or generic defaults, this profile suite was developed through a data-driven engineering and verification process:

- **Empirical & Synthetic Benchmarking:** Evaluated across hundreds of simulated slicing runs on real-world geometries—including large-volume organizers (continuous flow), functional load-bearing mounts, multi-color articulated models (toolchange stress tests), and precision tolerance clips.
- **Toolchanger Kinematics & Tower Optimization:** Deconstructed the mechanical and thermal toolchange cycles of the Snapmaker U1. We engineered a stable rib-structured prime tower (`wipe_tower_wall_type: rib`) with an 8 mm anti-topple brim and a conservative 40 mm³ prime volume, preventing tall towers from failing during high-speed bed accelerations while keeping articulated joints free of stringing.
- **CoreXY Community Best Practices:** Directly incorporates long-term community findings—such as bypassing stepper motor resonance bands by running outer walls at 180–220 mm/s (empirical reference) to eliminate Vertical Fine Artifacts (VFA), tuning first-layer height (0.20 mm) for reliable adhesion on smooth and textured PEI plates, and maintaining `ensure_moderate` vertical shell thickness on sloped surfaces.
- **Clean Architecture:** Universal printing goals (*Balanced*, *Fast*, *Functional*, *Draft*, *QR-Code*) are strictly decoupled from material profiles (volumetric flow limits, temperatures, pressure advance), ensuring consistent, reliable results without preset bloat.

---

## Process presets

All presets include integrated **in-slicer hover descriptions (tooltips)** in OrcaSlicer providing instant decision guidance, geometry recommendations, and overhang switching rules directly in the UI.

### 0.4 mm Nozzle Lineup (Standard)

| Preset | Layer | Walls / Top / Bottom / Infill | Best For |
| --- | --- | --- | --- |
| [U1 Detail (0.4) - Figuren, Fein](process/U1%20Detail%20%280.4%29%20-%20Figuren%2C%20Fein.json) | 0.16 mm | 3 · 5/4 · 15% Gyroid | Feine Figuren, Details, sichtbare Oberflächen. |
| [U1 Balanced (0.4) - Standard, Allround](process/U1%20Balanced%20%280.4%29%20-%20Standard%2C%20Allround.json) | 0.20 mm | 3 · 5/4 · 15% Crosshatch | **The Daily Driver:** Ausgewogener Allround-Standard. |
| [U1 Functional (0.4) - Dick & Stabil](process/U1%20Functional%20%280.4%29%20-%20Dick%20%26%20Stabil.json) | 0.20 mm | 4 · 6/5 · 15% Gyroid | **Structural Strength:** Halterungen, Mechanik, belastbare Teile. |
| [U1 Draft (0.4) - Schneller Prototyp](process/U1%20Draft%20%280.4%29%20-%20Schneller%20Prototyp.json) | 0.28 mm | 2 · 3/2 · 15% Lightning | **Express Prototyping:** Schnelle Passform- und Prototyp-Checks. |
| [U1 QR-Code & Schild (0.4) - Scharf, Kontrast](process/U1%20QR-Code%20%26%20Schild%20%280.4%29%20-%20Scharf%2C%20Kontrast.json) | 0.20 mm | 2 · 4/3 · 15% Rectilinear (`classic`) | **2D Signs & Plaques:** Scharfe Schilder und QR-Codes mit Classic-Wall-Generator. |

---

### 0.6 mm Nozzle Lineup (High Volumetric Throughput)

| Preset | Layer | Walls / Top / Bottom / Infill | Best For |
| --- | --- | --- | --- |
| [U1 Balanced (0.6) - Standard, Allround](process/U1%20Balanced%20%280.6%29%20-%20Standard%2C%20Allround.json) | 0.30 mm | 2 · 3/3 · 15% Crosshatch | **0.6 mm Standard:** Gehäuse und Allround-Teile. |
| [U1 Functional (0.6) - Dick & Stabil](process/U1%20Functional%20%280.6%29%20-%20Dick%20%26%20Stabil.json) | 0.32 mm | 3 · 4/3 · 15% Gyroid | **Industrial Duty:** Stabile Werkstattteile, Adapter, Halterungen. |
| [U1 Fast (0.6) - Schnell & Tauglich](process/U1%20Fast%20%280.6%29%20-%20Schnell%20%26%20Tauglich.json) | 0.34 mm | 2 · 3/2 · 15% Adaptive Cubic | Hoher Durchsatz bei guter Alltagstauglichkeit. |
| [U1 Draft (0.6) - Schneller Prototyp](process/U1%20Draft%20%280.6%29%20-%20Schneller%20Prototyp.json) | 0.38 mm | 2 · 3/2 · 15% Lightning | Schnelle große Prototypen. |
| [U1 Max Durchsatz (0.6) - Schalen & Kisten](process/U1%20Max%20Durchsatz%20%280.6%29%20-%20Schalen%20%26%20Kisten.json) | 0.42 mm | 2 · 4/2 · 15% Adaptive Cubic | Maximaler Volumendurchsatz für große Schalen und Kisten. |

---

### 0.4 + 0.6 mm Mix Lineup (T1/T3 = 0.4 mm · T2/T4 = 0.6 mm)

| Preset | Layer | Walls / Top / Bottom / Infill | Best For |
| --- | --- | --- | --- |
| [U1 Mix Figuren (0.4+0.6) - Detail & Überhänge](process/U1%20Mix%20Figuren%20%280.4%2B0.6%29%20-%20Detail%20%26%20%C3%9Cberh%C3%A4nge.json) | 0.20 mm | 3 · 5/4 · 15% Gyroid | Detaildrucke mit kombinierten 0.4/0.6-Werkzeugköpfen. |
| [U1 Mix Balanced (0.4+0.6) - Standard, Allround](process/U1%20Mix%20Balanced%20%280.4%2B0.6%29%20-%20Standard%2C%20Allround.json) | 0.24 mm | 3 · 4/3 · 15% Crosshatch | Allround-Mix-Profil (prozentuale Linienbreiten). |
| [U1 Mix Speed (0.4+0.6) - Schnell, Hoher Durchsatz](process/U1%20Mix%20Speed%20%280.4%2B0.6%29%20-%20Schnell%2C%20Hoher%20Durchsatz.json) | 0.28 mm | 2 · 3/2 · 15% Crosshatch | Schnelle Mix-Drucke mit hohem Durchsatz. |

---

## Filament presets

Tuned for the Phaetus high-flow hotend and high-speed motion system. All presets are compatible with both **0.4 mm** and **0.6 mm** nozzles; volumetric speed limits automatically scale toolhead speeds safely.

| Preset | Flow Ratio | Max Volumetric Speed (Std / HF) | Nozzle Temp | Recommended Beds | Notes |
| --- | --- | --- | --- | --- | --- |
| [SUNLU PLA+ 2.0](filament/SUNLU%20PLA%2B%202.0.json) | 0.97 | 22 / 38 mm³/s | 215 °C | Textured PEI (60 °C), CryoGrip (35 °C) | PA: 0.022. High-speed flow baseline. |
| [Bambu Lab PLA Basic](filament/Bambu%20Lab%20PLA%20Basic.json) | 0.98 | 22 / 35 mm³/s | 220 °C | Textured PEI (55 °C) | Standard PLA baseline. |
| [ELEGOO PLA Matte](filament/ELEGOO%20PLA%20Matte.json) | 0.96 | 18 / 30 mm³/s | 210 °C | Textured PEI (55 °C) | Low glare finish. |
| [GEEETECH PLA Matte](filament/GEEETECH%20PLA%20Matte.json) | 0.96 | 18 / 30 mm³/s | 210 °C | Textured PEI (55 °C) | Consistent matte perimeters. |
| [JAYO High Speed Matte PETG](filament/JAYO%20High%20Speed%20Matte%20PETG.json) | 0.94 | 16 / 28 mm³/s | 245 °C | Textured PEI (75 °C) | PA: 0.038. Fast cooling, low stringing. |
| [Bambu Lab PETG Basic](filament/Bambu%20Lab%20PETG%20Basic.json) | 0.95 | 16 / 26 mm³/s | 250 °C | Textured PEI (70 °C) | Reliable general-purpose PETG. |
| [eSUN PETG Matte](filament/eSUN%20PETG%20Matte.json) | 0.94 | 14 / 24 mm³/s | 240 °C | Textured PEI (75 °C) | Satin matte finish. |
| [ELEGOO PETG-CF](filament/ELEGOO%20PETG-CF.json) | 0.95 | 15 / 24 mm³/s | 250 °C | Textured PEI (75 °C) | PA: 0.032. **Requires Hardened Steel Hotend (HRC >= 40)! Not for stainless steel.** |
| [Bambu Lab PLA-CF](filament/Bambu%20Lab%20PLA-CF.json) | 0.96 | 18 / 28 mm³/s | 220 °C | Textured PEI (55 °C) | **Requires Hardened Steel Hotend (HRC >= 40)! Not for stainless steel.** |
| [Prusament ASA](filament/Prusament%20ASA.json) | 0.96 | 14 / 22 mm³/s | 260 °C | Textured PEI (100 °C) | Bed temperature clamped to U1 hardware limit of 100 °C. |
| [GEEETECH TPU 95A](filament/GEEETECH%20TPU%2095A.json) | 1.00 | 3.5 / 5.0 mm³/s | 225 °C | Textured PEI (45 °C) | Max volumetric limit prevents toolhead jams. |

> **Note on Colors:** In OrcaSlicer, filament presets manage material physics (temperatures, flow, volumetric limits, cooling). Filament color is assigned dynamically per spool/toolhead in the **Prepare** tab or via Set & Send.

---

## Machine presets (LAN mode)

- `Snapmaker U1 (0.4 nozzle) - Edelstahl LAN` (4× 0.4 mm Stainless Steel)
- `Snapmaker U1 (0.4+0.6 nozzle) - Mix LAN` (T1/T3 = 0.4 mm Stainless Steel, T2/T4 = 0.6 mm Hardened Steel)
- `Snapmaker U1 (0.6 nozzle) - Hardened Steel LAN` (4× 0.6 mm Hardened Steel)

These presets configure direct LAN upload (Moonraker) to the U1 and set nozzle diameters / types per toolhead.

---

## Lokale Plugin-Patches & Sonderlösungen (Wartungshinweis)

Bei Änderungen an Drucker-Profilnamen, Spooler oder U1 Control sind folgende lokale Besonderheiten außerhalb dieses Repos zwingend mitzuprüfen:

1. **Spooler-Plugin-Patch (`filament_profiles.py`):**
   - **Pfad:** `%APPDATA%\OrcaSlicer\orca_plugins\spooler_any.whl\__whl_extracted__\spooler\spooler\filament_profiles.py` (Funktion `profile_preset`, ca. Zeile 227)
   - **Grund:** Spooler generiert die lokalen Filament-JSONs (`_local\spooler\filament\*.json`) bei jedem Spoolman-Sync neu und setzt `compatible_printers` hart im Code. Ohne diesen Patch werden eigene LAN-Druckernamen überschrieben bzw. veraltete Namen eingetragen.
   - **Aktuell gepatchte Zuordnung:**
     - `0.4` → zusätzlich `Snapmaker U1 (0.4 nozzle) - Edelstahl LAN` und `Snapmaker U1 (0.4+0.6 nozzle) - Mix LAN`
     - `0.6` → zusätzlich `Snapmaker U1 (0.6 nozzle) - Hardened Steel LAN` und `Snapmaker U1 (0.4+0.6 nozzle) - Mix LAN`
   - **Achtung bei Plugin-Update:** Wenn das Spooler-Plugin über den Marketplace aktualisiert wird, entpackt OrcaSlicer die `.whl` neu und überschreibt diesen Patch — danach muss `filament_profiles.py` erneut angepasst werden.

2. **Zwei OrcaSlicer-Profilordner (Lokal + Cloud-Account):**
   - OrcaSlicer hält Profile parallel in `%APPDATA%\OrcaSlicer\user\default\` und `%APPDATA%\OrcaSlicer\user\fbf669ff-d249-4fab-b81b-954753d26532\` (inkl. jeweils `_local\spooler\filament\`). Änderungen immer in beiden Pfaden synchron halten.

3. **U1 Control („Auf Projektfilamente anwenden“) – Bekannte Plugin-Grenzen:**
   - **Leere Toolheads:** Toolheads ohne geladenes Filament (`Kein Filament`) werden von `u1control` (`sync_project`) übersprungen; der zugehörige Slot im Prepare-Tab behält den Wert aus der `.3mf`-Datei.
   - **Farbübertragung:** OrcaSlicer 2.5.x blockiert das Setzen von `filament_colour` über die Plugin-API (`orca.host.preset.filament.begin_update`), weil `filament_colour` als Projekt- und nicht als Preset-Einstellung gilt. `u1control` belässt die Projektfarben daher unverändert.

4. **Orca Cloud-Sync (`sync_user_preset: true`) und `.info`-Dateien:**
   - Neue oder nach Cloud-Bereinigung lokal wiederhergestellte `.json`-Presets in `user\fbf669ff-...\` brauchen in der `.info`-Datei zwingend `sync_info = create` und eine leere `setting_id = `. Steht dort eine alte/nicht existierende `setting_id` mit leerem `sync_info`, schlägt der Upload mit `HTTP 409` fehl und OrcaSlicer löscht beim nächsten Start alle lokalen Presets, die nicht von `get_setting_list2` aus der Cloud kommen.

---

## Install the presets

You can install these presets either manually into your OrcaSlicer user directory (recommended) or via the slicer import dialog.

### Option 1: Copy to your OrcaSlicer User Directory (Recommended)

1. Close OrcaSlicer.
2. Copy the folders ([`process/`](process/), [`filament/`](filament/), [`machine/`](machine/)) directly into your OrcaSlicer configuration folder:
   - **Windows:** `%APPDATA%\OrcaSlicer\user\default\`  
     *(e.g., `C:\Users\<Username>\AppData\Roaming\OrcaSlicer\user\default\`)*
   - **macOS:** `~/Library/Application Support/OrcaSlicer/user/default/`
   - **Linux:** `~/.config/OrcaSlicer/user/default/`
3. Restart OrcaSlicer. The profiles will appear in the **Print**, **Filament**, and **Printer** dropdown lists.

### Option 2: Import via OrcaSlicer UI

1. Open OrcaSlicer.
2. In the top menu, navigate to **File** → **Import** → **Import Configs...** (or press `Ctrl + I`).
3. Select the desired `.json` preset files from the cloned repository.

---

<sub>*Note: Process and filament presets in this repository were AI-assisted and benchmarked for the Snapmaker U1.*</sub>

