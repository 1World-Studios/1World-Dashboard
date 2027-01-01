<p align="center">
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/1world_dashboard_v4_banner.jpg" alt="1World-Dashboard v4.0 — Immersion &amp; Glass UI Overhaul" width="100%" />
</p>

<h1 align="center">1World-Dashboard <code>v4.3.2</code></h1>

<p align="center">
<strong>Every vehicle deserves its own cockpit. Built for immersion, styled in frosted glass, and customizable down to every gauge.</strong><br />
<em>Built for build <code>1.0.2.1</code> (Windows x64 &middot; VISE / ViceHook)</em>
</p>

<p align="center">
<strong><a href="https://1world-studios.github.io/">1World Studios Home</a></strong> &middot;
<strong><a href="https://1world-studios.github.io/1World-Dashboard/">Interactive Mod Showcase</a></strong> &middot;
<strong><a href="https://youtu.be/fFGkmDxHSJ0">Watch Official Trailer</a></strong> &middot;
<strong><a href="https://1world-studios.github.io/1World-Dashboard/builder/">Interactive HUD Builder</a></strong> &middot;
<strong><a href="https://github.com/1World-Studios/1World-Dashboard/releases">Download Latest (GitHub)</a></strong> &middot;
<strong><a href="https://gta6-mods.io/mods/1world-dashboard">gta6-mods.io</a></strong> &middot;
<strong><a href="https://gta6-mods.fr/en/world-dashboard-8-dedicated-vehicle-cockpits-15-themes-unlimited-theme-dlc-packs/">gta6-mods.fr</a></strong> &middot;
<strong><a href="https://gtaviki.com/mods/1212/1World-Dashboard">gtaviki.com</a></strong> &middot;
<strong><a href="https://1world-studios.github.io/1World-Dashboard-DLC/">Community Theme Hub</a></strong> &middot;
<strong><a href="https://github.com/1World-Studios/1World-Dashboard-DLC">Starter Pack &amp; Creator SDK</a></strong> &middot;
<a href="https://github.com/1World-Studios/1World-Dashboard/blob/main/CHANGELOG.md">Changelog</a> &middot;
<a href="https://github.com/1World-Studios/1World-Dashboard/issues">Report a Bug</a>
</p>

<p align="center">
<sub>Jump to: <a href="#quick-install">Quick Install</a> &middot; <a href="#8-dedicated-cockpits--15-core-themes">Cockpits &amp; Themes</a> &middot; <a href="#frosted-glass-ui--21-menu-themes">Glass UI &amp; Menus</a> &middot; <a href="#built-in-immersion--multi-stop-quick-nav">Immersion &amp; Quick Nav</a> &middot; <a href="#player-guides--full-documentation">Player Guides</a> &middot; <a href="#credits">Credits</a></sub>
</p>

---

## What Is 1World-Dashboard?

Stepping out of a rusted beater into an exotic supercar — or climbing from a sportbike into a helicopter, semi truck, speedboat, or freight locomotive — shouldn't leave you staring at the exact same generic speedometer. And getting real driving immersion shouldn't mean juggling ten separate scripts that fight over keybinds and make Frame Generation stutter.

**1World-Dashboard** brings the entire vehicle experience together inside one clean, lightweight `.asi` plugin that renders natively in-process on DX12 with zero FPS loss. Every vehicle type automatically swaps to a purpose-built instrument cluster that fits what you are actually driving or piloting, every speedometer scales its dial range to your ride on the fly, and every single module can be dragged, resized, faded to translucent glass, hidden, or restyled live in-game.

Keep things ultra-minimal with a single clean speedometer in ten seconds, or go all-in with custom per-class setups, personal garage car layouts, external PNG/JSON Theme DLC Packs, 21 frosted-glass menu themes, and an optional built-in suite of driving and navigation immersion tools.

| Feature | What You Get Out of the Box |
| :--- | :--- |
| **8 Dedicated Vehicle Cockpits** | Cars *(Petrol & auto-detected EV)*, Motorcycles, Commercial Rigs, Emergency Cruisers, Boats, Planes, Helicopters, and Locomotive Trains — auto-switching on entry. |
| **15 Core HUD Themes + Custom Theme Pack SDK** | 15 structurally unique built-in themes in both **Analog & Digital** (**3.7+ billion** per-widget combinations), plus open PNG/JSON **Theme Pack support** so players and creators can build and hot-reload their own custom HUD & Menu packs. |
| **Frosted-Glass UI & 21 Menu Themes** | Translucent smoked-glass Quick Menu (`PgDn`), Quick Nav (`PgUp`), draggable `940px` Layout Editor toolbar, floating capsules, and custom frosted cursor — across **6 Originals**, **15 HUD-Matched Skins**, and DLC menu packs. |
| **3 Layers of Customization + 1-Click Showcase** | Start with **8 Vehicle Profiles**, flip on **18 Vehicle Class Presets**, apply the **1-Click Curated Showcase** *(all 15 Core themes in safe zones)*, back up/swap **5 Full-Suite Saved Snapshot Slots**, or open **`My Garage`** for per-car overrides. |
| **Optional Immersion & Multi-Stop Nav** | **Unified Drive Assist** *(Classic Cruise, Smart Cruise & Autopilot)*, **3-Stop Quick Nav & Live Mission Picker**, **Opt-In Smart GPS Routing** *(Default / Smart / Shortest / Legal + Avoid Highways)*, **Dynamic Minimap Zoom** *(Static & Speed-Scaled)*, **Trip Computer Pro + ETA**, **Live Radio Artist & Song**, **Console Switches**, **Emergency Code 2/3 & Make Way**, and **Driveable Trains** — all optional and Off by default. |
| **Built-In Diagnostic Console (`~`)** | Translucent frosted-glass drop-down console (`0%` overhead when closed) with plain-English logs, character-by-character highlighting, 1-click **`Copy Log`** / **`Copy Errors`**, live commands, independent Theme Pack & Theme picker, **256 KB rolling log cap**, and automatic standalone **`x3Console.dll`** pass-through. |

> [!TIP]
> **New in `v4.3.2` (Pause Game While Editing + Built-In 1World Diagnostic Console):** Toggle **`Pause Game While Editing`** right below the Master HUD switch on both **`Profiles`** and **`Presets`** tabs (`Off` by default) to freeze the in-game clock and slow the world to a near-stop (`0.01x`) while editing inside the Quick Menu (`PageDown`) or `128x72` Layout Editor so time, traffic, and incoming calls/texts wait while you customize. Plus press **`~` (Tilde)** *(live-rebindable)* anytime in-game to open the frosted-glass **1World Diagnostic Console** for plain-English status logs, live Theme DLC error hints, character-by-character text highlighting, 1-click **`Copy Errors`** / **`Copy Log`**, live commands (`reload`, `status`, `menu`, `update`), and its own independent Theme Pack / Theme / Height / Font / Opacity settings (`1World-Console.ini`). Adapted from **Alexr03's** MIT-licensed `x3Console` specifically for 1World mods — and if you install standalone `x3Console.dll` for full all-mods logging, ours automatically pauses and integrates seamlessly with zero setup! Also adds an automatic **256 KB rolling log cap** on `1World-Dashboard.log`. Read the full [`CHANGELOG.md`](CHANGELOG.md).

---

## Quick Install

**Requirements:** Build `1.0.2.1` (Windows x64) with **VISE / ViceHook** (`VISE v0.9.8+` / `v1.1.0+` recommended for native DX12 rendering and Multi-Stop Quick Nav; confirmed working on `larp-more-better v0.9.1` native + `VISE v1.1.0+` / `v1.2.x`).

### Fresh Installation
1. Download the latest archive from **[GitHub Releases](https://github.com/1World-Studios/1World-Dashboard/releases)** (or **[gta6-mods.io](https://gta6-mods.io/mods/1world-dashboard)** / **[gta6-mods.fr](https://gta6-mods.fr/en/world-dashboard-8-dedicated-vehicle-cockpits-15-themes-unlimited-theme-dlc-packs/)** / **[gtaviki.com](https://gtaviki.com/mods/1212/1World-Dashboard)**) and extract it.
2. Copy **`1World-Dashboard.asi`** and **`1World-Dashboard.ini`** from the archive's `plugins\` folder into your runtime's VISE / ViceHook plugins directory (`plugins\` on native `0.9.x` installs, or `bin\plugins\` alongside `ViceHook.dll` on legacy hosted installs).
3. Remove or disable any competing speedometer mod (including legacy `1World-SpeedHUD.asi`) so HUDs do not overlap.
4. Launch the game, hop into any vehicle, and press **`PageDown`** to open the Quick Menu (**`PageUp`** for Multi-Stop Quick Nav, or **`~` (Tilde)** for the Built-In Diagnostic Console).

### Updating From an Earlier Version
- Replace **only `1World-Dashboard.asi`** and keep all of your existing `.ini` files (`1World-Dashboard.ini`, `Presets.ini`, `Garage.ini`, `Snapshots.ini`, `Odometer.ini`, and `1World-Console.ini`). Every saved layout, class preset, garage override, snapshot slot, keybind, console preference, odometer, and `v3.0+` Theme DLC Pack carries over automatically.

### Installing Theme DLC Packs *(Optional)*
- Download the official open-source **[Starter Pack & Theme Creator SDK](https://github.com/1World-Studios/1World-Dashboard-DLC)** (or any community pack) and drop its `1World-Themes\` folder into your `plugins\` directory right next to `1World-Dashboard.asi`. No restarts needed — click **`System -> Appearance & Theme Packs -> Reload Theme Packs`** anytime in-game! *(Existing `1World-Dashboard-Themes\` installs remain supported automatically.)*

---

## 8 Dedicated Cockpits & 15 Core Themes

Every built-in theme in **`1World Core`** is designed **domain-first** with genuinely distinct silhouettes, materials, and separate **Analog & Digital** layouts — never the same rectangle repainted in 15 colors — with full `20%–100%` translucent glass opacity scaling and automatic per-vehicle speedometer dial ranges.

<p align="center">
<strong>All 15 Core Themes × All 8 Dedicated Vehicle Cockpits — Analog</strong><br />
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/v30_all15_matrix_analog.jpg" alt="All 15 Core Themes Across All 8 Vehicle Cockpits — Analog" width="100%" />
</p>

<p align="center">
<strong>All 15 Core Themes × All 8 Dedicated Vehicle Cockpits — Digital</strong><br />
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/v30_all15_matrix_digital.jpg" alt="All 15 Core Themes Across All 8 Vehicle Cockpits — Digital" width="100%" />
</p>

- **8 Auto-Switching Domains:** Land *(Petrol & automatic EV Power/Regen kW split)*, Motorcycles *(14k tach, live lean angle & wheelie pitch)*, Commercial Rigs *(diesel RPM, air-brake PSI, hitch lock & grade %)*, Emergency Cruisers *(pursuit peak speed, searchlight & Code 2/3)*, Boats *(knots, heel compass, scrolling seabed depth sonar & anchor helm)*, Planes *(KIAS, artificial horizon, altimeter/VSI, HSI & 3-green gear)*, Helicopters *(rotor NR%/torque, 2D hover drift scope, SPOT & FLOOD indicators)*, and Trains *(locomotive notch gate, Westinghouse air-brake PSI, consist & 3-lens signal mast)*.
- **Always-On Infotainment Upgrade:** Automatically displays your live **Radio Station** above scrolling **`ARTIST - Song`** across all **1,695** localized tracks in the Infotainment Bar across every vehicle type.

> **Want to see all 16 full-size in-game Analog & Digital screenshots and every theme & widget breakdown?**
> Read the **[Cockpits & 15 Core Themes Gallery (`docs/COCKPITS-AND-THEMES.md`)](docs/COCKPITS-AND-THEMES.md)**.

---

## Frosted-Glass UI & 21 Menu Themes

Every interface surface — the `PageDown` **Quick Menu**, `PageUp` **Quick Nav**, **Draggable `940px` Layout Editor Toolbar**, **Info Cards**, **Floating Notification Capsules**, and the **themed faceted frosted-glass pointer cursor** — adapts live to your chosen Menu Theme:

- **`1World Originals` (6 Signature Defaults):** `Sunset Glass` *(default)*, `Coastal Mist`, `Art Deco`, `Midnight Neon`, `Carbon Sport`, and `Frost Clear`.
- **`HUD Styles` (15 HUD-Matched Skins):** One dedicated glass menu, toolbar, capsule, and cursor theme matched 1-to-1 to every built-in Core HUD theme (`Default` through `Tokyo 88`).
- **External DLC Menu & Cursor Themes:** Any installed theme pack with `"menuThemes"` appears right alongside the built-in packs under **`System -> Appearance & Theme Packs -> Menu Theme Pack`** (including `Brass Salon` and `Holo Glass` in `StarterPack v2.1.0`). Browse or submit community packs on the **[Community Theme Pack Hub](https://1world-studios.github.io/1World-Dashboard-DLC/)**.

<p align="center">
<strong>6 Signature "1World Originals" Menu Themes &amp; Redesigned 5-Tab Layout</strong><br />
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/v40_menu_originals_6_v2.jpg" alt="6 Signature Originals Frosted-Glass Menu Themes" width="100%" />
</p>

<p align="center">
<strong>All 15 "HUD Styles" Menu Themes (1-to-1 Match With Every Built-In Core HUD Theme)</strong><br />
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/v40_menu_hud_styles_15_v2.jpg" alt="15 HUD-Matched Menu Themes" width="100%" />
</p>

<p align="center">
<strong>Draggable 940px Layout Editor Toolbar, Multi-Stop Quick Nav, Capsules &amp; Custom Cursors</strong><br />
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/v40_toolbar_nav_capsules.jpg" alt="Draggable Toolbar, Multi-Stop Quick Nav, Capsules & Custom Cursors" width="100%" />
</p>

---

## Built-In Immersion & Multi-Stop Quick Nav

Everything in the **`Immersion`** tab runs natively on the same script fiber with zero cross-mod conflicts, defaults cleanly to **Off** so it never steps on standalone mods you already use, and lets you choose between **`Immersive`** *(realistic vehicle-class progression)* and **`Free`** *(unrestricted access on all compatible vehicles)* modes — plus per-feature **`Notifications`** (`Off` / `Hidden UI` / `Always`):

- **Unified Drive Assist:** Classic Cruise *(live `W/RT` and `S/LT` speed stepping while you steer)*, Smart Cruise *(road speed-limit sync)*, and 4-mode Full Autonomous Autopilot + Free Cruise under one Toggle (`J` / `RB+RS`) and Cycle (`K` / `RB+LS`) pair.
- **Multi-Stop Quick Nav, Live Mission Picker & Smart GPS Routing (`PageUp`):** Browse active blips on your current save across 5 Map Index categories (663 blips, grouped `< 1/N >` cycling), queue up to **3 Smart Pit Stops** sorted automatically into the shortest route (with automatic Gas Station vs. EV Charger and Mod Shop specialty detection), and optionally switch live between **Default / Smart / Shortest / Legal** routing modes, **Wrong-Way Roads**, and **Avoid Highways** with live badges across all 15 GPS Nav Bar themes.
- **Dynamic Minimap Zoom & Trip Computer Pro:** Customize on-foot, city driving, and highway **Speed-Scaled** minimap zoom (`25%–200%`), plus a 3-page OEM trip computer (`ODO` / `AVG+TIME` / `RNG+ETA`) with live GPS leg ETAs and Multi-Stop **`LOW RNG` / `LOW CHG`** fuel-range alerts.
- **Console Switches, Radio, Emergency & Trains:** Auto-Close Convertible Roof in Rain, One-Button Boat Anchor, Searchlight & Aux Flood Lights hotkeys, Radio Volume + Skip/Mute hotkeys, Auto Indicators, Immersive Brake Lights, Flash-to-Pass, On-Screen 3D GPS Arrows, unified Emergency Code 2/3 & Make Way, and Driveable **Railroad Engineer** Trains.

> **New to the controls or want the exact keybinds, tiers, and mechanics for every feature?**
> Read the **[Driving, Immersion & Quick Nav Guide (`docs/IMMERSION-AND-NAV-GUIDE.md`)](docs/IMMERSION-AND-NAV-GUIDE.md)**.

---

## Player Guides & Full Documentation

To keep this front page easy to browse without hiding a single detail, the full beginner-friendly player manual is organized into four clean guides:

| Guide | What's Inside |
| :--- | :--- |
| **[Cockpits & 15 Core Themes](docs/COCKPITS-AND-THEMES.md)** | All **16 full-size in-game Analog & Digital screenshots**, complete module-by-module telemetry breakdown for all 8 vehicle types + EV, and the full 15 Core Themes directory. |
| **[Customization, Layout Editor & DLC Guide](docs/CUSTOMIZATION-GUIDE.md)** | Step-by-step beginner guide to the 5-tab Quick Menu, **8 Profiles vs. 18 Class Presets vs. `My Garage`**, the draggable `940px` `128x72` Layout Editor, Frosted-Glass Menu Themes, and installing or building your own Theme DLC Packs. |
| **[Driving, Immersion & Quick Nav Guide](docs/IMMERSION-AND-NAV-GUIDE.md)** | Complete plain-English handbook for **Unified Drive Assist**, **Multi-Stop Quick Nav & Live Mission Picker**, **Trip Computer Pro + ETA**, **Radio & Console Switches**, **Emergency Code 2/3 & Make Way**, **Railroad Engineer Trains**, and **Per-Feature Notifications**. |
| **[Troubleshooting & Compatibility](docs/TROUBLESHOOTING.md)** | Runtime/VISE compatibility, live keyboard & controller combo rebinding, menu input blocking, overlay fallback, DLC hot-reload log diagnostics, and common fixes. |

- **External Theme DLC Starter Pack & Creator SDK (Open Source MIT):** **[github.com/1World-Studios/1World-Dashboard-DLC](https://github.com/1World-Studios/1World-Dashboard-DLC)**
- **Full Version History:** **[CHANGELOG.md](CHANGELOG.md)**

---

## Credits

- **LiquidIce** — [Coastline Speedometer](https://gta6-mods.fr/en/coastline-speedometer/): Original inspiration and Coastline Land analog dial design (included with permission).
- **Tencer386 & Wexx** — Community suggestions behind Vehicle Class Presets (`v2.1.0`) and 1-Click Curated Per-Class/Domain Themes (`v4.2.0`).
- **Darko593** — Visual design inspiration behind 5 Core themes (`Phosphor 84`, `Autobahn`, `Corsa`, `Cyber 86`, and `Nordic Glass`) and pre-release playtesting.
- **Skibbii, f3ars & makosrassel-cmd** — Community bug reports (workshop auto-hide and KBM / Raw Input release).
- **MIT-Licensed Foundations:** **LoronsoDev & SpurgtFuglen** *(Auto Indicators, Immersive Brake Lights, Radio Volume Control)*, **nilszh** *(Emergency Make Way)*, **The Railroad Engineer authors** *(Driveable Trains foundation)*, **Matiasdelbulla** *(Piloto Automatico autopilot foundation)*, and **Alexr03** *(x3GPS minimap zoom & Smart GPS routing foundation, plus x3Console diagnostic console architecture & optional standalone `x3Console.dll` C-ABI interop)*.
- Full acknowledgments and third-party MIT license notices are preserved in [`CREDITS.txt`](CREDITS.txt) and [`THIRD-PARTY-LICENSES.txt`](THIRD-PARTY-LICENSES.txt).

*Official downloads are **GitHub Releases**, **[gta6-mods.io](https://gta6-mods.io/mods/1world-dashboard)**, **[gta6-mods.fr](https://gta6-mods.fr/en/world-dashboard-8-dedicated-vehicle-cockpits-15-themes-unlimited-theme-dlc-packs/)**, and **[gtaviki.com](https://gtaviki.com/mods/1212/1World-Dashboard)**. Report bugs via [GitHub Issues](https://github.com/1World-Studios/1World-Dashboard/issues) or share feedback in [GitHub Discussions](https://github.com/1World-Studios/1World-Dashboard/discussions/categories/ideas).*
