<p align="center">
  <img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/1world_dashboard_banner.png" alt="1World-Dashboard Banner" width="100%" />
</p>

<h1 align="center">1World-Dashboard <code>v1.2.0</code></h1>

<p align="center">
  <strong>Modular Land, Sea &amp; Air Vehicle Dashboard for build <code>1.0.2.1</code> (VISE / ViceHook)</strong>
</p>

<p align="center">
  <a href="https://github.com/1World-Studios/1World-Dashboard/releases">Releases</a> &middot;
  <a href="https://github.com/1World-Studios/1World-Dashboard/issues">Report a Bug / Request a Feature</a>
</p>

---

## Overview

**1World-Dashboard** is the full evolution and direct successor to `1World-SpeedHUD` - expanding it into a complete, fully modular vehicle instrument suite for build `1.0.2.1` with dedicated, authentic dashboards for **Land**, **Sea**, and **Air** vehicles.

If you only want the classic car speedometer experience from `1World-SpeedHUD`, you can recreate it in seconds by toggling off the extra modules or disabling Sea/Air profiles in the in-game menu. Each vehicle type has its own independent profile - so you can run one theme for cars, a completely different theme for boats, and another theme for aircraft - and every individual instrument cluster can be freely dragged, snapped to a fine square alignment grid, resized, hidden, or switched between **Analog** and **Digital** styles.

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

- **Primary Speed Cluster:** Full speedometer, RPM & redline, gear, fuel, engine health, conditional nitrous, and live throttle & brake/handbrake pressure gauges.
- **Dash Warnings:** Vector automotive ISO telltales for all 4 Headlight modes (Off, Low Beam Green, High Beam Blue, and Automatic Yellow matching the in-game controls), Parking Brake (`P`), Door Lock / Ajar, and TPMS Tire Pressure.
- **Speed Limit & Perf:** Live road speed limit sign with `KM/H` or `MPH` units (highlights when speeding), cumulative odometer (auto-saved per owned vehicle in `1World-Dashboard-Odometer.ini`; session-only for NPC cars), and automotive lateral G-load / slip.
- **Infotainment Bar:** Live in-game radio station names with smooth horizontal scrolling for longer station names (and clean `RADIO OFF` display), in-game clock, compass heading, and ambient temperature.
- **GPS Nav Bar:** Live distance-to-destination and turn-by-turn maneuver guidance (street turns, U-turns, keep left/right forks, highway exits, and merges), plus a clean `NO ROUTE` / `SET WAYPOINT` state. Replaces the native GPS bar above the minimap (disable the native bar in the game's **Settings -> UI**).

### 2. Sea Vehicles - Boats & Watercraft (5 Independent Modules)

<p align="center">
  <img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/3-5.png" alt="Sea Dashboard Preview 1" width="49%" />
  <img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/3-6.png" alt="Sea Dashboard Preview 2" width="49%" />
</p>

- **Marine Knot Log & Propulsion:** Authentic nautical speed log (`Knots` default), throttle & trim levers/gauges, and Fuel, Engine, and Hull integrity meters.
- **Marine Compass & Heel:** Rotating compass rose / heading tape with live boat heel (list) inclinometer.
- **Depth Sounder & Conditions:** Live scrolling seabed depth sonar contour graph with shallow-water alerts, swell height, and wind speed.
- **Helm Controls:** Live Anchor (`Anchored` / `Anchor`) and Engine (`On` / `Off`) marine helm switches.
- **Infotainment Bar:** Shared radio, clock, compass, and temperature.

### 3. Air Vehicles - Planes & Helicopters (6 Independent Modules)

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

## Four Unique Themes (Separate Per Vehicle Type)

1. **Default:** Minimal architectural monochrome (luxury car / yacht MFD / jet PFD).
2. **Coastline:** Smoked-glass Vice retro-digital with glowing cyan-to-magenta neon LEDs and 7-segment LCD readouts *(Land analog dial inspired by LiquidIce's Coastline Speedometer, included with permission)*.
3. **Street Scene:** Aggressive cyber-track racing / tactical hydro-racer / transparent collimated stealth-fighter HUD.
4. **Bauhaus GT:** Mid-century endurance motorsport / brass-era regatta chronometer / vintage warm-cream steam-gauge aviation 6-pack.

## Controls & Customization

- **Open Quick Menu:** Press `PageDown` anytime in-game (configurable via `QuickMenuKey=` in `1World-Dashboard.ini`; supports `F1`-`F12`, `Home`, `End`, `PageUp`, `PageDown`, `Pause`, `ScrollLock`, or `None`).
- **Quick Menu:** Use Arrow keys, Controller D-Pad / Stick, or Mouse to switch between Land, Sea, and Air profiles, pick each domain's Theme and Opacity, set Land units (`KM/H` or `MPH`), adjust Max Gauge Speed, choose Sea/Air units (authentic Knots/Feet or match Land), toggle All Clusters vs. Individual style switching, or cycle any individual module between Analog, Digital, and Hidden.
- **Edit Layout:** Click **Edit `<Domain>` Layout** to open the interactive `128x72` square alignment grid while keeping gameplay controls locked:

| Input | Action |
| :--- | :--- |
| **Left-Click & Drag** | Select and move any module (`Shift` / `G` Snap) |
| **Scroll Wheel** | Adjust active mode |
| `R` | **Scale** - Resize the selected module (`50%` - `220%`) |
| `O` | **Opacity** - Adjust domain background opacity |
| `S` | **Style** - Toggle Analog / Digital (selected or all) |
| `A` | **Link All / One** - Switch `S` between all clusters vs. single |
| `T` | **Theme** - Cycle the domain's theme globally |
| `H` | **Hide / Show** - Hide or restore the selected module |
| `V` | **Type** - Switch between Land, Sea, and Air |
| `G` | **Snap** - Toggle pixel-flush grid snapping |
| `F` | **Hidden** - Show/hide ghost outlines for hidden modules |
| `Tab` / `X` | Cycle selected module |
| `Esc` / `Enter` / `B` / **Right-Click** / **DONE** | Return to Quick Menu |

## Smart Auto-Hide & Performance

Automatically hides when riding as a passenger (e.g., taxis) so it only appears when you are driving or piloting, and automatically hides during pause menus, maps, loading screens, cutscenes, cinematic cameras, first-person view (optional toggle in Quick Menu), Phone, Weapon/Radio Wheel, Camera Menu, and Relationship/Switch Menu.

On **VISE `v0.9.8+` (`ABI 1.10`)**, rendering runs natively in-process inside VISE's DX12 overlay (zero external overlay windows, zero DWM/DirectFlip/Frame Gen stutter, and automatic HDR10/scRGB compositing), with automatic seamless fallback to DirectComposition/legacy on older VISE or ViceHook-only setups.

## Requirements & Compatibility

- **Target Build:** Build `1.0.2.1` on Windows x64
- **Plugin Host:** VISE / ViceHook (standard `.asi` plugin, no port-specific features required)
- **Tested On:** Confirmed working on `larp-more-better v0.8.1` (VISE + ViceHook). Other `1.0.2.1` ports/runtimes running VISE / ViceHook are expected to work, though they have not been directly tested.

## Installation

> [!IMPORTANT]
> **Upgrading from `1World-SpeedHUD`:** `1World-Dashboard` completely supersedes and replaces `1World-SpeedHUD`. Before installing, remove the old SpeedHUD files from your plugins folder so you do not run both HUDs at once:
> - `1World-SpeedHUD.asi`
> - `1World-SpeedHUD.ini` *(optional cleanup)*
> - `1World-SpeedHUD.log` *(optional cleanup)*

### Installing 1World-Dashboard
1. Open the `plugins` folder in the release archive and copy both files into your runtime's VISE / ViceHook plugins directory (typically `bin\plugins\` or alongside `ViceHook.dll`, depending on your setup):
   - `1World-Dashboard.asi`
   - `1World-Dashboard.ini`
2. Remove or disable any other speedometer mod so HUDs do not overlap.
3. Launch the game, get into any car, boat, or aircraft, and press `PageDown` to customize your dashboards (or hide any modules you do not want to use).

## Credits

- **LiquidIce** - *Coastline Speedometer*: Original inspiration and Coastline Land analog dial design (included with permission).
- See [`CREDITS.txt`](CREDITS.txt) for full acknowledgments.

## Changelog

### v1.2.0
- **Major Performance Rewrite - VISE In-Process DX12 Rendering:** On VISE `v0.9.8+` (`ABI 1.10`), `1World-Dashboard` now renders directly in-process via VISE's native DX12 live-canvas overlay instead of an external Windows overlay window. Eliminates DWM/DirectFlip demotion, Frame Generation / VRR frame drops and stutters, and gains automatic HDR10 / scRGB compositing (with seamless automatic fallback to DirectComposition/legacy on older VISE or ViceHook-only setups, or manual override via `InProcessOverlay=0` in `1World-Dashboard.ini`).
- **Built-In Update Notifier:** Performs a lightweight, non-blocking check on launch (silent if offline) and displays an update badge in the Quick Menu plus a brief one-time toast when entering a vehicle if a newer release is available. Toggleable via **Check for Updates** in the Quick Menu (`CheckUpdates=1/0`).
- **Input & Cursor Fallback:** Added redundant VISE keyboard hook support (`host->register_key`) and an automatic fallback software cursor if a runtime hides the OS pointer while the Quick Menu or Layout Editor is open.
- **Official Releases & Bug Reports:** [github.com/1World-Studios/1World-Dashboard](https://github.com/1World-Studios/1World-Dashboard) - please open an issue on the [Issues](https://github.com/1World-Studios/1World-Dashboard/issues) tab for any bug reports or feature requests.

### v1.1.0
- **New Land Module - GPS Nav Bar:** Added a dedicated, movable, scalable GPS Navigation module for Land vehicles with live distance-to-destination and turn-by-turn maneuver guidance (street turns, U-turns, motorway/ramp forks, exits, and merges) across all 4 themes (Analog & Digital). Designed to replace the native GPS bar above the minimap (disable in the game's **Settings -> UI**).
- **New Setting - Hide in First Person:** Added a toggle in the Quick Menu (`HideInFirstPerson=0/1`) to hide the dashboard automatically in first-person view.

### v1.0.2
- Fixed Quick Menu & Layout Editor becoming unresponsive (unable to navigate or close) on certain ViceHook/VISE/port setups by reading hardware Raw Input (`WM_INPUT`) directly for keyboard and mouse alongside `GetAsyncKeyState`, and removing strict `WindowFromPoint` hit-test rejections while the game is focused.
- Added optional `BlockGameInput=1/0` setting in `1World-Dashboard.ini` as an extra compatibility fallback for alternate ports.

### v1.0.1
- Added native game-engine analog throttle and brake input reading alongside XInput/keyboard so throttle and brake pressure gauges work with DualSense, DualShock, other non-XInput controllers, and custom keybinds across Land, Sea, and Air vehicles.

### v1.0.0 *(Supersedes `1World-SpeedHUD v1.2.0`)*
- Evolved `1World-SpeedHUD` into `1World-Dashboard`: a full modular Land, Sea, and Air vehicle instrument suite.
- Added dedicated Sea (5 modules) and Air (6 modules) instrument suites alongside expanded Land modules (Primary Speed Cluster, 4-Mode Headlights & Dash Warnings, Speed Limit w/ `KM/H`-`MPH` + Persistent Owned-Vehicle Odometer + G-Load, and Infotainment Bar with live scrolling in-game radio station names).
- Added independent per-vehicle-type profiles (separate Themes, Opacity, and layouts for Land, Sea, and Air) plus per-module Analog/Digital mixing and an All Clusters vs. Individual style toggle mode.
- Added 4 structurally unique themes across all 3 vehicle types: **Default**, **Coastline** (with LiquidIce's Land analog dial credited & included with permission), **Street Scene**, and **Bauhaus GT**.
- Upgraded the interactive `128x72` grid Layout Editor for multi-module click-to-select, drag-and-snap positioning, per-module scaling, hiding/showing, and live preview on foot across all vehicle types, alongside the updated `PageDown` Quick Settings Menu (including Max Gauge Speed, Land/Sea/Air units, and one-click per-domain reset).
