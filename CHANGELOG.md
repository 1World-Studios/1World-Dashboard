### v2.0.3 — Helicopter Crash Fix
- **Fixed Crash When Spawning or Entering Helicopters:** Strictly gated `VEHICLE::_GET_NUM_AVAILABLE_VEHICLE_GEARS` so it only runs on standard 4-wheel road cars (`Land` domain, non-bicycle, non-known-EV, `vehClass 0-12`). Helicopters do not have an automotive transmission component in memory, which caused a null-pointer crash (`0xc0000005` at `+0xE4`) when entering rotorcraft in `v2.0.0`-`v2.0.2`.
- **Clean Rotorcraft & Road Native Isolation:** Separated Helicopter slow telemetry cleanly from Fixed-Wing Plane natives (so helicopters no longer query plane-only wing, propeller, control-panel, or autopilot checks) and limited nitrous checks to wheeled road domains.

### v2.0.2 — Electric Vehicle (EV) Auto-Detection Fix
- **Fixed Electric Vehicles (e.g. `neon`) Falling Back to the Petrol Cluster in Auto Mode:** Build `1.0.2.1` EVs like the `neon` natively report multi-speed gears (`gears=3`) and a non-zero energy tank (`pcap=50.0`), which bypassed the previous `gears == 1` / `petrolCap == 0` check. Added verified 64-bit `MurmurHash3_x64_128` EV model hash detection (`neon`, `raiden`, `caddy`, `caddy2`, `airtug`, `golfcarthotrod`, `vivanite`, `mobilityscooter`, plus classic EV hashes) alongside the dynamic fallback so electric vehicles switch cleanly to the dedicated EV Primary Cluster (with live Battery `%` SOC) automatically in `EV Cluster Mode = Auto`.

### v2.0.1 — 4K/1080p Resolution Scaling Fix & Rebindable Radio Volume Key
- **Fixed Dashboard Off-Screen / Misaligned When Monitor Resolution Differs From Game Resolution (GitHub Issue #2):** In VISE in-process DX12 mode, `1World-Dashboard` now lays out all widgets, Quick Menu, Pit-Stop popup, Layout Editor grid/toolbar, toasts, and popups directly in VISE's actual DX12 swapchain viewport (`draw->viewport_width × draw->viewport_height`) instead of the OS window client rect (`GetClientRect`) — fixing off-screen/shifted UI when running a 1080p/1440p game resolution on a 4K native display or under Windows DPI scaling, with proportional cursor coordinate mapping so mouse clicks, hovers, Layout Editor dragging, and the fallback software cursor stay 100% pixel-accurate.
- **Rebindable Radio Volume Key (`Menu -> Immersion -> Radio Volume Key`, GitHub Issue #1):** Added live in-menu key rebinding (saved as `RadioVolumeKey=` in `1World-Dashboard.ini`, default `Q`, plus `LAlt`/`RAlt`/`LCtrl`/`RCtrl` added to bindable keys and `Delete`/`Backspace`/`X` to clear to `None`). Rebinding away from `Q` completely replaces `Q` and lets you hold `<Your Key> + Up/Down` inside any vehicle without conflicting with other mod menus, firing from vehicles, or aircraft yaw, and updates the live Radio Volume popup hint to display your bound key.

### v2.0.0 — The 7-Domain Cockpit Overhaul & Ground-Up 4-Theme Redesign
*The biggest update in `1World-Dashboard` history: expanding from 3 vehicle dashboards to **7 dedicated vehicle domains + a Petrol/EV split**, paired with a ground-up architectural redesign of every non-petrol cockpit across all 4 themes (Analog & Digital), a zero-keybind **Code 2 / Code 3 Siren Controller**, and **Differentiated Emergency Make Way**.*

- **4 Brand-New Dedicated Vehicle Dashboards (7 Independent Profiles Total):**
  - **Helicopters (Split from Fixed-Wing Planes):** Dedicated rotorcraft cockpit with **Rotor `NR%` / Torque / Collective & `KIAS`**, a live **2D Hover & Drift Vector Scope** (including a transparent collimated gunship hover HUD in Street Scene Digital and a 3D synthwave drift grid in Coastline Digital), **Radar `AGL` + `ASL` & VSI**, **Heading & Wind**, **Rotorcraft Caution Panel** (Main/Tail Rotor health, Low NR, Low Alt, Over-Torque, Fuel), and Infotainment.
  - **Motorcycles:** Dedicated superbike cockpit featuring a high-revving **14,000 RPM Tach & Shift-Light Cluster**, a live **Lean Angle & Wheelie Pitch Module** (real-time roll inclinometer, session peak L/R lean, lateral G-load, and wheelie/stoppie pitch), compact **Rider Warnings** (headlights + Front/Rear tire status without car door/handbrake clutter), Speed Limit & Odometer, GPS Nav Bar, and Infotainment.
  - **Commercial / Heavy Rigs (Semis, Haulers, Box Trucks & Tow Trucks):** Dedicated heavy-duty cockpit with a **Low-RPM Diesel Tach (`0–3,000 RPM` eco-torque band) & Air-Brake `PSI` Cluster**, a live **Trailer / Tow Hitch Lock & Road Grade `%` Slope Inclinometer** (complete with a live tilting rig-and-trailer silhouette), **Heavy Rig Warnings**, Speed Limit & Odometer, GPS Nav Bar, and Infotainment.
  - **Emergency / Pursuit Vehicles (Police, EMS & Fire):** Dedicated interceptor cockpit with a **Pursuit Speed, RPM & Live Peak Speed Capture Cluster**, a **Siren Code 2 / Code 3 & Make Way Module** (animated dual-zone red/blue strobe bar, live yielding traffic counter, and 3-lane highway viewport), **Patrol Annunciators** (`SIREN`, `CODE 2/3`, `LIGHTS`, `BRAKE`, `ENG`, `FUEL`), Speed Limit & Odometer, GPS Nav Bar, and Infotainment.
- **Petrol vs. EV Car Split (`EV Cluster Mode`):**
  - Electric vehicles now automatically switch Land W0 to a dedicated **EV Primary Cluster** across all 4 themes (Analog & Digital) with a **bidirectional Power / Regen `kW` meter**, **`P / R / N / D` drive selector**, **Battery `%` SOC**, and **`EV READY` / regen charge indicators** — while keeping the original petrol Land clusters 100% untouched.
  - Added **EV Cluster Mode** (`Auto` / `Off` / `Always (Preview)`) inside **Menu -> Display** so you can preview or toggle EV instrumentation anytime.
- **Zero-Keybind Code 2 / Code 3 Siren Controller & Differentiated Emergency Make Way:**
  - Works natively on your existing horn button (`LS` stick click / `E`) in emergency vehicles with **zero extra keybinds**:
    - **Single Tap:** Toggle `OFF <-> CODE 3` (full lights + loud siren).
    - **Double-Tap:** Switch directly to **Code 2** (active physical lightbar, silent siren).
    - **Hold in Code 2:** Momentary Code 3 siren burst + full traffic parting while held, seamlessly returning to silent Code 2 on release (while holding in `OFF` preserves the vanilla horn).
  - **Differentiated Make Way (`Immersion -> Emergency Make Way`):** In **Code 2** (lights only), same-lane NPCs ahead smoothly merge into an open paved lane without chaos; engage **Code 3** (or hold a momentary siren burst) to trigger full multi-lane traffic parting, oncoming yield, and cross-traffic intersection halts.
- **Ground-Up 4-Theme Architectural Redesign Across All 6 Non-Petrol Domains (`EV`, `Sea`, `Planes`, `Helicopters`, `Motorcycles`, `Commercial`, `Emergency`):**
  - Eliminated "same box, 4 paint colors" across **every** non-petrol widget — including a full overhaul of existing **Sea** and **Plane** dashboards so all 4 themes (**Default**, **Coastline**, **Street Scene**, **Bauhaus GT**) and **Analog vs. Digital** have genuinely distinct silhouettes, layouts, and theme-defining geometry matching the original Land clusters:
    - **Default:** Unboxed floating matte-obsidian circular dials with continuous smooth sweep arcs, flanking ultra-thin crescent arcs, and hairline-divided dark-glass Digital cards.
    - **Coastline:** Unboxed floating dual-arc rings with skewed 7-segment LCD readouts, orbiting side-ear wings, hugging corner mini-cards, glowing liquid glass tubes, and `r=18` smoked-glass Digital pills with recessed square-LED strips.
    - **Street Scene:** Unboxed steel-navy radial hubs topped by 6-sided chamfered LED crowns & hollow-center Racing Orange needles, beveled `TechBracket` chamfered-octagon Digital bays, and true transparent collimated Fighter / Gunship HUDs for Air & Helicopter Digital.
    - **Bauhaus GT:** Dark charcoal-slate interlocking asymmetric dials joined by bold `3px` Warm Cream contours, floating 90° quarter-fan sub-gauges, bottom ruler bars, kinked 3-level rising Digital endurance ribbons, `4px` cream L-brackets, inverted solid Warm Cream / Signal Red readout blocks, and 15°-slanted strips.
  - **True `20%–100%` Opacity Scaling Everywhere:** Every background fill, dial face, sub-panel backing, horizon sky/ground, sonar well, and drop shadow across all 7 domains now honors your per-domain **Opacity** slider (`20%` translucent glass all the way to `100%` solid dark) while keeping digits, arcs, ticks, needles, and alerts razor-sharp.
- **Fixes, Upgrades & Stability:**
  - **Seamless `.ini` Auto-Upgrade:** Upgrading from `v1.4.x` preserves all existing Land, Sea, and Air layouts, themes, keybinds, controller combos, Immersion toggles, and odometers while cleanly populating defaults for the 4 new vehicle profiles.
  - **Coastline Digital Air Systems Fix:** Restored full `FUEL`, `ENG`, and `AIRF`/`ROTOR` recessed LED bars on the Coastline Digital Air EICAS bar.
  - **State & Input Hygiene:** Clean smoother, siren, and EV battery resets when swapping or exiting vehicles; driver-seat, pause, menu, and window-focus safety guards on keyboard `'E'` siren control; crisp 1:1 aspect ratio locking on all circular analog dials during grid snap; and fixed Layout Editor domain chip overflow.

### v1.4.2
- **Fixed Raw Input (`WM_INPUT`) Cleanup Breaking Mouse Camera in TrueKeys & Other Raw Input Mods:** Snapshots existing process-wide Mouse and Keyboard Raw Input registrations via `GetRegisteredRawInputDevices` before opening the Quick Menu, Quick Pit-Stop popup, or Layout Editor, and restores them cleanly back to their original window/owner on close instead of calling process-wide `RIDEV_REMOVE`.

### v1.4.1
- **Fixed `LB` / `RB` Controller Tab Switching Leaking to Character:** Upgraded menu control isolation to disable all weapon wheel, quick-draw, cover, melee, and combat action controls across both control groups `0` and `2` (`disableRelatedActions = true`) alongside full VISE XInput button suppression while the Quick Menu, Quick Pit-Stop popup, or Layout Editor is open — cycling tabs with `LB` / `RB` will no longer draw weapons, take cover, or attack NPCs.
- **Distinct Yellow Pit-Stop GPS Color (`COLOR_YELLOW`):** Changed Secondary Quick Pit-Stop routes, their map blips, the Land GPS Nav Bar `PIT STOP` tag, and matching 3D On-Screen GPS Arrows to bright **Yellow** (`COLOR_YELLOW`) so they stand out cleanly from both your default **Cyan** Primary map waypoint and **Pink** story missions.

### v1.4.0
- **Native Driving & Immersion QoL Suite (`Immersion` Tab):** Built-in driving & immersion toggles running directly inside `1World-Dashboard` on the same script fiber with zero cross-mod conflicts, individual toggles (all defaulting to **Off**), and contextual `[i]` Info cards:
  - **Auto Indicators** *(LoronsoDev — MIT)*: GPS-guided automatic turn signals sharing our read-only GPS slot reader, with live **Signal Warn Time** tuning in the menu.
  - **Immersive Brake Lights** *(LoronsoDev — MIT)*: Holds brake lights realistically while stopped at traffic lights or idling.
  - **Radio Volume Control** *(LoronsoDev & SpurgtFuglen — MIT)*: Smooth radio volume control (hold `Q` + `Up`/`Down` on keyboard, hold `D-Pad Left` + `Y`/`B` on XInput/DualSense, or use the live menu slider) with a clean HUD volume bar directly under the radio wheel.
  - **On-Screen GPS Arrows:** Native glowing 3D road chevrons and overhead turn markers drawn along your active GPS route using built-in game markers.
  - **Emergency Make Way** *(nilszh — MIT)*: Prompts NPC traffic to pull aside cleanly when driving emergency vehicles with active sirens.
  - **Flash-to-Pass:** Tap `D-Pad Down` while driving to double-flash your high beams — cooperative traffic smoothly glides into an open paved right lane without stopping, sports/stubborn drivers and police react with distinct personalities, fast approaches (`> 72 km/h`) trigger passive mirror yields, and roadway pedestrians step clear *(strictly gated while the menu or editor is open so menu navigation never flashes headlights, and tuned so single taps never flicker the dashboard)*.
- **Standalone Quick Pit-Stop Secondary GPS Popup:**
  - Dedicated compact popup (`PageUp` by default) for one-click Secondary Pit-Stop routing without digging through settings menus (main settings menu streamlined to 4 clean tabs: **Profiles**, **Display**, **Immersion**, **System**).
  - Scans the game's live, story-aware map blips so every category automatically routes to the **closest** active location on your current map: **Safehouse**, **Gun Shop / Pawn**, **Clothing Store**, **Gas Station**, **Garage / Auto**, **Barber**, **Tattoo Parlor**, and **Food & Stores** — plus **Clear Pit-Stop Route**.
  - Uses Secondary GPS Slot 1 (VISE `v0.9.8+`) to plot an independent detour route without erasing your Primary map waypoint, displays a live `PIT STOP` badge on the Land GPS Nav Bar, and automatically hands back to your Primary route on arrival (`< 28m`).
- **Live In-Menu Keybind & Controller Combo Rebinding + DualSense Menu Support (`System` Tab):**
  - Rebind both the Quick Menu and Quick Pit-Stop keyboard keys directly inside **Menu -> System** — no `.ini` editing required.
  - Bind optional 1- or 2-button controller combos (e.g. `RB + D-RIGHT`, `LB + D-DOWN`) for either menu (`None` by default so there are zero mod conflicts).
  - Unified SDL3 + XInput gamepad support brings full menu navigation and custom controller combos to both **XInput** and **DualSense / DualShock** controllers.
- **Third-Party MIT Notices:** Added `THIRD-PARTY-LICENSES.txt` (MIT notices for LoronsoDev, SpurgtFuglen, and nilszh) and updated `CREDITS.txt`.

### v1.3.0
- **Redesigned Tabbed Quick Settings Menu:** Rebuilt the single long menu list into clean, easy-to-navigate tabs switchable via `Q` / `E`, Controller `LB` / `RB`, or mouse click.
- **Per-Cluster Theme Mixing:** Every individual instrument module can now use its own independent **Theme** (`Default`, `Coastline`, `Street Scene`, `Bauhaus GT`) in addition to its own **Analog / Digital** style — mix and match themes freely across a single dashboard, or use **Set All Themes** / Layout Editor `[A] Link All/One` to change all clusters at once. Existing `.ini` files upgrade automatically.
- **Contextual `[i]` Info Drawer:** Added clickable `[i]` Info buttons (or press `I` / `Y`) on non-obvious settings that slide out a plain-English explanation panel to the right of the menu.
- **One-Click GitHub Links & Updated Update Toast:** Added clickable **Open GitHub Releases** and **Report a Bug (GitHub Issues)** buttons in the `System` tab, plus a clickable header Update badge; the in-game update toast now points players to GitHub via **Menu -> System**.
- **Upgraded Menu Input Blocking:** Expanded menu control locking to block mouse clicks (`VH_BLOCK_MOUSE`) and vehicle throttle/brake controls so clicking menu arrows never moves your car.

### v1.2.0
- **Major Performance Rewrite — VISE In-Process DX12 Rendering:** On VISE `v0.9.8+` (`ABI 1.10`), `1World-Dashboard` now renders directly in-process via VISE's native DX12 live-canvas overlay instead of an external Windows overlay window. Eliminates DWM/DirectFlip demotion, Frame Generation / VRR frame drops and stutters, and gains automatic HDR10 / scRGB compositing (with seamless automatic fallback to DirectComposition/legacy on older VISE or ViceHook-only setups, or manual override via `InProcessOverlay=0` in `1World-Dashboard.ini`).
- **Built-In Update Notifier:** Performs a lightweight, non-blocking check on launch (silent if offline) and displays an update badge in the Quick Menu plus a brief one-time toast when entering a vehicle if a newer release is available. Toggleable via **Check for Updates** in the Quick Menu (`CheckUpdates=1/0`).
- **Input & Cursor Fallback:** Added redundant VISE keyboard hook support (`host->register_key`) and an automatic fallback software cursor if a runtime hides the OS pointer while the Quick Menu or Layout Editor is open.
- **Official Releases & Bug Reports:** [github.com/1World-Studios/1World-Dashboard](https://github.com/1World-Studios/1World-Dashboard) — please open an issue on the [Issues](https://github.com/1World-Studios/1World-Dashboard/issues) tab for any bug reports or feature requests.

### v1.1.0
- **New Land Module — GPS Nav Bar:** Added a dedicated, movable, scalable GPS Navigation module for Land vehicles with live distance-to-destination and turn-by-turn maneuver guidance (street turns, U-turns, motorway/ramp forks, exits, and merges) across all 4 themes (Analog & Digital). Designed to replace the native GPS bar above the minimap (disable in the game's **Settings -> UI**).
- **New Setting — Hide in First Person:** Added a toggle in the Quick Menu (`HideInFirstPerson=0/1`) to hide the dashboard automatically in first-person view.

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
