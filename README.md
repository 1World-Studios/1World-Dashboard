# 1World-Dashboard

A fully modular, multi-domain vehicle instrument suite for **GTA VI (`1.0.2.1`)** featuring dedicated, authentic dashboards for **Land**, **Sea**, and **Air** vehicles.

Every vehicle type has its own independent profile - run one theme for cars, a completely different theme for boats, and another for aircraft. Every individual instrument cluster can be freely dragged, snapped to an alignment grid, resized, hidden, or switched between **Analog** and **Digital** styles (individually or all at once).

*Prefer a classic minimal speedometer?* Strip it down in seconds by hiding extra modules or disabling Sea/Air profiles right in the in-game menu.

> [!IMPORTANT]
> **Known Issue - FPS Drops & Stutters:** Aware of FPS drops/stutters on some LMB + VISE / Frame Generation setups - an in-process DX12 rendering rewrite is the #1 priority for the next update. If you are experiencing this, please open an issue or share your GPU and Frame Gen setup.

## Official Downloads

- **GitHub Releases:** Download the latest release directly from the [Releases](../../releases) page.
- **gta6-mods.io:** [gta6-mods.io/mods/1world-dashboard](https://gta6-mods.io/mods/1world-dashboard)
- **gta6-mods.fr:** [gta6-mods.fr](INSERT_GTA6-MODS.FR_LINK_HERE)

## Three Dedicated Vehicle Dashboards

### Land Vehicles (5 Independent Modules)
- **Primary Speed Cluster:** Live speed (`KM/H` or `MPH`), RPM & redline, current gear, fuel, engine health, conditional nitrous meter (only shown when fitted), and real-time throttle & brake/handbrake pressure gauges.
- **Dash Warnings:** Vector automotive telltales for all 4 Headlight modes (Off, Low Beam Green, High Beam Blue, and Automatic Yellow - matching in-game controls), Parking Brake (`(P)`), Door Lock / Ajar, and TPMS Tire Pressure.
- **Speed Limit & Performance:** Live road speed limit sign with `KM/H` or `MPH` units (highlights when speeding), cumulative odometer (automatically saved per player-owned vehicle across restarts in `1World-Dashboard-Odometer.ini`; session-only for NPC cars), and lateral G-load / slip indicator.
- **Infotainment Bar:** Live GTA VI radio station names with smooth horizontal scrolling for longer names (plus a clean `RADIO OFF` display), in-game clock, compass heading, and ambient temperature.
- **GPS Nav Bar:** Live distance-to-destination (`KM/M` or `MI/FT` matching your Land units) and turn-by-turn upcoming maneuver directions - including street turns, U-turns, keep-left/keep-right forks, highway exits, and merges - with a clean `NO ROUTE` / `SET WAYPOINT` idle display when no waypoint is active. Designed as a full replacement for the native GPS navigation bar above the minimap (you can turn off the game's built-in GPS bar in GTA VI's **Settings -> UI**).

### Sea Vehicles - Boats & Watercraft (5 Independent Modules)
- **Marine Speed & Power:** Nautical knot log (`KTS` default, or match your Land units), throttle & trim gauges, RPM, and Fuel / Engine / Hull meters.
- **Compass & Heel:** Rotating marine compass rose / heading tape with a live boat heel (list) inclinometer.
- **Depth & Weather:** Live scrolling seabed depth sonar contour graph with shallow-water alerts, wave/swell height, and wind speed.
- **Helm Controls:** Live Anchor (`ANCHOR` / `ANCHORED`) and Engine (`ENG ON` / `ENG OFF`) marine helm switches.
- **Infotainment Bar:** Shared live radio, clock, compass, and ambient temperature.

### Air Vehicles - Planes & Helicopters (6 Independent Modules)
- **Airspeed & Power:** Aviation ASI dial with V-speed arcs (Analog) or vertical scrolling glass-cockpit / fighter HUD `KIAS` tape (Digital).
- **Artificial Horizon:** Live pitch & roll gyro sphere (Analog) or collimated pitch ladder (Digital).
- **Altimeter & VSI:** Dual-hand Altimeter + VSI dial (Analog) or scrolling `ASL` / radar `AGL` altitude tape with climb/sink scale and `PULL UP` warnings (Digital).
- **Heading Tape / HSI:** Round aviation HSI compass rose (Analog) or top scrolling heading tape with wind readout (Digital).
- **Aircraft Systems:** 3-Green Landing Gear (`L N R`) / Helicopter Rotor status, Fuel / Engine / Airframe readouts, and `STALL` / `PULL UP` master caution annunciators.
- **Infotainment Bar:** Shared live radio, clock, compass, and ambient temperature.

## Four Structurally Unique Themes

Every theme is configurable separately per vehicle type and features its own distinct geometry, instrumentation, and both **Analog** and **Digital** layouts across Land, Sea, and Air:

- **Default:** Clean architectural monochrome (minimal car cluster / yacht MFD / modern jet PFD).
- **Street Scene:** Aggressive cyber-track racing / tactical hydro-racer / transparent collimated stealth-fighter HUD.
- **Bauhaus GT:** Mid-century endurance motorsport / classic regatta chronometer / warm-cream vintage steam-gauge aviation 6-pack.
- **Coastline:** Smoked-glass Vice retro-digital with cyan-to-magenta neon rings and 7-segment LCD readouts.

## In-Game Quick Menu & Interactive Grid Layout Editor

- **Quick Menu Hotkey:** Press `PageDown` anytime in-game to open the Quick Settings Menu (rebindable via `QuickMenuKey=` in `1World-Dashboard.ini`; supports `F1`-`F12`, `Home`, `End`, `PageUp`, `PageDown`, `Pause`, `ScrollLock`, or `None`).
- **Full Input & Control Isolation:** Navigate with Keyboard, Controller, or Mouse - gameplay controls are automatically locked while the menu or editor is open so inputs never trigger in-game actions.
- **Live Configuration Options:** Adjust Theme, Opacity, Land Units (`KM/H` / `MPH`), Max Gauge Speed, Sea & Air Units (`KTS` / `FT` or Match Land), Style Toggle Mode (Individual vs. All Clusters), Hide in First Person, and Preview on Foot (session-only so you can build your Land, Sea, and Air layouts anywhere).

### Grid Layout Editor Controls (`128x72` Alignment Grid)

| Input | Action |
| :--- | :--- |
| **Left-Click & Drag** | Select and move any module with pixel-flush grid snapping |
| **Scroll Wheel (`R`)** | Adjust Scale (`50%`-`220%`) |
| **Scroll Wheel (`O`)** | Adjust Opacity |
| **Scroll Wheel (`S`)** | Toggle Analog / Digital Style |
| **Scroll Wheel (`T`)** | Cycle Theme |
| `A` | Switch `S` between Single Cluster vs. All Clusters |
| `H` | Hide / Show selected module |
| `F` | Show hidden module outlines |
| `V` | Switch Land / Sea / Air preview |
| `G` | Toggle Grid Snap |
| `Tab` | Cycle modules |
| `Esc` / `Enter` / `Right-Click` | Save and exit editor |

## Smart Auto-Hide & Performance

- **Driver & Pilot Only:** Only appears while you are actively driving or piloting (automatically hides when riding as a passenger, such as in taxis).
- **Context-Aware Auto-Hide:** Automatically hides during pause menus, maps, loading screens, cutscenes, cinematic cameras, phone, weapon/radio wheel, camera menu, and relationship/character switch menus.
- **Hide in First Person (Optional):** Toggleable directly in the Quick Menu (`HideInFirstPerson` in `1World-Dashboard.ini`) to automatically hide the dashboard whenever you switch to the first-person camera.
- **Hardware-Composited Overlay (`HardwareOverlay=1`):** Renders through Windows' hardware-accelerated DirectComposition + D3D11 overlay by default to stay compatible with DirectFlip and avoid FPS drops or stuttering alongside DLSS / FSR / XeSS / MVFG Frame Generation. All settings are saved automatically to `1World-Dashboard.ini`.

## Installation & Requirements

### Requirements
- **Target Build & Dependencies:** GTA VI Xbox Series build `1.0.2.1` on Windows x64 running VISE / ViceHook (standard `.asi` plugin - no port-specific features required).
- **Tested On:** Confirmed working on `larp-more-better v0.8.1` (VISE + ViceHook). Other GTA VI `1.0.2.1` runtimes using VISE / ViceHook are expected to work, though they have not been directly tested.

### Fresh Installation
1. Download and extract the latest release archive.
2. Open the `plugins` folder inside the archive and copy both files:
   - `1World-Dashboard.asi`
   - `1World-Dashboard.ini`
3. Paste both files into your runtime's VISE / ViceHook plugins directory (typically `bin/plugins/` or alongside `ViceHook.dll`, depending on your setup).
4. Disable or remove any other speedometer mod to prevent overlapping HUDs.
5. Launch the game, hop into any car, boat, or aircraft, and press `PageDown` to customize your dashboards (or hide any modules you don't want).

### Updating From an Earlier Version
- **Preserve Your Settings:** Do not delete or overwrite your existing `1World-Dashboard.ini` (or `1World-Dashboard-Odometer.ini`) when updating.
- **Drop-In Update:** Simply replace `1World-Dashboard.asi` in your VISE / ViceHook plugins directory with the new version - all of your saved layouts, preferences, keybinds, and vehicle odometers will carry over automatically.

## Key `.ini` Options (`1World-Dashboard.ini`)

| Option | Default | Description |
| :--- | :--- | :--- |
| `QuickMenuKey` | `PageDown` | Keybind to open the Quick Menu (`F1`-`F12`, `Home`, `End`, `PageUp`, `PageDown`, `Pause`, `ScrollLock`, or `None`) |
| `HardwareOverlay` | `1` | `1` = DirectComposition + D3D11 hardware overlay (recommended); `0` = legacy layered window fallback |
| `BlockGameInput` | `1` | Locks gameplay controls while the menu/editor is open (`0` if an alternate port conflicts with host input blocking) |
| `HideInFirstPerson` | Toggleable in Quick Menu | Automatically hides the dashboard when switching to the first-person camera |

## Troubleshooting

- **Menu Won't Respond to Mouse/Keyboard, or HUD Doesn't Appear (`HardwareOverlay`):**
  - On some setups (certain Windows/GPU configs, Exclusive Fullscreen, Wine/Proton, or when another overlay like RivaTuner / Discord / Special K intercepts window input), the hardware overlay can fail to display or block menu clicks/input.
  - **Fix:** Open `1World-Dashboard.ini`, change `HardwareOverlay=1` to `HardwareOverlay=0`, and make sure the game is running in **Borderless Windowed** mode. If an alternate port still conflicts with input blocking, try setting `BlockGameInput=0`.
- **Controller Navigation in the Quick Menu (DualSense / PlayStation Pads):**
  - Throttle and brake gauges work on all controllers (including DualSense and custom keyboard bindings), but Quick Menu controller navigation currently uses XInput (Xbox controllers). Use your Keyboard or Mouse to navigate the Quick Menu and Layout Editor on non-XInput pads.
- **`PageDown` Doesn't Open the Menu:**
  - On compact/60% keyboards or laptops where `PageDown` requires `Fn`, or if another tool binds `PageDown`, change `QuickMenuKey=` in `1World-Dashboard.ini` to another key (`F1`-`F12`, `Home`, `End`, `PageUp`, `Pause`, or `ScrollLock`).

## Planned Features

- **Upcoming Dedicated Dashboards (In Testing):** Currently working on dedicated dashboard layouts for **Helicopters** (separate from fixed-wing planes), **Motorcycles**, **Commercial Trucks / Semis & Tow Trucks**, and **Emergency Vehicles**. *None of these are confirmed yet and all are still actively being tested.*

## Feedback & Bug Reports

- Open an issue on the [Issues](../../issues) tab.
- Comment on [gta6-mods.io/mods/1world-dashboard](https://gta6-mods.io/mods/1world-dashboard).
- Reach out directly on Discord: `mechamaster` (display name: `ƛɲևɮìꕷ`).

## Credits

- **Coastline Theme:** Original inspiration and Coastline Land analog dial design by **LiquidIce** - [Coastline Speedometer](https://gta6-mods.fr/en/coastline-speedometer/), included with his permission and expanded with live throttle/brake pressure gauges, a custom-designed matching digital counterpart, and matching Land, Sea, and Air modules.
