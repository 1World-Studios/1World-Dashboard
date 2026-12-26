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
