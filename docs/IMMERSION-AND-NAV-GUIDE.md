# Driving, Immersion & Multi-Stop Quick Nav Guide

*[← Back to Main README](../README.md) · [Cockpits & Themes Gallery](COCKPITS-AND-THEMES.md) · [Customization & Editor Guide](CUSTOMIZATION-GUIDE.md) · [Troubleshooting](TROUBLESHOOTING.md)*

---

Every driving & immersion module inside **`PageDown -> Immersion`** runs natively on the same script fiber as the dashboard with zero cross-mod conflicts and **defaults to Off** on a fresh install. Before enabling a feature here, remove or disable any overlapping standalone mod so they never double-run.

Inside **`Immersion`**, features are grouped into **5 clean sub-pages**:
1. **Driving & Assist**
2. **Navigation & Trip**
3. **Radio & Media**
4. **Vehicle Systems**
5. **Emergency & Rail**

---

## Understanding `Immersive` vs. `Free` Mode & Smart `Notifications`

- **`Immersive` vs. `Free` Mode:** Several systems (**Unified Drive Assist**, **Auto Indicators**, **Trip Computer Pro & ETA**, and **Auto-Close Convertible Roof**) offer three states:
  - **`Off`** — Disabled.
  - **`Immersive`** — Applies authentically based on vehicle class and era (for example, vintage beaters get basic Classic Cruise while modern sports cars get Smart Cruise and Supercars/EVs unlock Full Autopilot). Works identically across both `Profiles` and `Presets` modes.
  - **`Free`** — Unrestricted freedom across every compatible vehicle regardless of age or class.
- **Per-Feature `Notifications`:** Every system with a matching dashboard HUD readout gives you a 3-way **`Notifications`** toggle right inside its expanded card:
  - **`Hidden UI` *(Default)*** — Stays completely silent while the matching HUD cluster is visible, and automatically shows a sleek floating frosted-glass status capsule if you hid that widget or turned the HUD off.
  - **`Always`** — Shows floating capsules even when the HUD is visible.
  - **`Off`** — Disables status capsules for that feature.
  - *(Action-blocked warnings like "Slow Down to Anchor" and core non-cluster prompts like Train Hold-to-Board and the Radio Volume bar always show cleanly when needed.)*

---

## 1. Driving & Assist

### Unified Drive Assist (`Off` / `Immersive` / `Free` — Road Vehicles Only)
One clean control pair — **Toggle** (default `J` / `RB + RS`) and **Cycle Mode** (default `K` / `RB + LS`, both live-rebindable) — covers Classic Cruise, Smart Cruise, and Full Autonomous Autopilot across wheeled road vehicles:

| Tier (`Immersive` Mode) | Vehicle Classes | What You Get |
| :--- | :--- | :--- |
| **Tier 1 — Classic** | `Muscle`, `Sports Classics`, `Compacts`, `Off-Road`, `Vans`, `Utility`, `Commercial`, `Motorcycles` | **Classic Cruise Control** only. |
| **Tier 2 — Mid-Range / Modern** | `Sports`, `SUVs`, `Coupes`, `Sedans`, `Emergency` | **Classic Cruise** `↔` **Smart Cruise (Road-Limit Sync)** via Cycle. |
| **Tier 3 — High-End** | `Supercars` & `Electric Vehicles (EVs)` | Single-Tap Toggle = **Classic / Smart Cruise** · Double-Tap Toggle (`J` ×2 or hold `RB` + double-click `RS`) = **Full Autonomous Autopilot**. |
| **`Free` Mode** | *All wheeled road vehicles* | Unlocks the complete **Tier 3** suite (Classic Cruise + Smart Cruise + Full Autonomous Autopilot) on every road car. |

**How Each Mode Feels on the Road:**
- **Classic Cruise:** Locks your live speed while you steer naturally. Tap or hold **`W`/`RT`** (`+`) and **`S`/`LT`** (`-`) like steering-wheel cruise buttons to step your target speed up or down live on the GPS Nav Bar. **Handbrake**, **Nitrous**, a hard crash, or pressing Toggle disengages cleanly.
- **Smart Cruise:** Automatically locks your cruising speed to the live road speed limit as it changes. Pressing **`W`/`RT`** or **`S`/`LT`** drops smoothly into Classic Cruise so you can adjust manually without cancelling cruise.
- **Full Autonomous Autopilot (4 Curated Modes):** Cycle live with **`K` / `RB + LS`** between **`Calm`** (`50 km/h`, lane-locked & obeys lights), **`Normal`** (`70 km/h`, obeys lights), **`Fast`** (`110 km/h`, lane-safe same-direction passing), and **`Extreme`** (`160 km/h`, aggressive passing & runs red lights). Engaging with no waypoint enters scenic **Free Cruise** (switching automatically when you set a waypoint or Quick Nav Pit Stop), arriving at a Pit Stop **auto-parks & disengages** while keeping your primary waypoint intact, and touching any pedal or Nitrous immediately returns manual control.

### Auto Indicators (`Off` / `Immersive` / `Free`)
Automatically signals upcoming GPS turns, forks, and highway exits. Drag the **Signal Warn Time** slider inside its dropdown card to fine-tune how early blinkers engage.

### Immersive Brake Lights (`Off` / `On`)
Keeps brake lights illuminated realistically while stopped at red lights or idling in traffic.

### Flash-to-Pass (`Off` / `On`)
Tap **`D-Pad Down`** while driving to double-flash high beams and prompt slower traffic ahead to move over into the right lane *(strictly menu-safe and faithfully restores all 4 headlight states afterward)*.

---

## 2. Navigation & Trip

### Multi-Stop Quick Nav & Live Mission Picker (`PageUp`)
Press **`PageUp`** anytime *(live-rebindable in `System -> Controls & Keybinds`)* to open the frosted-glass **Quick Nav** popup — no pause map needed:

- **Primary Destination (Live Mission Picker):** Displays your current map waypoint, or click to pick straight from **5 progression-filtered Map Index categories** (*Story & Side Missions*, *Robberies & Drop-Offs*, *Gang Dens*, *Activities & Races*, *Exploration*) populated strictly from live blips active on your current save (backed by a 663-entry sprite database). Duplicate activities group onto one clean row — press **Left / Right** (`< 1/N >`) to cycle instances and watch live distances update!
- **Progressive 3-Slot Smart Pit-Stop Queue (`STOP 1` -> `STOP 2` -> `STOP 3`):**
  - Queue up to 3 Pit Stops with or without a Primary Waypoint (Slot 2 unlocks once Slot 1 is set; Slot 3 unlocks once Slot 2 is set).
  - **Smart Scoring & Shortest Order:** Prioritizes stops with the **lowest detour along your route** when a Primary waypoint is active (or **ahead of your direction of travel** when roaming), automatically sorts your queued stops into the **shortest total driving order**, advances cleanly to the next leg on arrival (`< 28m`), and hands guidance back to your Primary waypoint when done.
  - **Vehicle-Aware Categories:** **`Gas Station` / `EV Charger`** adapts automatically to whether you are driving a petrol car or an EV; **`Pay 'n' Spray`** is separated from **`Mod Shop (Nearest)`** and **`Mod Shop (<Specialty>)`** (`Tuner`, `Muscle`, `Vintage`, `Custom`, `Off-Road`, `Bike`, `Boat`), alongside Safehouses, Garages, Gun/Pawn, Clothing, Barber, Tattoo, Food & Bars, and Car Wash.

### Trip Computer Pro & Live ETA (`Off` / `Immersive` / `Free`)
- Cycles your Speed Limit & Perf widget through **3 crisp OEM trip pages** via your live-rebindable **Trip Cycle Key** *(default `T` / `D-Pad Right` double-tap, configurable)*:
  1. **`ODO`** — Persistent odometer + speed limit & G-load.
  2. **`AVG / TIME`** — Live average speed and moving trip timer *(automatically pauses while stopped; hold the Trip key for `0.75s` to reset)*.
  3. **`RNG / ETA`** — Estimated remaining fuel/battery range and live route ETA.
- **Multi-Stop Fuel Range Check:** Automatically alerts **`LOW RNG`** / **`LOW CHG`** whenever your estimated remaining fuel or battery charge won't cover your total queued Multi-Stop + Primary route!
- **Live Leg ETA on GPS Nav Bar:** Shows live active-leg ETA (`STOP 1/3 · 3m` or `DEST · 4m`) and updates seamlessly at every stop.

### Dynamic Minimap Zoom (`Off` / `On`)
Customize how far out the minimap zooms on foot vs. while driving with unified **`25% – 200%`** sliders (`5%` steps; smaller `%` zooms farther out to show more road ahead, `100%` = vanilla):
- **`Static` Mode:** Applies your chosen **On-Foot Zoom %** and **Driving Zoom %** cleanly on top of the game's natural speed pull-back.
- **`Speed-Scaled` Mode:** Smoothly pulls even further out from your **City Driving Zoom %** (`<= 35 km/h`) toward your **High-Speed Zoom %** (`>= 145 km/h`) as you accelerate on highways.
- Restores the game's exact vanilla zoom immediately whenever toggled Off. *(Disable any other minimap zoom mod before turning this On.)*

### Smart GPS Routing (`Off` / `On` — Opt-In)
Upgrades both your Primary map waypoints and active Quick Nav Pit-Stop legs with 4 live routing modes, accessible directly inside **`PageUp` Quick Nav** (and inside `Immersion -> Navigation & Trip`) with bespoke **`DEF` / `SMART` / `SHORT` / `LEGAL`** (+ `· NH` / `NO HWY`) badges across **all 15 GPS Nav Bar themes** in Analog & Digital:
- **`Default`:** Vanilla road pathing *(Multi-Stop Quick Nav ordering still works)*.
- **`Smart`:** Prefers fastest roads & highways + **Wrong-Way Roads** + **Better Side of Pin**.
- **`Shortest`:** Optimizes strictly by **fewest meters** *(cuts through side streets & back roads)* + **Wrong-Way Roads** + **Better Side of Pin**.
- **`Legal`:** Obeys one-way streets + **Better Side of Pin**.
- **Individual Overrides:** Toggle **Allow Wrong-Way Roads** (`Off` / `On`) and **Avoid Highways** (`Off` / `Bikes & Scooters` / `Always`, with automatic fallback if a pin is on a highway) live inside `PageUp` Quick Nav, and toggle **Better Side of Pin** *(quietly checks spots 14–28 m across divided streets in silent GPS Slot 3 so pins on the opposite curb never route you miles around the block)* in `Immersion -> Navigation & Trip`.
- *(Only active while turned On. Disable any other mod that modifies GPS routing or waypoint pathfinding before turning this On.)*

### On-Screen GPS Arrows (`Off` / `On`)
Displays native glowing 3D road chevrons along your active GPS path.

---

## 3. Radio & Media

- **Always-On Live Radio Track Display:** Automatically resolves all **1,695** localized `1.0.2.1` artist & song hashes right inside your Infotainment Bar (Station Name above scrolling `ARTIST - Song`), with zero configuration needed.
- **Radio Volume Control (`Off` / `On`):** Smooth in-car volume bar — hold your **Radio Volume Key** *(default `Q`, live-rebindable to any key or `None`)* + `Up`/`Down` on keyboard, `D-Pad Left` + `Y`/`B` on controller, or drag the slider directly in the menu.
- **Radio Quick Controls (`Off` / `On`):** Live-rebindable **Skip Track** *(default `]`)* and **Quick Mute** *(default `[`)* hotkeys with an optional 2-way `Notifications` toggle.

---

## 4. Vehicle Systems

- **Auto-Close Convertible Roof in Rain (`Off` / `Immersive` / `Free`):** Automatically raises a lowered convertible top when rain begins at city speeds, paired with a conditional 15-theme Convertible Roof telltale on Land Dash Warnings (which also tracks manual vanilla roof toggles).
- **One-Button Boat Anchor (`Off` / `On`):** Assign a quick helm hotkey to drop or weigh anchor (`SET_BOAT_ANCHOR`), making the 15-theme Sea Anchor indicator interactive.
- **Searchlight & Auxiliary / Flood Lights (`Off` / `On`):** Optional direct hotkeys (`None` by default, live-rebindable) for helicopter & cruiser **Searchlights** and **Auxiliary / Undercarriage / Roof Flood Lights**, paired with live conditional `SPOT` & `FLOOD` telltales on Helicopter Caution and Emergency Patrol Warning panels.

---

## 5. Emergency & Rail

### Emergency Code 2/3 & Make Way (`Off` / `On`)
When **Off**, emergency sirens stay 100% vanilla and the Emergency HUD displays a clean `STANDBY` / `SIREN ON`. When **On**, your existing horn button (`LS` / `E`) gains full pursuit control with zero extra keybinds:
- **Single Tap:** Toggle `OFF ↔ CODE 3` *(lights + full siren + full traffic parting & intersection halts)*.
- **Double-Tap:** Toggle silent lights-only **`CODE 2`** *(smooth same-lane traffic yielding)*.
- **Hold in `CODE 2`:** Momentary Code 3 siren burst.
- **Hold in `OFF`:** Normal air horn.

### Railroad Engineer — Driveable Trains (`Off` / `On`)
Take command of ambient trains with weighty locomotive physics and zero external audio files:
- **Board / Exit:** Hold Enter Vehicle (`F` / `Y`) near a slow/stopped train (or while riding on its roof matching speed; ground hijacks of speeding trains `> 18 km/h` are safely blocked).
- **Throttle & Target Speed:** `W`/`RT` and `S`/`LT` step your target speed (`0–126 km/h` / `0–78 mph`) shown live by the yellow setpoint bug on your Locomotive Cab cluster.
- **Emergency Air-Brake:** Hold **`Space` / `A`** *(rebindable)* for full pneumatic braking with built-in Westinghouse air-dump & steel rail-screech audio.
- **Reverser & Whistle:** Tap **`R` / `X`** *(rebindable)* for `FWD / REV`, and press **`H` / `LS`** for the Locomotive Whistle.
- **Clean Cleanup:** Forced AI station stops are disabled while you drive, and once you walk `> 65m` clear of an abandoned train, the NPC engineer automatically resumes and pulls it smoothly down the line. *(Rail crossings and drawbridges remain on the game's automated schedules.)*

---

*[← Back to Main README](../README.md) · Next: [Troubleshooting & Compatibility →](TROUBLESHOOTING.md)*
