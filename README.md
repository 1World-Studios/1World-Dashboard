<p align="center">
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/1world_dashboard_v2_banner.jpg" alt="1World-Dashboard v2 Banner" width="100%" />
</p>

<h1 align="center">1World-Dashboard <code>v2.2.0</code></h1>

<p align="center">
<strong>7 Dedicated Vehicle Dashboards (Land Petrol/EV, Sea, Planes, Helicopters, Motorcycles, Commercial &amp; Emergency) + Native Immersion Suite &amp; Quick Pit-Stop GPS for build <code>1.0.2.1</code> (VISE / ViceHook)</strong>
</p>

<p align="center">
<a href="https://github.com/1World-Studios/1World-Dashboard/releases">Releases</a> &middot;
<a href="https://github.com/1World-Studios/1World-Dashboard/issues">Report a Bug / Request a Feature</a> &middot;
<a href="https://github.com/1World-Studios/1World-Dashboard/blob/main/CHANGELOG.md">Changelog</a> &middot;
<a href="https://github.com/1World-Studios/1World-Dashboard/blob/main/THIRD-PARTY-LICENSES.txt">Third-Party Licenses</a>
</p>

---

## Overview

**1World-Dashboard** is a complete, modular multi-domain vehicle instrument suite and driving QoL toolkit for build `1.0.2.1` (Windows x64, VISE / ViceHook) — evolving `1World-SpeedHUD` into **7 purpose-built vehicle cockpits** plus a **Petrol vs. EV split**, a native **Driving & Immersion QoL Suite** (including a zero-keybind **Code 2 / Code 3 Siren Controller** and differentiated **Emergency Make Way**), and a live **Quick Pit-Stop Secondary GPS** popup.

Prefer a classic, minimal car speedometer? Strip it down in seconds by hiding extra modules or disabling profiles right inside the in-game menu. Every one of the 7 vehicle domains has its own independent profile — with optional **Vehicle Class Presets (`v2.1.0`)** covering all **17 vehicle classes** (`Super`, `Sports`, `Sports Classics`, `Muscle`, `Coupes`, `Sedans`, `Compacts`, `SUVs`, `Off-Road`, `Vans`, `Utility`, `Motorcycles`, `Commercial`, `Emergency`, `Sea`, `Planes`, and `Helicopters`), plus an always-available **`My Garage` (`v2.2.0`)** tab for bespoke per-owned-vehicle dashboard overrides while keeping your classic setup safely preserved. Every individual module can be freely dragged, snapped to a fine `128x72` square alignment grid, resized (`50%`–`220%`), hidden, opacity-tuned (`20%`–`100%`), or independently customized with its own **Theme** and **Analog / Digital** style.

### Official Alternate Downloads & Bug Reports
- **Bug Reports & Feature Requests:** [GitHub Issues](https://github.com/1World-Studios/1World-Dashboard/issues)
- **Official Alternate Download Mirror:** Aside from this repository, the only other official download for **1World-Dashboard** is on [gta6-mods.io](https://gta6-mods.io/mods/1world-dashboard).

---

## Seven Dedicated Vehicle Dashboards (+ EV Split)

<p align="center">
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/v2_preview_1_road_ev.png" alt="1World-Dashboard v2.0.0 New Road Cockpits and EV Split" width="100%" />
</p>
<p align="center">
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/v2_preview_2_air_heli_sea.png" alt="1World-Dashboard v2.0.0 Helicopters, Planes and Sea Overhaul" width="100%" />
</p>
<p align="center">
<em>Note: These previews show just a small sample of the new and overhauled cockpits — <strong>every single vehicle dashboard in-game includes both Analog and Digital versions across all 4 themes</strong> (<code>Default</code>, <code>Coastline</code>, <code>Street Scene</code>, and <code>Bauhaus GT</code>), and themes/styles can be mixed freely per individual module.</em>
</p>

### 1. Land Vehicles — Petrol & Dedicated EV Split (5 Independent Modules)

<p align="center">
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/Gas-Digital-v2.jpg" alt="Land Petrol Digital Dashboard" width="49%" />
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/Gas-Analog-v2.jpg" alt="Land Petrol Analog Dashboard" width="49%" />
</p>
<p align="center">
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/EV-Digital-v2.jpg" alt="Land EV Digital Dashboard" width="49%" />
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/EV-Analog-v2.jpg" alt="Land EV Analog Dashboard" width="49%" />
</p>

- **Primary Speed Cluster (Petrol & Dedicated EV):**
  - **Petrol:** Full speedometer (`KM/H` or `MPH`), RPM & redline, gear, fuel, engine health, conditional nitrous, and live throttle & brake/handbrake pressure gauges (supports XInput, DualSense, DualShock, non-XInput controllers, and custom keybinds).
  - **Electric Vehicles (`v2.0.0`):** Automatically swaps to a dedicated **EV Primary Cluster** across all 4 themes (Analog & Digital) featuring a live **bidirectional Power / Regen `kW` gauge**, **`P / R / N / D` drive selector**, **Battery `%` SOC**, and **`EV READY` / regen charge feedback** (configurable via **EV Cluster Mode** in **Menu -> Display**).
- **Dash Warnings:** Vector automotive ISO telltales for all 4 Headlight modes (Off, Low Beam Green, High Beam Blue, and Automatic Yellow matching the in-game controls), Parking Brake (`P`), Door Lock / Ajar, and TPMS Tire Pressure.
- **Speed Limit & Perf:** Live road speed limit sign with `KM/H` or `MPH` units (highlights when speeding), cumulative odometer (auto-saved per owned vehicle in `1World-Dashboard-Odometer.ini`; session-only for NPC cars), and automotive lateral G-load / slip.
- **Infotainment Bar:** Live in-game radio station names with smooth horizontal scrolling (and clean `RADIO OFF` display), in-game clock, compass heading, and ambient temperature.
- **GPS Nav Bar:** Live distance-to-destination and turn-by-turn maneuver guidance (street turns, U-turns, keep left/right forks, highway exits, and merges), plus a clean `NO ROUTE` / `SET WAYPOINT` state and an accent yellow `PIT STOP` badge when a Secondary Pit-Stop route is active. Replaces the native GPS bar above the minimap (disable the native bar in the game's **Settings -> UI**).

### 2. Sea Vehicles — Boats & Watercraft (5 Independent Modules)

<p align="center">
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/Boat-Digital-v2.jpg" alt="Sea Digital Dashboard" width="49%" />
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/Boat-Analog-v2.jpg" alt="Sea Analog Dashboard" width="49%" />
</p>

- **Marine Knot Log & Propulsion:** Authentic nautical speed log (`Knots` default, or match Land units), RPM, throttle & trim gauges, and Fuel, Engine, and Hull integrity meters.
- **Marine Compass & Heel:** Rotating compass rose / heading tape with live boat heel (list) inclinometer.
- **Depth Sounder & Conditions:** Live scrolling seabed depth sonar contour / fathometer with shallow-water alerts, swell height, and wind speed.
- **Helm Controls:** Live Anchor (`Anchored` / `Anchor`) and Engine (`On` / `Off`) marine helm switches.
- **Infotainment Bar:** Shared radio, clock, compass, and temperature.

### 3. Planes — Fixed-Wing Aircraft (6 Independent Modules)

<p align="center">
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/Plane-Digital-v2.jpg" alt="Plane Digital Dashboard" width="49%" />
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/Plane-Analog-v2.jpg" alt="Plane Analog Dashboard" width="49%" />
</p>

- **Airspeed Indicator (`KIAS`):** Aviation ASI dial with V-speed arcs (Analog) or vertical scrolling glass-cockpit / transparent collimated fighter HUD `KIAS` tape (Digital).
- **Artificial Horizon (`ADI`):** Live pitch & roll gyro horizon (Analog) or glass-cockpit / synthwave CRT / transparent collimated fighter HUD pitch ladder (Digital).
- **Altimeter & VSI:** Dual-hand Altimeter + VSI dial (Analog) or vertical scrolling Altitude tape (`ASL` + Radar `AGL`) with VSI climb/sink scale and `PULL UP` alerts (Digital).
- **Heading Tape / HSI:** Aviation HSI compass rose (Analog) or top scrolling heading tape with wind readout (Digital).
- **Master Caution & EICAS:** 3-Green Landing Gear (`L N R`), Fuel / Engine / Airframe health meters, and `PULL UP` / `STALL` / `LOW FUEL` master warning annunciators.
- **Infotainment Bar:** Shared radio, clock, compass, and temperature.

### 4. Helicopters — Dedicated Rotorcraft Cockpit (6 Independent Modules — *New in `v2.0.0`*)

<p align="center">
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/Heli-Digital-v2.jpg" alt="Helicopter Digital Dashboard" width="49%" />
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/Heli-Analog-v2.jpg" alt="Helicopter Analog Dashboard" width="49%" />
</p>

- **Rotor & Torque Cluster:** Dedicated rotorcraft instrumentation displaying live **Main Rotor `NR%`**, **Torque `%`**, **Collective `%`**, and **`KIAS`** across all 4 themes (Analog & Digital).
- **2D Hover & Drift Vector Scope:** Real-time forward/lateral horizontal drift scope (`FWD` / `LAT` velocity vector + Radar `AGL`), featuring a true transparent collimated gunship hover HUD in Street Scene Digital and a 3D synthwave perspective drift grid in Coastline Digital.
- **Radar `AGL` / `ASL` Altimeter & VSI:** Aviation altimeter and vertical speed indicator tailored for low-altitude rotorcraft ops.
- **Heading & Wind:** Aviation HSI compass rose or scrolling heading tape with live wind speed.
- **Rotorcraft Caution Panel:** Dedicated `LOW NR`, `LOW ALT`, `ENG`, and `TRQ` master cautions paired with **Fuel**, **Main Rotor**, and **Tail Rotor** health meters.
- **Infotainment Bar:** Shared radio, clock, compass, and temperature.

### 5. Motorcycles — Dedicated Rider Cockpit (6 Independent Modules — *New in `v2.0.0`*)

<p align="center">
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/Moto-Digital-v2.jpg" alt="Motorcycle Digital Dashboard" width="49%" />
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/Moto-Analog-v2.jpg" alt="Motorcycle Analog Dashboard" width="49%" />
</p>

- **Moto Speed & 14k Shift Cluster:** High-revving **14,000 RPM** superbike tachometer with shift lights, speed, gear, throttle/brake pressure, fuel, and engine health.
- **Lean Angle & Wheelie Module:** Live tilting bike silhouette and roll inclinometer (`L`/`R` lean degrees + session peak lean + lateral G-load) paired with live **Wheelie / Stoppie** pitch readout.
- **Rider Warnings:** Compact motorcycle-specific telltale strip for Headlights, **Front & Rear Tire** pressure/burst status, Engine, and Low Fuel (zero car door or handbrake clutter).
- **Speed Limit & Odo, GPS Nav Bar & Infotainment Bar:** Shared road-legal navigation and trip suite.

### 6. Commercial — Heavy Rigs, Semis & Tow Trucks (6 Independent Modules — *New in `v2.0.0`*)

<p align="center">
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/Commercial-Digital-v2.jpg" alt="Commercial Digital Dashboard" width="49%" />
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/Commercial-Analog-v2.jpg" alt="Commercial Analog Dashboard" width="49%" />
</p>

- **Diesel Speed, Low-RPM Tach & Air-Brake Cluster:** Authentic **`0–3,000 RPM`** heavy diesel tachometer with green eco-torque band, live **Air-Brake `PSI`** pressure gauge, speed, gear, fuel, and engine health.
- **Trailer / Tow Hitch & Road Grade `%`:** Live tilting semi-rig / tow-truck silhouette showing real-time **Road Grade `%`** uphill/downhill slope plus live **Trailer / Tow Hitch Locked** status.
- **Heavy Rig Warnings:** Dedicated `TRAILER`, `P-BRK`, `LIGHTS`, `ENG`, `FUEL`, and `TYRE` annunciator strip.
- **Speed Limit & Odo, GPS Nav Bar & Infotainment Bar:** Shared highway navigation and trip suite.

### 7. Emergency — Police, EMS & Fire Pursuit Cockpit (6 Independent Modules — *New in `v2.0.0`*)

<p align="center">
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/Emergency-Digital-v2.jpg" alt="Emergency Digital Dashboard" width="49%" />
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/Emergency-Analog-v2.jpg" alt="Emergency Analog Dashboard" width="49%" />
</p>

- **Pursuit Speed, RPM & Peak Capture Cluster:** High-contrast pursuit speedometer & tach with live **Peak Pursuit Speed Capture**, gear, fuel, engine health, and active Code-2/Code-3 pursuit lighting accents.
- **Siren Code 2 / Code 3 & Make Way Module:** Live **`STANDBY` / `CODE 2` (Lights Only) / `CODE 3` (Lights + Siren)** status readout, animated dual-zone red/blue lightbar strobe, live **Make Way Yielding Vehicle Counter**, and 3-lane highway parting indicator.
- **Patrol Warnings:** Dedicated `SIREN`, `CODE 2/3`, `LIGHTS`, `BRAKE`, `ENG`, and `FUEL` annunciator strip.
- **Speed Limit & Odo, GPS Nav Bar & Infotainment Bar:** Shared pursuit navigation and trip suite.

---

## Four Structurally Unique Themes (Mixable Per Domain or Per Individual Module)

In `v2.0.0`, every theme has its own **genuinely distinct geometry, silhouette, data placement, and separate Analog & Digital layouts** across all 7 vehicle domains — never "the same box in 4 colors" — with full `20%`–`100%` translucent glass opacity scaling:

1. **Default:** Minimal architectural monochrome — unboxed floating matte-obsidian circular dials with continuous smooth sweep arcs & thin crescent wings (Analog), and sharp hairline-divided dark-glass cards with smooth bars (Digital).
2. **Coastline:** Smoked-glass Vice synthwave — unboxed dual-concentric neon rings with skewed 7-segment LCD numerals, orbiting side-ear arc wings & corner mini-cards (Analog), and heavy-radius `r=18` smoked-glass pills with recessed square-LED strips & glowing liquid tubes (Digital) *(Land analog dial inspired by LiquidIce's Coastline Speedometer, included with permission)*.
3. **Street Scene:** Cyber-track motorsport & tactical avionics — unboxed steel-navy hubs topped by 6-sided chamfered LED crowns & hollow-center Racing Orange needles (Analog), beveled `TechBracket` chamfered-octagon inner bays (Digital), and true transparent collimated HUDs for Planes & Helicopters.
4. **Bauhaus GT:** Dark charcoal-slate endurance racing precision — open asymmetric interlocking dark-slate dials joined by bold `3px` Warm Cream contours, floating 90° quarter-fan sub-gauges & ruler bars (Analog), and dark-slate cards with kinked 3-level rising endurance ribbons, `4px` cream L-brackets, inverted solid Warm Cream / Signal Red status blocks & 15°-slanted strips (Digital).

---

## Vehicle Class Presets (`v2.1.0`)

Want your Supercars to rock a sleek digital `Street Scene` setup, your Muscle cars and Classics to run analog `Bauhaus GT`, and your Motorcycles, Boats, or Helicopters to each keep their own custom layout? Enable **Vehicle Class Presets** (suggested by **Tencer386**) right inside the Quick Menu:

- **All 17 Vehicle Classes Covered:** Configure an independent theme, Analog/Digital style, opacity, module visibility, scale, and layout for **`Super`**, **`Sports`**, **`Sports Classics`**, **`Muscle`**, **`Coupes`**, **`Sedans`**, **`Compacts`**, **`SUVs`**, **`Off-Road`**, **`Vans`**, **`Utility`**, **`Motorcycles`**, **`Commercial`**, **`Emergency`**, **`Sea`**, **`Planes`**, and **`Helicopters`** (Electric Vehicles automatically share their car's class preset while rendering the dedicated EV cluster).
- **Off by Default & Clean `Profiles <-> Presets` Swap:** Fresh installs and upgrades stay in classic **`Profiles`** mode (`ClassPresetsEnabled=0`) so nothing changes unexpectedly. Clicking **`Land Class Presets -> Enable Mode >`** inside `Profiles` opens an explanation & confirmation prompt (with a **Do not show this again** checkbox). Once confirmed, the `Profiles` tab seamlessly turns into **`Presets`**.
- **Live Vehicle Detection & Inline Controls:** Displays your **Master HUD (`ON/OFF`)** toggle and one-click **Disable** switch at the top, followed by a live **`CURRENT VEHICLE`** strip (with a **`LIVE`** badge highlighting the exact class you are currently sitting in) and a scrollable 17-class list where every row has inline **`On/Off`**, **`Edit`**, and **`Reset`** controls.
- **Drag-and-Drop Grid Editing (Zero Menu Bloat):** To keep the menu clean without dozens of nested sub-menus, Presets mode edits directly in the interactive `128x72` Layout Editor — with the control bar always pinned at the top of the screen and a **`CURRENTLY EDITING: <CLASS> PRESET`** badge right underneath.
- **100% Reversible & Non-Destructive:** All class presets save to their own separate `1World-Dashboard-Presets.ini` file while your original classic setup stays untouched in `1World-Dashboard.ini`. Toggling Class Presets back **Off** immediately restores the classic `Profiles` tab and your old layout, and turning it back **On** brings your saved class presets right back.

---

## `My Garage` — Per-Owned-Vehicle Presets (*New in `v2.2.0`*)

Want a hero car you own to have its own completely bespoke cockpit — without changing how every other car of the same class or NPC traffic cars look? Open the always-available **`My Garage`** tab right inside the Quick Menu:

- **Automatic Owned & Garaged Vehicle Discovery:** Automatically lists every vehicle owned or stored in garages across all playable characters — displaying each vehicle's proper model title (all 327 build `1.0.2.1` models), license plate, vehicle class / EV tag, `Active` / `Garaged` status, and a **`LIVE`** badge when you are seated in it.
- **Duplicate Ownership Numbering:** Own more than one of the same model? The first keeps its clean name (`Sultan`), while additional copies are numbered automatically (`2 Sultan`, `3 Sultan`, etc.) alongside their plates, and every car is tracked independently by its unique persistent ID.
- **Pure Inheritance — Zero Master Toggle Needed:** Every owned vehicle automatically inherits your active Profile or Class Preset (`Default (...)`) until you click **`Edit`**. Clicking **`Edit`** clones a starting copy from its current Profile/Preset and opens the top-pinned `128x72` Layout Editor (`CURRENTLY EDITING: <VEHICLE> [<PLATE>] (MY GARAGE)`). Scrolling through `My Garage` previews each vehicle's resolved HUD live on screen.
- **One-Click Reset & Smart Auto-Cleanup:** Click **`Reset`** (or press `Del` / `X`) anytime to delete a car's custom override from `1World-Dashboard-Garage.ini` and immediately return it to Profile/Class inheritance. Newly acquired cars appear automatically, NPC traffic cars of the same model never trigger your personal overrides, and vehicles you sell or lose mid-session are auto-cleaned cleanly (multi-save safe).

---

## Built-In Driving & Immersion Suite (`Immersion` Tab)

Six driving & immersion features running natively on the same script fiber with zero cross-mod conflicts *(all default to **Off** so any standalone mods never double-run — disable any overlapping standalone mod before enabling here)*, plus built-in **Zero-Keybind Code 2 / Code 3 Siren Control** in emergency vehicles:

- **Zero-Keybind Code 2 / Code 3 Siren Control (Emergency Vehicles):** Uses your existing horn button (`LS` stick click / `E`) — **Single Tap** toggles `OFF <-> CODE 3`, **Double-Tap** switches to **Code 2** (active physical lightbar with silent siren), **Hold in Code 2** triggers a momentary Code 3 siren burst while held, and **Hold in `OFF`** keeps the vanilla horn untouched.
- **Emergency Make Way (Differentiated Code 2 vs. Code 3):** In **Code 2** (lights only), same-lane NPCs ahead smoothly glide into an open paved lane; in **Code 3** (active siren or momentary burst), traffic performs full multi-lane parting, oncoming yields, and cross-traffic intersection halts.
- **Auto Indicators:** GPS-guided automatic turn signals at upcoming junctions, forks, and exits with live **Signal Warn Time** tuning.
- **Immersive Brake Lights:** Realistically holds brake lights illuminated while stopped at traffic lights or idling.
- **Radio Volume Control:** Smoothly adjust in-vehicle radio volume (hold your **Radio Volume Key** [default `Q`, live-rebindable to any key or `None` in **Menu -> Immersion**] + `Up`/`Down` on keyboard, hold `D-Pad Left` + `Y`/`B` on controller, or use the live menu slider) with a sleek volume bar positioned directly below the radio wheel.
- **On-Screen GPS Arrows:** Native glowing 3D race-style road chevrons along your active GPS route.
- **Flash-to-Pass:** Tap `D-Pad Down` while driving to double-flash your high beams — cooperative traffic smoothly glides into an open paved right lane without stopping, sports/stubborn drivers and police react with distinct personalities, fast approaches (`> 72 km/h`) trigger passive mirror yields, and roadway pedestrians step clear *(strictly menu-safe so navigating the dashboard menu never flashes headlights)*.

---

## Quick Pit-Stop Secondary GPS Popup

- Press `PageUp` anytime in-game *(or rebind live to any keyboard key or optional 1–2 button controller combo inside **Menu -> System**)* to open the compact **Quick Pit-Stop** popup.
- Scans your live, story-aware map blips and one-click plots a yellow **Secondary Pit-Stop route** (Slot 1, VISE `v0.9.8+`) to the **closest** active **Safehouse**, **Gun Shop / Pawn**, **Clothing Store**, **Gas Station**, **Garage / Auto**, **Barber**, **Tattoo Parlor**, or **Food & Stores** — **without erasing your Primary waypoint**.
- Displays a live yellow `PIT STOP` badge on the GPS Nav Bar and automatically hands back to your Primary route on arrival (`< 28m`) or via **Clear Pit-Stop Route**.

---

## Controls, 5-Tab Quick Menu & Interactive Layout Editor

- **Open Quick Menu:** Press `PageDown` anytime in-game *(rebindable live to any keyboard key or optional 1–2 button controller combo inside **Menu -> System** — no `.ini` editing needed)*.
- **5-Tab Quick Menu:** Navigate with Keyboard, Mouse, or XInput / DualSense controllers (`Q` / `E`, `LB` / `RB`, or click top tabs; press `I` / `Y` or click `[i]` for plain-English Info cards):
  - **Profiles / Presets:**
    - **Classic `Profiles` Mode (Default):** Master toggle, 7-domain Vehicle Profile selector (**Land**, **Sea**, **Planes**, **Helicopters**, **Motorcycles**, **Commercial**, **Emergency**), **Land Class Presets** mode switcher, Edit Layout launcher, Opacity (`20%`–`100%`), Set All Styles / Themes, per-module Visibility / Style / Theme / Scale, and Reset Defaults.
    - **Optional `Presets` Mode (`v2.1.0` — Clean `Profiles <-> Presets` Swap):** Enabling **Land Class Presets** replaces `Profiles` with a unified **`Presets`** tab (keeping Master HUD On/Off and Disable at the top, a live `CURRENT VEHICLE` banner, and a scrollable list covering all **17 vehicle classes**: `Super`, `Sports`, `Sports Classics`, `Muscle`, `Coupes`, `Sedans`, `Compacts`, `SUVs`, `Off-Road`, `Vans`, `Utility`, `Motorcycles`, `Commercial`, `Emergency`, `Sea`, `Planes`, and `Helicopters`, each with inline `On/Off`, `Edit`, and `Reset`). To avoid menu bloat, Presets mode edits directly via the drag-and-drop grid editor (with a top-pinned `CURRENTLY EDITING: <CLASS> PRESET` pill), stores presets separately in `1World-Dashboard-Presets.ini`, and instantly restores your original classic layout anytime you toggle it back Off. EVs share their car's class preset automatically.
  - **My Garage (`v2.2.0` — Always Available):** Lists all owned and garaged vehicles across playable characters with live model names, plates, `LIVE` badge, and inline `Edit` / `Reset` buttons. Every owned vehicle inherits your active Profile or Class Preset until customized in the drag-and-drop grid (stored cleanly in `1World-Dashboard-Garage.ini` and auto-cleaned if sold).
  - **Display:** Land units (`KM/H` or `MPH`), Max Gauge Speed, Sea/Air units (Knots/Feet or Match Land), **EV Cluster Mode** (`Auto` / `Off` / `Always (Preview)`), Preview on Foot, Hide in Cinematics / First Person, and Nitro visibility.
  - **Immersion:** Individual toggles and live tuning for all 6 built-in Driving & Immersion features.
  - **System:** Installed version, Update Checker toggle, one-click **Open GitHub Releases** & **Report a Bug (GitHub Issues)** buttons, live Keyboard & Controller Combo rebinding for both menus, Active Renderer readout, and compatibility switches.
- **Edit Layout:** Click **Edit `<Domain>` Layout** to open the interactive `128x72` square alignment grid while keeping gameplay controls locked:
  - **Left-Click & Drag:** Select and move any module (`Shift` / `G` Snap)
  - **Scroll Wheel:** Adjust active mode
  - `R` **Scale:** Resize the selected module (`50%`–`220%`)
  - `O` **Opacity:** Adjust domain background opacity (`20%`–`100%`)
  - `S` **Style:** Toggle Analog / Digital (selected or all)
  - `T` **Theme:** Cycle Theme (selected module or all)
  - `A` **Link All / One:** Switch `S` or `T` between all clusters vs. single
  - `H` **Hide / Show:** Hide or restore the selected module
  - `V` **Domain:** Cycle across all 7 vehicle domains
  - `G` **Snap:** Toggle pixel-flush grid snapping
  - `F` **Hidden:** Show/hide ghost outlines for hidden modules
  - `Tab` / `X`: Cycle selected module
  - `Esc` / `Enter` / `B` / **Right-Click** / **DONE**: Return to Quick Menu

---

## Smart Auto-Hide, Performance & Updates

- **Context-Aware Auto-Hide:** Automatically hides when riding as a passenger (e.g., taxis) so it only appears when driving or piloting, and hides during pause menus, maps, loading screens, cutscenes, cinematic cameras, first-person view (optional toggle in `Display`), Phone, Weapon/Radio Wheel, Camera Menu, and Relationship/Switch Menu.
- **Native VISE In-Process DX12 Rendering:** On **VISE `v0.9.8+` (`ABI 1.10`)**, rendering runs natively in-process inside VISE's DX12 live-canvas overlay — zero external overlay windows, zero DWM / DirectFlip / Frame Generation / VRR stutter, and automatic **HDR10 PQ / scRGB** compositing. Falls back seamlessly to DirectComposition (`HardwareOverlay=1`) or legacy layered windows (`HardwareOverlay=0`) on older VISE or ViceHook-only setups.
- **Built-In Update Notifier:** Performs a lightweight, non-blocking check against `version.json` on launch (4-second timeout, silent when offline — zero startup or FPS impact) and displays a one-time in-game toast plus a clickable Quick Menu badge directing you to GitHub Releases. Toggleable via **Check for Updates** in the `System` tab.
- **Full Controller & Input Reliability:** Unified SDL3 + XInput support brings full menu navigation and custom controller combos to both **XInput** and **DualSense / DualShock** controllers alongside redundant VISE keyboard hooks, hardware Raw Input (`WM_INPUT`, safely restoring other mods' registrations on menu close), and an automatic fallback software cursor.

---

## Installation & Requirements

### Requirements & Compatibility
- **Target Build:** Build `1.0.2.1` on Windows x64.
- **Plugin Host:** VISE / ViceHook (standard `.asi` plugin — no port-specific features required). **VISE `v0.9.8+` (`ABI 1.10`)** recommended for native in-process DX12 rendering and Secondary Quick Pit-Stop GPS routing.
- **Tested On:** Confirmed working on `larp-more-better v0.9.1` native runtime + `VISE v1.1.0` (as well as `v0.8.1` hosted + `VISE v0.9.8+`). Other `1.0.2.1` ports/runtimes running VISE / ViceHook are expected to work, though they have not been directly tested.

### Updating From an Earlier Version
- **Drop-In Update:** Replace `1World-Dashboard.asi` in your VISE / ViceHook plugins folder (`plugins/` on native `0.9.x` installs, or `bin/plugins/` on legacy hosted installs).
- **Preserve Your Settings:** Keep your existing `1World-Dashboard.ini`, `1World-Dashboard-Odometer.ini`, `1World-Dashboard-Presets.ini`, and `1World-Dashboard-Garage.ini` — all saved layouts, class presets, per-vehicle garage overrides, per-cluster themes, keybinds, controller combos, preferences, and owned-vehicle odometers carry over automatically (`1World-Dashboard-Presets.ini` and `1World-Dashboard-Garage.ini` are only created if you use those features).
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
3. Paste both files into your runtime's VISE / ViceHook plugins directory (`plugins/` on native `0.9.x` installs, or `bin/plugins/` / alongside `ViceHook.dll` on legacy hosted installs).
4. Remove or disable any other speedometer mod so HUDs do not overlap.
5. Launch build `1.0.2.1`, get into any vehicle across all 7 domains, and press `PageDown` to customize your dashboards (or `PageUp` for Quick Pit-Stop GPS).

---

## Troubleshooting

- **Rebinding Keys & Controller Combos:** Open **Menu -> System** to rebind both menu keyboard hotkeys or assign optional 1–2 button controller combos live in-game (no `.ini` editing required). If `PageDown` does not open the menu initially, you can also change `QuickMenuKey=` in `1World-Dashboard.ini`.
- **Overlay Rendering Fallback:** On VISE `v0.9.8+` (`ABI 1.10`), native in-process DX12 rendering is used automatically. Toggle **In-Game DX12 Mode** inside **Menu -> System** (or set `InProcessOverlay=0` in `1World-Dashboard.ini` to force external DirectComposition / legacy layered overlay).
- **Alternate Port Input Conflicts:** If an alternate runtime conflicts with host input blocking while the menu is open, toggle **Block Controls in Menu** off inside **Menu -> System** (or set `BlockGameInput=0` in `1World-Dashboard.ini`).
- **Controller Support:** Both **XInput** and **DualSense / DualShock** controllers support full live telemetry, menu navigation, and custom controller combos via SDL3 + XInput.

---

## Roadmap & Upcoming Releases

- **`v2.3.0` — Trains & Locomotive Cab Dashboard (Investigating):** Dedicated rail instrumentation with native train controls.
- **`v2.4.0` — Theme Expansion Pack:** 5–6 brand-new structurally unique themes across every finalized vehicle domain.

---

## Credits & Third-Party Licenses

- **LiquidIce** — [Coastline Speedometer](https://gta6-mods.fr/en/coastline-speedometer/): Original inspiration and Coastline Land analog dial design (included with permission).
- **Tencer386** — Community feature suggestion behind **Vehicle Class Presets** (`v2.1.0`).
- **LoronsoDev & SpurgtFuglen** *(MIT License)* — Auto Indicators, Immersive Brake Lights, and Radio Volume Control.
- **nilszh** *(MIT License)* — Emergency Make Way.
- See [`CREDITS.txt`](CREDITS.txt) and [`THIRD-PARTY-LICENSES.txt`](THIRD-PARTY-LICENSES.txt) for full acknowledgments and third-party MIT license notices.
