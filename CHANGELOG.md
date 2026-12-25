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
