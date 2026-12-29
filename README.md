<p align="center">
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/1world_dashboard_v3_banner.jpg" alt="1World-Dashboard v3.0 — The DLC Update Banner" width="100%" />
</p>

<h1 align="center">1World-Dashboard <code>v3.0.3</code></h1>

<p align="center">
<strong>Every vehicle deserves its own cockpit. Now infinitely extensible with External Theme DLC Packs.</strong><br />
<em>Built for build <code>1.0.2.1</code> (Windows x64 &middot; VISE / ViceHook)</em>
</p>

<p align="center">
<strong><a href="https://github.com/1World-Studios/1World-Dashboard/releases">Download Latest Release (GitHub)</a></strong> &middot;
<strong><a href="https://gta6-mods.io/mods/1world-dashboard">Download on gta6-mods.io</a></strong> &middot;
<strong><a href="https://gta6-mods.fr/en/world-dashboard-8-dedicated-vehicle-cockpits-15-themes-unlimited-theme-dlc-packs/">Download on gta6-mods.fr</a></strong> &middot;
<strong><a href="https://github.com/1World-Studios/1World-Dashboard-DLC">Starter DLC Pack &amp; Creator SDK</a></strong> &middot;
<a href="https://github.com/1World-Studios/1World-Dashboard/discussions/categories/ideas">Share Ideas (Discussions)</a> &middot;
<a href="https://github.com/1World-Studios/1World-Dashboard/issues">Report a Bug</a> &middot;
<a href="https://github.com/1World-Studios/1World-Dashboard/blob/main/CHANGELOG.md">Changelog</a>
</p>

<p align="center">
<sub>Jump to: <a href="#external-theme-dlc-packs-new-in-v300">Theme DLC Packs</a> &middot; <a href="#roadmap--upcoming-releases">Roadmap</a> &middot; <a href="#screenshots--dedicated-cockpits">Screenshots</a> &middot; <a href="#customization-that-scales-with-you">3-Layer Customization</a> &middot; <a href="#fifteen-built-in-core-themes">15 Core Themes</a> &middot; <a href="#built-in-driving--immersion-suite">Immersion &amp; Pit-Stop GPS</a> &middot; <a href="#controls--layout-editor">Controls</a> &middot; <a href="#installation--requirements">Install</a></sub>
</p>

---

## Why 1World-Dashboard?

Tired of a futuristic supercar dash breaking immersion in your rusty beater — or a basic car speedometer popping up when you hop into a helicopter, semi truck, or speedboat? Or juggling six separate driving QoL mods that fight over keybinds and make Frame Generation stutter?

**1World-Dashboard** replaces all of that with one lightweight `.asi` plugin built to match *how you actually play*:

- **Minimalist?** Strip it down to a single sleek, translucent speedometer in 10 seconds inside the `PageDown` menu.
- **Immersion junkie?** Get **8 purpose-built cockpits** (Cars & auto-detected EVs, Motorcycles, Commercial Rigs, Emergency Cruisers, Boats, Planes, Helicopters, and Trains / Locomotive Cabs) and **15 built-in Core themes** in both **Analog & Digital** — already **3.7+ billion unique built-in cockpit combinations** when mixed per module (before even touching scale, opacity, or grid layout) — plus automatic per-vehicle speedometer dial scaling and **100% live drag-and-drop customization**.
- **Unlimited Personal & Community Customization (New in `v3.0.0`):** Taking those **3.7+ billion** built-in combinations to **literally infinite** — drop external **Theme DLC Packs** (transparent PNG artwork, pure JSON vector clusters, or hybrids) into `plugins\1World-Dashboard-Themes\` to install community packs or craft a **one-of-a-kind custom cockpit built purely for your own personal playthrough** (zero coding required, live in-game **Hot-Reload**, and cross-pack per-widget mixing!).
- **Style every ride differently:** Run one layout per vehicle type, enable **18 Vehicle Class Presets** (so your rusted beaters run `Rustbelt`, your Muscle cars run `Retro Chrome`, your JDM tuners run `Tokyo 88`, and your Supercars run `Corsa` or `Apex F1`), or open **`My Garage`** to give any specific car you own its own signature cockpit.
- **Built-in driving immersion (all optional & Off by default):** Native **Autopilot & Free Cruise** (4 modes, Pit-Stop auto-park & bespoke per-theme GPS Nav integration across all 15 Core themes), driveable **Railroad Engineer** trains (with Emergency Air-Brake + built-in Westinghouse air-dump & rail-screech audio), unified **Emergency Code 2/3 & Make Way**, Auto Indicators, Immersive Brake Lights, Flash-to-Pass, On-Screen 3D GPS Arrows, Radio Volume Control, and a `PageUp` **Quick Pit-Stop Secondary GPS** that never erases your main waypoint.
- **Zero FPS or Frame Gen stutter:** Renders natively in-process on VISE `v0.9.8+` DX12 with automatic **HDR10 / scRGB** compositing — no external overlay windows fighting DirectFlip or VRR.

> [!TIP]
> **New in `v3.0.0` — The External Theme DLC Update:** **1World-Dashboard** now supports drop-in **External Theme DLC Packs** (`plugins\1World-Dashboard-Themes\<PackName>\pack.json`)! Browse packs cleanly via the new conditional **Theme Pack** selector & Layout Editor **`[P] PACK`** chip, mix themes across packs per widget, hot-reload JSON/PNG edits live in-game via **`System -> Reload Theme Packs`**, and download our official open-source **Starter DLC Pack & Creator SDK** at **[1World-Studios/1World-Dashboard-DLC](https://github.com/1World-Studios/1World-Dashboard-DLC)**. See [`CHANGELOG.md`](CHANGELOG.md) for the full history.

*Official downloads are **GitHub Releases**, **[gta6-mods.io](https://gta6-mods.io/mods/1world-dashboard)**, and **[gta6-mods.fr](https://gta6-mods.fr/en/world-dashboard-8-dedicated-vehicle-cockpits-15-themes-unlimited-theme-dlc-packs/)**. Please send all bug reports to [GitHub Issues](https://github.com/1World-Studios/1World-Dashboard/issues) and feature/theme ideas to [GitHub Discussions](https://github.com/1World-Studios/1World-Dashboard/discussions/categories/ideas).*

---

## External Theme DLC Packs (New in `v3.0.0`)

`v3.0.0` turns **1World-Dashboard** into an infinitely customizable dashboard platform — **not just for mod creators publishing public packs, but for any player who wants to build a truly one-of-a-kind cockpit for their own personal playthrough** — while keeping `1World-Dashboard.asi` lightweight, closed-source, and 100% unchanged if you never install a pack:

- **Build Your Own Signature Dash (Personal or Public — Zero Coding):** Want a custom gauge modeled after your real-life car, your own PNG dial art, a personal color scheme, or a bespoke cluster for just your favorite garage car? Edit simple JSON + PNG files right on your PC and see it live in-game — no C++, no compiler, and no need to ever publish it unless you want to share it with the community!

- **Zero UI Clutter Until Needed:** With 0 external packs installed, your Quick Menu and Layout Editor look and work identically to `v2.5.0`. As soon as you drop `1+` pack folders into `plugins\1World-Dashboard-Themes\`, a **`Theme Pack`** selector automatically unlocks in **Quick Menu -> `Profiles`** and as a **`[P] PACK`** chip in the interactive `128x72` Layout Editor!
- **Cross-Pack Per-Widget Mixing:** Pack switching respects **`Link All / One`** (`[A]`) just like themes — pair a `1World Core` analog speedo with a DLC digital GPS bar or custom EV cluster on the exact same vehicle, across Classic `Profiles`, 18-class `Presets`, and `My Garage`.
- **PNG + JSON Hybrid & Pure-JSON Engine:** Creators can combine custom transparent PNG dial faces (`ColorMatrix` `20%–100%` opacity scaling), rotating PNG needles, and clipped PNG bars with **18 built-in vector/icon/domain-graphic layer primitives** (7-segment digits, segmented arcs, shift LED rows, auto-scaling speed ticks, conditional Autopilot wings, tilting bikes, semi rigs, and consist trains) — no C++ or compiler required.
- **Partial-Pack Fallback & Safe Uninstall:** Packs only need to define the widgets they want to customize — undefined domains smoothly inherit the pack's `fallbackTheme`. Deleting a pack folder never breaks or wipes your `.ini` / `Presets.ini` / `Garage.ini` files.
- **Live Creator Hot-Reload:** PNG assets are loaded into memory without locking files on disk. Edit JSON or save over PNGs while the game is running and click **`Quick Menu -> System -> Reload Theme Packs`** to refresh immediately.

> [!NOTE]
> **Download the Official Starter DLC Pack & Theme Creator Guide:**
> Visit our dedicated open-source companion repository **[github.com/1World-Studios/1World-Dashboard-DLC](https://github.com/1World-Studios/1World-Dashboard-DLC)** to grab the ready-to-play **Starter Pack** (`Luxury Brass` PNG+JSON hybrid & `Holo Vector` pure-JSON multi-domain theme) and the complete `THEME-CREATOR-GUIDE.md` reference!

---

## Roadmap & Upcoming Releases

`v3.0.0` establishes the complete **8-Domain + 15-Core-Theme + Immersion + External Theme DLC** platform! Going forward:

- **Ongoing Core Updates (`v3.1.0+`):** New native driving immersion QoL modules, newly exposed vehicle telemetry & cockpit widgets, and stability improvements — while preserving full backwards compatibility with `apiVersion: 1` Theme DLC Packs.
- **Community & Official DLC Packs:** New experimental and community-inspired themes can now ship independently via **[1World-Dashboard-DLC](https://github.com/1World-Studios/1World-Dashboard-DLC)** without bloating the core `.asi`!

Have an idea for a future feature, widget, or DLC pack? Share and upvote suggestions in **[GitHub Discussions (Ideas)](https://github.com/1World-Studios/1World-Dashboard/discussions/categories/ideas)** — or report bugs in **[GitHub Issues](https://github.com/1World-Studios/1World-Dashboard/issues)**!

---

## Customization That Scales With You

Start simple and go as deep as you want — every single widget can be dragged on a `128x72` snap grid, resized (`50%`–`220%`), opacity-tuned (`20%` translucent glass to `100%` solid), hidden, or given its own independent **Theme Pack**, **Theme** (15 Core + unlimited DLC), and **Analog / Digital** style:

1. **Out of the Box — 8 Dedicated Profiles:** Works immediately on install. Land Cars (with automatic Petrol vs. EV swap), Motorcycles, Commercial Rigs, Emergency Cruisers, Boats, Planes, Helicopters, and Trains each keep their own independent layout, styling, and auto-scaled speedometer dial range.
2. **Want Variety by Car Class? — Vehicle Class Presets (Optional):** Flip on **Class Presets** (suggested by **Tencer386**) to style all **18 vehicle classes** independently — run `Retro Chrome` on Muscle & Classics, `Rustbelt` on Vans & Utility, `Tokyo 88` on Sports, `Outback` on Off-Road, `Corsa` or `Apex F1` on Supercars, and `Tactical MIL` on Planes & Helicopters. Stored in its own `.ini` so toggling it off restores your original setup instantly.
3. **Want Your Personal Ride to Feel Truly Yours? — `My Garage` (Always Available):** Open the **`My Garage`** tab to see every vehicle you own or store in a garage across all playable characters. Every car inherits your Profile or Class Preset until you click **Edit** to give that exact owned car its own bespoke cockpit (random NPC cars of the same model stay untouched).

<details>
<summary><strong>Deep Dive: How Vehicle Class Presets &amp; <code>My Garage</code> Work</strong></summary>

### Vehicle Class Presets (Optional)
- **All 18 Vehicle Classes Covered:** Configure an independent theme pack, theme, Analog/Digital style, opacity, module visibility, scale, and layout for **`Super`**, **`Sports`**, **`Sports Classics`**, **`Muscle`**, **`Coupes`**, **`Sedans`**, **`Compacts`**, **`SUVs`**, **`Off-Road`**, **`Vans`**, **`Utility`**, **`Motorcycles`**, **`Commercial`**, **`Emergency`**, **`Sea`**, **`Planes`**, **`Helicopters`**, and **`Trains`** (Electric Vehicles automatically share their car's class preset while rendering the dedicated EV cluster).
- **Off by Default & Clean `Profiles <-> Presets` Swap:** Fresh installs and upgrades stay in classic **`Profiles`** mode (`ClassPresetsEnabled=0`) so nothing changes unexpectedly. Clicking **`Land Class Presets -> Enable Mode >`** inside `Profiles` opens an explanation & confirmation prompt (with a **Do not show this again** checkbox). Once confirmed, the `Profiles` tab seamlessly turns into **`Presets`**.
- **Live Vehicle Detection & Inline Controls:** Displays your **Master HUD (`ON/OFF`)** toggle and one-click **Disable** switch at the top, followed by a live **`CURRENT VEHICLE`** strip (with a **`LIVE`** badge highlighting the exact class you are currently sitting in) and a scrollable 18-class list where every row has inline **`On/Off`**, **`Edit`**, and **`Reset`** controls.
- **Drag-and-Drop Grid Editing (Zero Menu Bloat):** To keep the menu clean without dozens of nested sub-menus, Presets mode edits directly in the interactive `128x72` Layout Editor — with the control bar always pinned at the top of the screen and a **`CURRENTLY EDITING: <CLASS> PRESET`** badge right underneath.
- **100% Reversible & Non-Destructive:** All class presets save to their own separate `1World-Dashboard-Presets.ini` file while your original classic setup stays untouched in `1World-Dashboard.ini`. Toggling Class Presets back **Off** immediately restores the classic `Profiles` tab and your old layout, and turning it back **On** brings your saved class presets right back.

### `My Garage` — Per-Owned-Vehicle Presets
- **Automatic Owned & Garaged Vehicle Discovery:** Automatically lists every vehicle owned or stored in garages across all playable characters — displaying each vehicle's proper model title (all 327 build `1.0.2.1` models), license plate, vehicle class / EV tag, `Active` / `Garaged` status, and a **`LIVE`** badge when you are seated in it.
- **Duplicate Ownership Numbering:** Own more than one of the same model? The first keeps its clean name (`Sultan`), while additional copies are numbered automatically (`2 Sultan`, `3 Sultan`, etc.) alongside their plates, and every car is tracked independently by its unique persistent ID.
- **Pure Inheritance — Zero Master Toggle Needed:** Every owned vehicle automatically inherits your active Profile or Class Preset (`Default (...)`) until you click **`Edit`**. Clicking **`Edit`** clones a starting copy from its current Profile/Preset and opens the top-pinned `128x72` Layout Editor (`CURRENTLY EDITING: <VEHICLE> [<PLATE>] (MY GARAGE)`). Scrolling through `My Garage` previews each vehicle's resolved HUD live on screen.
- **One-Click Reset & Reload-Save-Safe Persistence:** Click **`Reset`** (or press `Del` / `X`) anytime to clear a car's custom override from `1World-Dashboard-Garage.ini` and immediately return it to Profile/Class inheritance. Newly acquired cars appear automatically, NPC traffic cars of the same model never trigger your personal overrides, and sold cars disappear from the list immediately while keeping their saved preset on disk so reloading an earlier save restores your bespoke setup automatically.

</details>

---

## Screenshots & Dedicated Cockpits

<p align="center">
<strong>All 15 Core Themes × All 8 Dedicated Vehicle Cockpits — Analog</strong><br />
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/v30_all15_matrix_analog.jpg" alt="1World-Dashboard v3.0.0 — All 15 Core Themes Across All 8 Vehicle Cockpits (Analog)" width="100%" />
</p>

<p align="center">
<strong>All 15 Core Themes × All 8 Dedicated Vehicle Cockpits — Digital</strong><br />
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/v30_all15_matrix_digital.jpg" alt="1World-Dashboard v3.0.0 — All 15 Core Themes Across All 8 Vehicle Cockpits (Digital)" width="100%" />
</p>

<p align="center">
<em>Every single vehicle cockpit in-game includes both <strong>Analog and Digital</strong> versions across all <strong>15 Core themes</strong> (plus any external Theme DLC Packs you install!), and you can freely mix themes, packs, and styles per individual widget.</em>
</p>

### 1. Land Vehicles — Petrol & Auto-Detected EV Split

Classic petrol gauges for combustion cars, automatically swapping to a dedicated **EV Power / Regen `kW` & Battery SOC** cluster whenever you step into an electric vehicle.

<p align="center">
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/Gas-Digital-v2.jpg" alt="Land Petrol Digital Dashboard" width="49%" />
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/Gas-Analog-v2.jpg" alt="Land Petrol Analog Dashboard" width="49%" />
</p>

<p align="center">
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/EV-Digital-v2.jpg" alt="Land EV Digital Dashboard" width="49%" />
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/EV-Analog-v2.jpg" alt="Land EV Analog Dashboard" width="49%" />
</p>

<details>
<summary>View all 5 Land modules &amp; live telemetry details</summary>

- **Primary Speed Cluster (Petrol & Dedicated EV):**
  - **Petrol:** Full speedometer (`KM/H` or `MPH`), RPM & redline, gear, fuel, engine health, conditional nitrous, and live throttle & brake/handbrake pressure gauges (supports XInput, DualSense, DualShock, non-XInput controllers, and custom keybinds).
  - **Electric Vehicles:** Automatically swaps to a dedicated **EV Primary Cluster** across all 15 Core themes (Analog & Digital) featuring a live **bidirectional Power / Regen `kW` gauge**, **`P / R / N / D` drive selector**, **Battery `%` SOC**, and **`EV READY` / regen charge feedback** (configurable via **EV Cluster Mode** in **Menu -> Display**).
- **Dash Warnings:** Vector automotive ISO telltales for all 4 Headlight modes (Off, Low Beam Green, High Beam Blue, and Automatic Yellow matching the in-game controls), Parking Brake (`P`), Door Lock / Ajar, and TPMS Tire Pressure.
- **Speed Limit & Perf:** Live road speed limit sign with `KM/H` or `MPH` units (highlights when speeding), cumulative odometer (auto-saved per owned vehicle in `1World-Dashboard-Odometer.ini`; session-only for NPC cars), and automotive lateral G-load / slip.
- **Infotainment Bar:** Live in-game radio station names with smooth horizontal scrolling (and clean `RADIO OFF` display), in-game clock, compass heading, and ambient temperature.
- **GPS Nav Bar:** Live distance-to-destination and turn-by-turn maneuver guidance (street turns, U-turns, keep left/right forks, highway exits, and merges), clean `NO ROUTE` / `SET WAYPOINT` state, accent yellow `PIT STOP` badge when a Secondary Pit-Stop route is active, and bespoke per-theme Autopilot status integration across all 15 Core themes when Autopilot is enabled. Replaces the native GPS bar above the minimap (disable the native bar in the game's **Settings -> UI**).

</details>

### 2. Sea Vehicles — Boats & Watercraft

Nautical knot logs, marine throttle/trim helm quadrants, rotating compass & live heel inclinometer, scrolling seabed depth sonar with shallow-water alerts, and live helm switches.

<p align="center">
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/Boat-Digital-v2.jpg" alt="Sea Digital Dashboard" width="49%" />
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/Boat-Analog-v2.jpg" alt="Sea Analog Dashboard" width="49%" />
</p>

<details>
<summary>View all 5 Sea modules &amp; live telemetry details</summary>

- **Marine Knot Log & Propulsion:** Authentic nautical speed log (`Knots` default, or match Land units), propeller RPM, throttle & trim lever quadrants, and Fuel, Engine, and Hull integrity meters.
- **Marine Compass & Heel:** Rotating compass rose / heading tape with live boat heel (list) inclinometer.
- **Depth Sounder & Conditions:** Live scrolling seabed depth sonar contour / fathometer with shallow-water alerts, swell height, and wind speed.
- **Helm Controls:** Live Anchor (`Anchored` / `Anchor`) and Engine (`On` / `Off`) marine helm switches.
- **Infotainment Bar:** Shared radio, clock, compass, and temperature.

</details>

### 3. Planes — Fixed-Wing Aircraft

Authentic aviation instrumentation with V-speed `KIAS` airspeed, live pitch/roll Artificial Horizon, Altimeter & VSI, HSI heading tape, 3-Green landing gear, and transparent collimated fighter HUDs on `Street Scene` & `Tactical MIL` Digital.

<p align="center">
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/Plane-Digital-v2.jpg" alt="Plane Digital Dashboard" width="49%" />
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/Plane-Analog-v2.jpg" alt="Plane Analog Dashboard" width="49%" />
</p>

<details>
<summary>View all 6 Plane modules &amp; live telemetry details</summary>

- **Airspeed Indicator (`KIAS`):** Aviation ASI dial with V-speed color arcs (Analog) or vertical scrolling glass-cockpit / transparent collimated fighter HUD `KIAS` tape (Digital).
- **Artificial Horizon (`ADI`):** Live pitch & roll gyro horizon (Analog) or glass-cockpit / synthwave CRT / transparent collimated fighter HUD pitch ladder (Digital).
- **Altimeter & VSI:** Dual-hand Altimeter + VSI dial (Analog) or vertical scrolling Altitude tape (`ASL` + Radar `AGL`) with VSI climb/sink scale and `PULL UP` alerts (Digital).
- **Heading Tape / HSI:** Aviation HSI compass rose (Analog) or top scrolling heading tape with wind readout (Digital).
- **Master Caution & EICAS:** 3-Green Landing Gear (`L N R`), Fuel / Engine / Airframe health meters, and `PULL UP` / `STALL` / `LOW FUEL` master warning annunciators.
- **Infotainment Bar:** Shared radio, clock, compass, and temperature.

</details>

### 4. Helicopters — Dedicated Rotorcraft Cockpit

Split cleanly from fixed-wing planes with Main Rotor `NR%` / Torque / Collective, a live **2D Hover & Drift Vector Scope**, Radar `AGL` altimeter, and Main/Tail Rotor health cautions.

<p align="center">
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/Heli-Digital-v2.jpg" alt="Helicopter Digital Dashboard" width="49%" />
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/Heli-Analog-v2.jpg" alt="Helicopter Analog Dashboard" width="49%" />
</p>

<details>
<summary>View all 6 Helicopter modules &amp; live telemetry details</summary>

- **Rotor & Torque Cluster:** Dedicated rotorcraft instrumentation displaying live **Main Rotor `NR%`**, **Torque `%`**, **Collective `%`**, and **`KIAS`** across all 15 Core themes (Analog & Digital).
- **2D Hover & Drift Vector Scope:** Real-time forward/lateral horizontal drift scope (`FWD` / `LAT` velocity vector + Radar `AGL`), featuring true transparent collimated gunship hover HUDs in Street Scene & Tactical MIL Digital and a 3D synthwave perspective drift grid in Coastline Digital.
- **Radar `AGL` / `ASL` Altimeter & VSI:** Aviation altimeter and vertical speed indicator tailored for low-altitude rotorcraft ops.
- **Heading & Wind:** Aviation HSI compass rose or scrolling heading tape with live wind speed.
- **Rotorcraft Caution Panel:** Dedicated `LOW NR`, `LOW ALT`, `ENG`, and `TRQ` master cautions paired with **Fuel**, **Main Rotor**, and **Tail Rotor** health meters.
- **Infotainment Bar:** Shared radio, clock, compass, and temperature.

</details>

### 5. Motorcycles — Dedicated Rider Cockpit

High-revving **14,000 RPM** superbike handlebar cluster with shift lights, a live tilting **Lean Angle & Wheelie Pitch** inclinometer (with peak L/R lean tracking), and compact front/rear tire warnings.

<p align="center">
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/Moto-Digital-v2.jpg" alt="Motorcycle Digital Dashboard" width="49%" />
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/Moto-Analog-v2.jpg" alt="Motorcycle Analog Dashboard" width="49%" />
</p>

<details>
<summary>View all 6 Motorcycle modules &amp; live telemetry details</summary>

- **Moto Speed & 14k Shift Cluster:** High-revving **14,000 RPM** superbike tachometer with shift lights, speed, gear, throttle/brake pressure, fuel, and engine health.
- **Lean Angle & Wheelie Module:** Live tilting bike silhouette and roll inclinometer (`L`/`R` lean degrees + session peak lean + lateral G-load) paired with live **Wheelie / Stoppie** pitch readout.
- **Rider Warnings:** Compact motorcycle-specific telltale strip for Headlights, **Front & Rear Tire** pressure/burst status, Engine, and Low Fuel (zero car door or handbrake clutter).
- **Speed Limit & Odo, GPS Nav Bar & Infotainment Bar:** Shared road-legal navigation and trip suite.

</details>

### 6. Commercial — Heavy Rigs, Semis & Tow Trucks

Low-RPM `0–3,000 RPM` heavy diesel tachometer with eco-torque band, dedicated `0–120 PSI` Air-Brake gauge, and a live tilting rig silhouette tracking **Road Grade `%`** slope and **Trailer / Tow Hitch Lock**.

<p align="center">
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/Commercial-Digital-v2.jpg" alt="Commercial Digital Dashboard" width="49%" />
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/Commercial-Analog-v2.jpg" alt="Commercial Analog Dashboard" width="49%" />
</p>

<details>
<summary>View all 6 Commercial modules &amp; live telemetry details</summary>

- **Diesel Speed, Low-RPM Tach & Air-Brake Cluster:** Authentic **`0–3,000 RPM`** heavy diesel tachometer with green eco-torque band, live **`0–120 PSI` Air-Brake** pressure gauge, speed, heavy gear, fuel, and engine health.
- **Trailer / Tow Hitch & Road Grade `%`:** Live tilting semi-rig / tow-truck silhouette showing real-time **Road Grade `%`** uphill/downhill slope plus live **Trailer / Tow Hitch Locked** status.
- **Heavy Rig Warnings:** Dedicated `TRAILER`, `P-BRK`, `LIGHTS`, `ENG`, `FUEL`, and `TYRE` annunciator strip.
- **Speed Limit & Odo, GPS Nav Bar & Infotainment Bar:** Shared highway navigation and trip suite.

</details>

### 7. Emergency — Police, EMS & Fire Pursuit Cockpit

High-contrast pursuit gauges with live **Peak Speed Capture**, animated lightbar strobe, and either a clean vanilla **`STANDBY` / `SIREN ON`** display (default) or full **Code 2 / Code 3 & Make Way** readout when enabled in **Menu -> Immersion**.

<p align="center">
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/Emergency-Digital-v2.jpg" alt="Emergency Digital Dashboard" width="49%" />
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/Emergency-Analog-v2.jpg" alt="Emergency Analog Dashboard" width="49%" />
</p>

<details>
<summary>View all 6 Emergency modules &amp; live telemetry details</summary>

- **Pursuit Speed, RPM & Peak Capture Cluster:** High-contrast pursuit speedometer & tach with live **Peak Pursuit Speed Capture**, gear, fuel, engine health, and active pursuit lighting accents.
- **Siren & Make Way Module:** Shows a clean **`STANDBY` / `SIREN ON`** (`BEACON`) status when vanilla sirens are used, or expands to live **`STANDBY` / `CODE 2` / `CODE 3`** status, animated dual-zone red/blue strobe, live **Make Way Yielding Vehicle Counter**, and 3-lane highway parting indicator when **Emergency Code 2/3 & Make Way** is enabled in **Menu -> Immersion**.
- **Patrol Warnings:** Dedicated `SIREN`, `CODE 2/3`, `LIGHTS`, `BRAKE`, `ENG`, and `FUEL` annunciator strip.
- **Speed Limit & Odo, GPS Nav Bar & Infotainment Bar:** Shared pursuit navigation and trip suite.

</details>

### 8. Trains — Dedicated Locomotive Cab Cockpit

Full 4-zone **Locomotive Control Stands** tailored across all 15 Core themes (mechanical throttle notch gate, railway tachograph dome / ETCS DMI + target speed bug, Westinghouse `0–90 PSI` manometer, and `FWD/N/REV` reverser) paired with our optional native **Railroad Engineer** immersion module.

<p align="center">
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/Train-Digital-v2.jpg" alt="Train Digital Dashboard" width="49%" />
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/Train-Analog-v2.jpg" alt="Train Analog Dashboard" width="49%" />
</p>

<details>
<summary>View all 4 Train modules &amp; live telemetry details</summary>

- **Loco Speed, Notch Gate & Westinghouse Air-Brake (`0–90 PSI`):** Live speed, yellow target-speed setpoint bug, mechanical throttle notch (`N8..N1 / IDLE / BRK / EMER`), `FWD / N / REV` reverser indicator, and Westinghouse brake-pipe pressure manometer.
- **Consist, Track Grade `%` & 3-Lens Railway Signal Mast:** Live tilting locomotive & trailing consist silhouette with carriage count, real-time track grade `%`, and a 3-lens signal mast reacting live to cab state (Green `CLEAR LINE`, Amber `SERV BRAKE` / `REVERSE LINE`, Red `E-BRAKE HOLD`).
- **Cab Signal Annunciators:** Dedicated `E-BRK`, `HORN`, `REV`, `BRK`, and `AIR` locomotive warning strip.
- **Infotainment Bar:** Shared radio, clock, compass, and temperature.

</details>

---

## Fifteen Built-In Core Themes

Not "the same box in 15 paint colors" — every single theme in the built-in **`1World Core`** pack is architected **domain-first** across all 8 vehicle cockpits + EV + GPS Autopilot with genuinely distinct silhouettes, materials, and separate **Analog & Digital** layouts, full `20%`–`100%` translucent glass opacity scaling, automatic per-vehicle speedometer dial scaling, and live color-swatch `(X/15)` browsing — plus unlimited external packs via **[1World-Dashboard-DLC](https://github.com/1World-Studios/1World-Dashboard-DLC)**:

| # | Theme | Era / Aesthetic | Analog & Digital Identity |
|---|---|---|---|
| **1** | **Default** | Minimal Architectural Monochrome | Floating obsidian smooth-arc dials & crescent wings (A) / hairline dark-glass cards (D) |
| **2** | **Coastline** | Vice Synthwave Smoked-Glass | Dual-concentric neon rings, 7-seg LCD & orbiting side-ears (A) / `r=18` smoked pills & LED strips (D) *(Land dial inspired by LiquidIce)* |
| **3** | **Street Scene** | Cyber-Track Motorsport & Avionics | Steel-navy hub, 6-LED crown & orange needle (A) / chamfered `TechBracket` bays & collimated Air/Heli HUD (D) |
| **4** | **Bauhaus GT** | Dark-Slate Endurance Precision | Asymmetric interlocking dark dials with `3px` cream contours & quarter-fans (A) / kinked 3-level ribbon & inverted cream blocks (D) |
| **5** | **Phosphor 84** | 80s Phosphor-Green CRT | Sweeping open top fan-arc speedo over an S-curve wave tach (A) / boxed 7-seg & S-curve vertical equalizer (D) |
| **6** | **Autobahn** | Modern German Virtual Cockpit | Brushed-silver twin rings with RS-Crimson redline wedges & rim pointers (A) / 45° angled "Hockey-Stick" rising tach (D) |
| **7** | **Corsa** | Italian Exotic Hex-Carbon | Hex-carbon glass, multi-pass Rosso Corsa crimson halo, 4 light-slashes & champagne-gold gear (A) / angular Italian hex cockpit (D) |
| **8** | **Cyber 86** | 80s Corvette C4 / Retro Digital | Unified ice-white & 80s tangerine-orange VFD — interlocking open C-arcs & wedge fuel bar (A) / boxed VFD multi-pane matrix (D) |
| **9** | **Nordic Glass** | Minimalist Scandinavian EV | Airy frosted slate ring with dual-tone cyan/amber arc & eco-sage bar (A) / wide tapered panoramic glass wing (D) |
| **10** | **Rustbelt** | Beaters, Hoopties & Workhorses | Riveted cast-iron enamel dial, oxidized patina verdigris glow, ivory ticks & burnt-rust needles (A) / 90s patina verdigris dot-matrix LCD with bezel LEDs (D) |
| **11** | **Retro Chrome** | 60s/70s Muscle & Classics | Twin brushed metallic chrome pods, ivory numeral rings & crimson sword needles (A) / turquoise & amber VFD under smoked-acrylic hood (D) |
| **12** | **Apex F1** | GT3 & Formula Motorsport | Stealth matte-carbon GT3 chronometer in motorsport sector purple & overhanging 15-LED FIA shift brow (A) / carbon Formula wheel grid & purple inverted Gear (D) |
| **13** | **Outback** | Off-Road 4x4 & Overland | Knurled compass-bezel dial, Baja terracotta & sun-bleached limestone ticks & inclinometer (A) / rugged basalt terracotta trail computer (D) |
| **14** | **Tactical MIL** | Military Cockpit & Night-Vision | Vintage screw-lug gunmetal steam gauges with yellow/black hazard striping (A) / frameless collimated phosphor-green NVG HUD (D) |
| **15** | **Tokyo 88** | 80s/90s JDM Drift & Touge | Bright pearl-white Defi/Nismo pod with dark carbon sun-visor hood & vermilion needle (A) / 12° italic-sheared rainbow equalizer & ghosted zeros (D) |

> *See all 15 themes side-by-side across every vehicle cockpit in the **[All-15 Analog & Digital Master Matrices](#screenshots--dedicated-cockpits)** above!*

---

## Built-In Driving & Immersion Suite

Eight optional driving QoL features running natively on the same script fiber with zero cross-mod conflicts *(all default to **Off** so standalone mods never double-run — remove overlapping standalone mods before enabling here; sub-settings stay neatly collapsed until their parent feature is turned **On**)*:

- **Autopilot & Free Cruise — Road Vehicles Only:** Instant-toggle self-driving (`J` / `RB + RS`, live-rebindable) and on-the-fly mode cycling (`K` / `RB + LS`, live-rebindable) across **4 curated modes**: `Calm` (`50 km/h`, lane-locked & obeys lights), `Normal` (`70 km/h`, obeys lights), `Fast` (`110 km/h`, lane-safe same-direction overtaking), and `Extreme` (`160 km/h`, aggressive queue passing & runs red lights). Engaging with no waypoint enters **Free Cruise** (automatically transitioning if you set a waypoint or Quick Pit-Stop), routing to a **Quick Pit-Stop** parks cleanly and **auto-disengages** while preserving your primary waypoint, pressing any pedal immediately restores manual control, and all 15 Core themes (plus compatible DLC packs) integrate their own bespoke Autopilot bay into the **GPS Nav Bar** (hidden completely when Off). Safely restricted to the driver seat of wheeled road vehicles only.
- **Railroad Engineer — Driveable Trains:** Hold Enter Vehicle (`F` / `Y`) near a slow/stopped train (or while riding on its roof matching speed) to take the locomotive cab — `W/RT` & `S/LT` set target cruise speed (`0–126 km/h` / `0–78 mph`) with weighty locomotive inertia, hold **`Space` / `A`** (rebindable) for the **Emergency Air-Brake** (with built-in Westinghouse pneumatic air-dump & steel rail-screech audio), tap **`R` / `X`** (rebindable) for **Reverser (`FWD`/`REV`)**, and press **`H` / `LS`** for the **Locomotive Whistle**. Disables forced AI station stops while driving, and automatically restores the NPC engineer to pull abandoned trains smoothly away once you walk `> 65m` clear. *(Note: rail crossings and drawbridges remain on the game's automated schedules.)*
- **Emergency Code 2/3 & Make Way (Unified Toggle):** When **On**, upgrades your existing horn button (`LS` / `E`) in emergency vehicles with zero extra keybinds (**Single Tap** `OFF <-> CODE 3`, **Double-Tap** silent lights-only **Code 2**, **Hold in Code 2** momentary Code 3 burst, **Hold in `OFF`** vanilla horn) paired with differentiated traffic yielding (smooth same-lane shift in Code 2, full traffic parting & intersection halts in Code 3). When **Off**, sirens stay 100% vanilla and the Emergency HUD simplifies to `STANDBY` / `SIREN ON`.
- **Auto Indicators:** GPS-guided automatic turn signals at upcoming junctions, forks, and exits with live **Signal Warn Time** tuning.
- **Immersive Brake Lights:** Keeps brake lights illuminated realistically while stopped at traffic lights or idling.
- **Radio Volume Control:** Adjust in-car radio volume on the fly (hold your **Radio Volume Key** [default `Q`, live-rebindable to any key or `None` in **Menu -> Immersion**] + `Up`/`Down` on keyboard, `D-Pad Left` + `Y`/`B` on controller, or the live menu slider).
- **On-Screen GPS Arrows:** Native glowing 3D road chevrons along your active GPS route.
- **Flash-to-Pass:** Tap `D-Pad Down` while driving to double-flash high beams and prompt slower traffic ahead to yield into the right lane *(strictly menu-safe so navigating menus never flashes headlights)*.

---

## Quick Pit-Stop Secondary GPS

Need gas, a safehouse, or a shop mid-drive without losing your long-distance waypoint?

- Press **`PageUp`** anytime *(rebindable live to any keyboard key or 1–2 button controller combo in **Menu -> System**)*.
- Scans your live, story-aware map blips and one-click plots a bright **Yellow Secondary Pit-Stop route** (Slot 1, VISE `v0.9.8+`) to the **closest** active **Safehouse**, **Gun Shop / Pawn**, **Clothing Store**, **Gas Station**, **Garage / Auto**, **Barber**, **Tattoo Parlor**, or **Food & Stores** — **without erasing your Primary waypoint**.
- Displays a live yellow `PIT STOP` badge on the GPS Nav Bar and automatically hands back to your Primary route on arrival (`< 28m`) or via **Clear Pit-Stop Route**.

---

## Controls & Layout Editor

- **Open Quick Menu:** Press **`PageDown`** anytime in-game *(rebindable live to any key or optional 1–2 button controller combo inside **Menu -> System** — works with Keyboard, Mouse, XInput, and DualSense / DualShock)*.
- **5-Tab Menu:** `Profiles` *(or `Presets` when Class Presets = ON)* · `My Garage` · `Display` · `Immersion` · `System`. Switch tabs with `Q` / `E`, `LB` / `RB`, or click; press `I` / `Y` or click `[i]` for plain-English Info cards.
- **Smart Auto-Hide & Performance:** Only appears while driving or piloting (hides as a passenger) and automatically hides during pause menus, maps, cutscenes, cinematics, optional first-person view, Phone, in-vehicle NPC interaction prompts, and game wheels. Runs natively in-process on **VISE `v0.9.8+` DX12** (`ABI 1.10`) with automatic **HDR10 / scRGB** support and seamless fallback on older setups, plus a lightweight silent-when-offline GitHub update notifier.

<details>
<summary><strong>Full 5-Tab Breakdown &amp; <code>128x72</code> Layout Editor Controls</strong></summary>

### 5-Tab Quick Menu
- **Profiles / Presets:**
  - **Classic `Profiles` Mode (Default):** Master toggle, 8-domain Vehicle Profile selector (**Land**, **Sea**, **Planes**, **Helicopters**, **Motorcycles**, **Commercial**, **Emergency**, **Trains**), **Land Class Presets** mode switcher, Edit Layout launcher, Opacity (`20%`–`100%`), Set All Styles / Theme Pack *(shown when `1+` DLC packs installed)* / Themes (with live color-swatch dot & `(X/M)` counter), per-module Visibility / Style / Theme Pack / Theme / Scale, and Reset Defaults.
  - **Optional `Presets` Mode:** Enabling **Land Class Presets** replaces `Profiles` with a unified **`Presets`** tab featuring Master HUD On/Off, Disable, a live `CURRENT VEHICLE` banner, and a scrollable list of all **18 vehicle classes** with inline `On/Off`, `Edit`, and `Reset` buttons. Stored separately in `1World-Dashboard-Presets.ini`.
- **My Garage (Always Available):** Lists all owned and garaged vehicles across playable characters with live model names, plates, `LIVE` badge, and inline `Edit` / `Reset` buttons. Stored cleanly in `1World-Dashboard-Garage.ini` with reload-save-safe persistence.
- **Display:** Land units (`KM/H` or `MPH` — speedometer dial ranges auto-scale cleanly to every vehicle and grow dynamically on the fly!), Sea/Air units (Knots/Feet or Match Land), **EV Cluster Mode** (`Auto` / `Off` / `Always (Preview)`), Preview on Foot, Hide in Cinematics / First Person, and Nitro visibility.
- **Immersion:** Individual toggles and collapsible live tuning/keybinds for all 8 built-in Driving & Immersion features.
- **System:** Installed version, Update Checker toggle, one-click **Open GitHub Releases** & **Report a Bug (GitHub Issues)** buttons, live Keyboard & Controller Combo rebinding for both menus, Active Renderer readout, compatibility switches, **Theme Packs** status, and one-click **Reload Theme Packs** live hot-reload.

### Interactive `128x72` Layout Editor
Click **Edit** on any Profile, Class Preset, or Owned Vehicle to open the interactive alignment grid while gameplay controls stay locked:
- **Left-Click & Drag:** Select and move any module (`Shift` / `G` Snap)
- **Scroll Wheel:** Adjust active mode
- `R` **Scale:** Resize the selected module (`50%`–`220%`)
- `O` **Opacity:** Adjust background opacity (`20%`–`100%`)
- `S` **Style:** Toggle Analog / Digital (selected or all)
- `P` **Pack:** Switch between `1World Core` and installed DLC packs *(automatically appears when `1+` DLC packs are installed; respects `[A]` Link All / One)*
- `T` **Theme:** Cycle themes within the active pack with live swatch & `(X/M)` counter (selected module or all)
- `A` **Link All / One:** Switch `S`, `P`, or `T` between all clusters vs. single
- `H` **Hide / Show:** Hide or restore the selected module
- `V` **Domain:** Cycle across all 8 vehicle domains *(locked to vehicle when editing in `My Garage`)*
- `G` **Snap:** Toggle pixel-flush grid snapping
- `F` **Hidden:** Show/hide ghost outlines for hidden modules
- `Tab` / `X`: Cycle selected module
- `Esc` / `Enter` / `B` / **Right-Click** / **DONE**: Return to Quick Menu

</details>

---

## Installation & Requirements

### Requirements
- **Target Build:** Build `1.0.2.1` on Windows x64.
- **Plugin Host:** VISE / ViceHook (standard `.asi` plugin — no port-specific features required). **VISE `v0.9.8+` (`ABI 1.10`)** recommended for native in-process DX12 rendering and Secondary Quick Pit-Stop GPS routing.
- **Tested On:** Confirmed working on `larp-more-better v0.9.1` native runtime + `VISE v1.1.0` (as well as `v0.8.1` hosted + `VISE v0.9.8+`).

### Fresh Installation
1. Download the latest archive from **[GitHub Releases](https://github.com/1World-Studios/1World-Dashboard/releases)** (or **[gta6-mods.io](https://gta6-mods.io/mods/1world-dashboard)** / **[gta6-mods.fr](https://gta6-mods.fr/en/world-dashboard-8-dedicated-vehicle-cockpits-15-themes-unlimited-theme-dlc-packs/)**) and extract it.
2. Copy both files from the archive's `plugins` folder:
   - `1World-Dashboard.asi`
   - `1World-Dashboard.ini`
3. Paste them into your runtime's VISE / ViceHook plugins directory (`plugins/` on native `0.9.x` installs, or `bin/plugins/` / alongside `ViceHook.dll` on legacy hosted installs).
4. *(Optional)* To install external Theme DLC Packs, drop pack folders into `plugins\1World-Dashboard-Themes\` (grab the official **Starter Pack** & Creator Guide from **[1World-Dashboard-DLC](https://github.com/1World-Studios/1World-Dashboard-DLC)**).
5. Remove or disable any competing speedometer mod (including legacy `1World-SpeedHUD.asi`) so HUDs do not overlap.
6. Launch build `1.0.2.1`, hop into any vehicle, and press **`PageDown`** to customize (or **`PageUp`** for Quick Pit-Stop GPS).

### Updating From an Earlier Version
- **Drop-In Update:** Replace only `1World-Dashboard.asi` in your plugins folder and keep your existing `1World-Dashboard.ini`, `1World-Dashboard-Odometer.ini`, `1World-Dashboard-Presets.ini`, and `1World-Dashboard-Garage.ini` — all saved layouts, class presets, garage overrides, keybinds, controller combos, and odometers carry over automatically.
- **Optional Immersion Cleanup:** All 8 built-in Immersion features default to **Off**. Remove any standalone copies (including `railroad_engineer.luau` or standalone autopilot/auto-drive `.asi` plugins) before enabling the integrated versions in **Menu -> Immersion**.

---

## Troubleshooting

<details>
<summary><strong>Click to expand common tips &amp; compatibility toggles</strong></summary>

- **Rebinding Keys & Controller Combos:** Open **Menu -> System** to rebind both menu keyboard hotkeys or assign optional 1–2 button controller combos live in-game (no `.ini` editing required). If `PageDown` does not open the menu initially, you can also change `QuickMenuKey=` in `1World-Dashboard.ini`.
- **Theme DLC Pack Not Showing Up:** Ensure the folder structure is `plugins\1World-Dashboard-Themes\<PackFolder>\pack.json` and click **`Menu -> System -> Reload Theme Packs`**. Any JSON syntax or asset path warning is printed with exact line/column numbers inside `plugins\1World-Dashboard.log`.
- **Overlay Rendering Fallback:** On VISE `v0.9.8+` (`ABI 1.10`), native in-process DX12 rendering is used automatically. Toggle **In-Game DX12 Mode** inside **Menu -> System** (or set `InProcessOverlay=0` in `1World-Dashboard.ini` to force external DirectComposition / legacy layered overlay).
- **Alternate Port Input Conflicts:** If an alternate runtime conflicts with host input blocking while the menu is open, toggle **Block Controls in Menu** off inside **Menu -> System** (or set `BlockGameInput=0` in `1World-Dashboard.ini`).
- **Controller Support:** Both **XInput** and **DualSense / DualShock** controllers support full live telemetry, menu navigation, and custom controller combos via SDL3 + XInput.

</details>

---

## Credits & Third-Party Licenses

- **LiquidIce** — [Coastline Speedometer](https://gta6-mods.fr/en/coastline-speedometer/): Original inspiration and Coastline Land analog dial design (included with permission).
- **Tencer386** — Community feature suggestion behind **Vehicle Class Presets**.
- **Matt** — Visual design inspiration behind 5 of the `v2.5.0` Core themes (`Phosphor 84`, `Autobahn`, `Corsa`, `Cyber 86`, and `Nordic Glass`).
- **LoronsoDev & SpurgtFuglen** *(MIT License)* — Auto Indicators, Immersive Brake Lights, and Radio Volume Control.
- **nilszh** *(MIT License)* — Emergency Make Way.
- **The Railroad Engineer authors** *(MIT License)* — Driveable train foundation behind the native **Railroad Engineer** module.
- **Matiasdelbulla** *(MIT License)* — *Piloto Automatico* native autopilot & lane-aware overtaking foundation behind **Autopilot & Free Cruise**.
- See [`CREDITS.txt`](CREDITS.txt) and [`THIRD-PARTY-LICENSES.txt`](THIRD-PARTY-LICENSES.txt) for full acknowledgments and third-party MIT license notices.
