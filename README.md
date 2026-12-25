<p align="center">
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/1world_dashboard_banner.png" alt="1World-Dashboard Banner" width="100%" />
</p>

<h1 align="center">1World-Dashboard <code>v1.4.0</code></h1>

<p align="center">
<strong>Modular Land, Sea &amp; Air Vehicle Dashboard + Native Immersion Suite &amp; Quick Pit-Stop GPS for build <code>1.0.2.1</code> (VISE / ViceHook)</strong>
</p>

<p align="center">
<a href="https://github.com/1World-Studios/1World-Dashboard/releases">Releases</a> &middot;
<a href="https://github.com/1World-Studios/1World-Dashboard/issues">Report a Bug / Request a Feature</a> &middot;
<a href="https://github.com/1World-Studios/1World-Dashboard/blob/main/CHANGELOG.md">Changelog</a> &middot;
<a href="https://github.com/1World-Studios/1World-Dashboard/blob/main/THIRD-PARTY-LICENSES.txt">Third-Party Licenses</a>
</p>

---

## Overview

**1World-Dashboard** is the full evolution and direct successor to `1World-SpeedHUD` — expanding it into a complete, fully modular vehicle instrument suite for build `1.0.2.1` with dedicated, authentic dashboards for **Land**, **Sea**, and **Air** vehicles, a built-in **Driving & Immersion QoL Suite**, and a live **Quick Pit-Stop Secondary GPS** popup.

If you only want the classic car speedometer experience from `1World-SpeedHUD`, you can recreate it in seconds by toggling off the extra modules or disabling Sea/Air profiles in the in-game menu. Each vehicle type has its own independent profile — and every individual instrument cluster can be freely dragged, snapped to a fine square alignment grid, resized, hidden, or independently customized with its own **Theme** and **Analog / Digital** style.

### Official Alternate Downloads & Bug Reports
- **Bug Reports & Feature Requests:** [GitHub Issues](https://github.com/1World-Studios/1World-Dashboard/issues)
- **Official Alternate Download Mirrors:** Aside from this repository, the only other official downloads for **1World-Dashboard** are on [gta6-mods.io](https://gta6-mods.io/mods/1world-dashboard) and [gta6-mods.fr](https://gta6-mods.fr/en/1world-dashboard).

---

## Three Dedicated Vehicle Dashboards

### 1. Land Vehicles (5 Independent Modules)

<p align="center">
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/7.png" alt="Land Dashboard Preview 1" width="49%" />
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/8.png" alt="Land Dashboard Preview 2" width="49%" />
</p>
<p align="center">
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/3.png" alt="Land Dashboard Preview 3" width="49%" />
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/4.png" alt="Land Dashboard Preview 4" width="49%" />
</p>

- **Primary Speed Cluster:** Full speedometer (`KM/H` or `MPH`), RPM & redline, gear, fuel, engine health, conditional nitrous, and live throttle & brake/handbrake pressure gauges (supports XInput, DualSense, DualShock, non-XInput controllers, and custom keybinds).
- **Dash Warnings:** Vector automotive ISO telltales for all 4 Headlight modes (Off, Low Beam Green, High Beam Blue, and Automatic Yellow matching the in-game controls), Parking Brake (`P`), Door Lock / Ajar, and TPMS Tire Pressure.
- **Speed Limit & Perf:** Live road speed limit sign with `KM/H` or `MPH` units (highlights when speeding), cumulative odometer (auto-saved per owned vehicle in `1World-Dashboard-Odometer.ini`; session-only for NPC cars), and automotive lateral G-load / slip.
- **Infotainment Bar:** Live in-game radio station names with smooth horizontal scrolling for longer station names (and clean `RADIO OFF` display), in-game clock, compass heading, and ambient temperature.
- **GPS Nav Bar:** Live distance-to-destination and turn-by-turn maneuver guidance (street turns, U-turns, keep left/right forks, highway exits, and merges), plus a clean `NO ROUTE` / `SET WAYPOINT` state and an accent `PIT STOP` badge when a Secondary Pit-Stop route is active. Replaces the native GPS bar above the minimap (disable the native bar in the game's **Settings -> UI**).

### 2. Sea Vehicles — Boats & Watercraft (5 Independent Modules)

<p align="center">
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/3-5.png" alt="Sea Dashboard Preview 1" width="49%" />
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/3-6.png" alt="Sea Dashboard Preview 2" width="49%" />
</p>

- **Marine Knot Log & Propulsion:** Authentic nautical speed log (`Knots` default, or match Land units), throttle & trim levers/gauges, and Fuel, Engine, and Hull integrity meters.
- **Marine Compass & Heel:** Rotating compass rose / heading tape with live boat heel (list) inclinometer.
- **Depth Sounder & Conditions:** Live scrolling seabed depth sonar contour graph with shallow-water alerts, swell height, and wind speed.
- **Helm Controls:** Live Anchor (`Anchored` / `Anchor`) and Engine (`On` / `Off`) marine helm switches.
- **Infotainment Bar:** Shared radio, clock, compass, and temperature.

### 3. Air Vehicles — Planes & Helicopters (6 Independent Modules)

<p align="center">
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/2-1.png" alt="Air Dashboard Preview 1" width="49%" />
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/2-2.png" alt="Air Dashboard Preview 2" width="49%" />
</p>

- **Airspeed Indicator (`KIAS`):** Round aviation ASI dial with V-speed arcs (Analog) or vertical scrolling glass-cockpit / fighter HUD `KIAS` tape (Digital).
- **Artificial Horizon (`ADI`):** Live pitch & roll gyro sphere (Analog) or glass-cockpit / CRT / transparent collimated fighter HUD pitch ladder (Digital).
- **Altimeter & VSI:** Dual-hand Altimeter + VSI dial (Analog) or vertical scrolling Altitude tape (`ASL` + Radar `AGL`) with VSI climb/sink scale and `PULL UP` alerts (Digital).
- **Heading Tape / HSI:** Round aviation HSI compass rose (Analog) or top scrolling heading tape with wind readout (Digital).
- **Master Caution & EICAS:** 3-Green Landing Gear (`L N R`) / Helicopter Rotor status, Fuel / Engine / Airframe percentages, and `PULL UP` / `STALL` master warning annunciators.
- **Infotainment Bar:** Shared radio, clock, compass, and temperature.

---

## Four Unique Themes (Mixable Per Vehicle Type or Per Individual Module)

Every theme has its own distinct geometry, instrumentation, and both **Analog** and **Digital** layouts across Land, Sea, and Air — and you can mix different themes on different clusters within the same dashboard:

1. **Default:** Minimal architectural monochrome (luxury car / yacht MFD / jet PFD).
2. **Coastline:** Smoked-glass Vice retro-digital with glowing cyan-to-magenta neon LEDs and 7-segment LCD readouts *(Land analog dial inspired by LiquidIce's Coastline Speedometer, included with permission)*.
3. **Street Scene:** Aggressive cyber-track racing / tactical hydro-racer / transparent collimated stealth-fighter HUD.
4. **Bauhaus GT:** Mid-century endurance motorsport / brass-era regatta chronometer / vintage warm-cream steam-gauge aviation 6-pack.

---

## Built-In Driving & Immersion Suite (`Immersion` Tab)

Six driving & immersion features running natively on the same script fiber with zero cross-mod conflicts *(all default to **Off** so any standalone mods never double-run — disable any overlapping standalone mod before enabling here)*:

- **Auto Indicators:** GPS-guided automatic turn signals at upcoming junctions, forks, and exits with live **Signal Warn Time** tuning.
- **Immersive Brake Lights:** Realistically holds brake lights illuminated while stopped at traffic lights or idling.
- **Radio Volume Control:** Smoothly adjust in-vehicle radio volume (hold `Q` + `Up`/`Down` on keyboard, hold `D-Pad Left` + `Y`/`B` on controller, or use the live menu slider) with a sleek volume bar positioned directly below the radio wheel.
- **On-Screen GPS Arrows:** Native glowing 3D race-style road chevrons and overhead turn arrows along your active GPS route.
- **Emergency Make Way:** Prompts NPC traffic to pull aside cleanly when driving emergency vehicles with active sirens.
- **Flash-to-Pass:** Tap `D-Pad Down` while driving to double-flash your high beams — cooperative traffic smoothly glides into an open paved right lane without stopping, sports/stubborn drivers and police react with distinct personalities, fast approaches (`> 72 km/h`) trigger passive mirror yields, and roadway pedestrians step clear *(strictly menu-safe so navigating the dashboard menu never flashes headlights)*.

---

## Quick Pit-Stop Secondary GPS Popup

- Press `PageUp` anytime in-game *(or rebind live to any keyboard key or optional 1–2 button controller combo inside **Menu -> System**)* to open the compact **Quick Pit-Stop** popup.
- Scans your live, story-aware map blips and one-click plots a pink **Secondary Pit-Stop route** (Slot 1, VISE `v0.9.8+`) to the **closest** active **Safehouse**, **Gun Shop / Pawn**, **Clothing Store**, **Gas Station**, **Garage / Auto**, **Barber**, **Tattoo Parlor**, or **Food & Stores** — **without erasing your Primary purple waypoint**.
- Displays a live `PIT STOP` badge on the Land GPS Nav Bar and automatically hands back to your Primary route on arrival (`< 28m`) or via **Clear Pit-Stop Route**.

---

## Controls, 4-Tab Quick Menu & Interactive Layout Editor

- **Open Quick Menu:** Press `PageDown` anytime in-game *(rebindable live to any keyboard key or optional 1–2 button controller combo inside **Menu -> System** — no `.ini` editing needed)*.
- **4-Tab Quick Menu:** Navigate with Keyboard, Mouse, or XInput / DualSense controllers (`Q` / `E`, `LB` / `RB`, or click top tabs; press `I` / `Y` or click `[i]` for plain-English Info cards):
  - **Profiles:** Master toggle, Land/Sea/Air selector, Edit Layout launcher, Opacity, Set All Styles / Themes, per-module Visibility / Style / Theme / Scale, and Reset Defaults.
  - **Display:** Land units (`KM/H` or `MPH`), Max Gauge Speed, Sea/Air units (Knots/Feet or Match Land), Preview on Foot, Hide in Cinematics / First Person, and Nitro visibility.
  - **Immersion:** Individual toggles and live tuning for all 6 built-in Driving & Immersion features.
  - **System:** Installed version, Update Checker toggle, one-click **Open GitHub Releases** & **Report a Bug (GitHub Issues)** buttons, live Keyboard & Controller Combo rebinding for both menus, Active Renderer readout, and compatibility switches.
- **Edit Layout:** Click **Edit `<Domain>` Layout** to open the interactive `128x72` square alignment grid while keeping gameplay controls locked:
  - **Left-Click & Drag:** Select and move any module (`Shift` / `G` Snap)
  - **Scroll Wheel:** Adjust active mode
  - `R` **Scale:** Resize the selected module (`50%`–`220%`)
  - `O` **Opacity:** Adjust domain background opacity
  - `S` **Style:** Toggle Analog / Digital (selected or all)
  - `T` **Theme:** Cycle Theme (selected module or all)
  - `A` **Link All / One:** Switch `S` or `T` between all clusters vs. single
  - `H` **Hide / Show:** Hide or restore the selected module
  - `V` **Type:** Switch between Land, Sea, and Air
  - `G` **Snap:** Toggle pixel-flush grid snapping
  - `F` **Hidden:** Show/hide ghost outlines for hidden modules
  - `Tab` / `X`: Cycle selected module
  - `Esc` / `Enter` / `B` / **Right-Click** / **DONE**: Return to Quick Menu

---

## Smart Auto-Hide, Performance & Updates

- **Context-Aware Auto-Hide:** Automatically hides when riding as a passenger (e.g., taxis) so it only appears when driving or piloting, and hides during pause menus, maps, loading screens, cutscenes, cinematic cameras, first-person view (optional toggle in `Display`), Phone, Weapon/Radio Wheel, Camera Menu, and Relationship/Switch Menu.
- **Native VISE In-Process DX12 Rendering:** On **VISE `v0.9.8+` (`ABI 1.10`)**, rendering runs natively in-process inside VISE's DX12 live-canvas overlay — zero external overlay windows, zero DWM / DirectFlip / Frame Generation / VRR stutter, and automatic **HDR10 PQ / scRGB** compositing. Falls back seamlessly to DirectComposition (`HardwareOverlay=1`) or legacy layered windows (`HardwareOverlay=0`) on older VISE or ViceHook-only setups.
- **Built-In Update Notifier:** Performs a lightweight, non-blocking check against `version.json` on launch (4-second timeout, silent when offline — zero startup or FPS impact) and displays a one-time in-game toast plus a clickable Quick Menu badge directing you to GitHub Releases. Toggleable via **Check for Updates** in the `System` tab.
- **Full Controller & Input Reliability:** Unified SDL3 + XInput support brings full menu navigation and custom controller combos to both **XInput** and **DualSense / DualShock** controllers alongside redundant VISE keyboard hooks, hardware Raw Input (`WM_INPUT`), and an automatic fallback software cursor.

---

## Installation & Requirements

### Requirements & Compatibility
- **Target Build:** Build `1.0.2.1` on Windows x64.
- **Plugin Host:** VISE / ViceHook (standard `.asi` plugin — no port-specific features required). **VISE `v0.9.8+` (`ABI 1.10`)** recommended for native in-process DX12 rendering and Secondary Quick Pit-Stop GPS routing.
- **Tested On:** Confirmed working on `larp-more-better v0.8.1` (VISE + ViceHook). Other `1.0.2.1` ports/runtimes running VISE / ViceHook are expected to work, though they have not been directly tested.

### Updating From an Earlier Version
- **Drop-In Update:** Replace `1World-Dashboard.asi` in your VISE / ViceHook plugins folder (typically `bin/plugins/`).
- **Preserve Your Settings:** Keep your existing `1World-Dashboard.ini` and `1World-Dashboard-Odometer.ini` — all saved layouts, preferences, keybinds, and owned-vehicle odometers carry over and upgrade automatically.
- **Optional Immersion Cleanup:** All 6 built-in Immersion features default to **Off**. Remove any standalone copies before enabling the integrated versions in **Menu -> Immersion**.

### Upgrading From `1World-SpeedHUD`
`1World-Dashboard` completely supersedes and replaces `1World-SpeedHUD`. Before installing, remove the old files from your plugins folder so both HUDs do not run at once:
- `1World-SpeedHUD.asi`
- `1World-SpeedHUD.ini` *(optional cleanup)*
- `1World-SpeedHUD.log` *(optional cleanup)*

### Fresh Installation
1. Download the latest release archive from [Releases](https://github.com/1World-Studios/1World-Dashboard/releases) and extract it.
2. Open the `plugins` folder inside the archive and copy both files:
   - `1World-Dashboard.asi`
   - `1World-Dashboard.ini`
3. Paste both files into your runtime's VISE / ViceHook plugins directory (typically `bin/plugins/` or alongside `ViceHook.dll`, depending on your setup).
4. Remove or disable any other speedometer mod so HUDs do not overlap.
5. Launch build `1.0.2.1`, get into any car, boat, or aircraft, and press `PageDown` to customize your dashboards (or `PageUp` for Quick Pit-Stop GPS).

---

## Troubleshooting

- **Rebinding Keys & Controller Combos:** Open **Menu -> System** to rebind both menu keyboard hotkeys or assign optional 1–2 button controller combos live in-game (no `.ini` editing required). If `PageDown` does not open the menu initially, you can also change `QuickMenuKey=` in `1World-Dashboard.ini`.
- **Overlay Rendering Fallback:** On VISE `v0.9.8+` (`ABI 1.10`), native in-process DX12 rendering is used automatically. Toggle **In-Game DX12 Mode** inside **Menu -> System** (or set `InProcessOverlay=0` in `1World-Dashboard.ini` to force external DirectComposition / legacy layered overlay).
- **Alternate Port Input Conflicts:** If an alternate runtime conflicts with host input blocking while the menu is open, toggle **Block Controls in Menu** off inside **Menu -> System** (or set `BlockGameInput=0` in `1World-Dashboard.ini`).
- **Controller Support:** Both **XInput** and **DualSense / DualShock** controllers support full live telemetry, menu navigation, and custom controller combos via SDL3 + XInput.

---

## Planned Features

- **Upcoming Dedicated Dashboards (In Testing):** Currently working on dedicated dashboard layouts for **Helicopters** (separate from fixed-wing planes), **Motorcycles**, **Commercial Trucks / Semis & Tow Trucks**, **Emergency Vehicles**, Petrol vs. EV car sub-profiles, and optional auto-theme switching by vehicle class / owned vehicle. *None of these are confirmed yet and all are still actively being tested.*

---

## Credits & Third-Party Licenses

- **LiquidIce** — [Coastline Speedometer](https://gta6-mods.fr/en/coastline-speedometer/): Original inspiration and Coastline Land analog dial design (included with permission).
- **LoronsoDev & SpurgtFuglen** *(MIT License)* — Auto Indicators, Immersive Brake Lights, and Radio Volume Control.
- **nilszh** *(MIT License)* — Emergency Make Way.
- See [`CREDITS.txt`](CREDITS.txt) and [`THIRD-PARTY-LICENSES.txt`](THIRD-PARTY-LICENSES.txt) for full acknowledgments and third-party MIT license notices.
