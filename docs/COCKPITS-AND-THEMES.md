# Cockpits & 15 Core Themes Gallery

*[← Back to Main README](../README.md) · [Customization & Editor Guide](CUSTOMIZATION-GUIDE.md) · [Immersion & Quick Nav Guide](IMMERSION-AND-NAV-GUIDE.md) · [Troubleshooting](TROUBLESHOOTING.md)*

---

**1World-Dashboard** automatically recognizes what you are driving or piloting and switches to one of **8 purpose-built vehicle cockpits** — each crafted from the ground up in **15 structurally unique Core themes** (plus any external Theme DLC Packs you install) across both **Analog** and **Digital** styles.

Every speedometer dial range fits itself automatically to whatever vehicle you step into (from a `150 km/h` utility truck or `130 km/h` freight locomotive to a `360 km/h` supercar or `1,000+` jet) and even grows smoothly on the fly if nitrous or tuning pushes past the ceiling.

---

## All 8 Dedicated Vehicle Cockpits (In-Game Screenshots & Modules)

### 1. Land Vehicles — Petrol & Auto-Detected EV Split

Classic petrol gauges for combustion cars, automatically swapping to a dedicated **EV Power / Regen `kW` & Battery SOC** cluster whenever you enter an electric vehicle.

<p align="center">
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/Gas-Digital-v2.jpg" alt="Land Petrol Digital Dashboard" width="49%" />
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/Gas-Analog-v2.jpg" alt="Land Petrol Analog Dashboard" width="49%" />
</p>

<p align="center">
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/EV-Digital-v2.jpg" alt="Land EV Digital Dashboard" width="49%" />
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/EV-Analog-v2.jpg" alt="Land EV Analog Dashboard" width="49%" />
</p>

- **Primary Speed Cluster (Petrol & Dedicated EV):**
  - *Petrol:* Speed (`KM/H` or `MPH`), RPM & redline, gear, fuel, engine health, conditional nitrous, and live throttle & brake/handbrake pressure gauges (supports XInput, DualSense, DualShock, non-XInput controllers, and custom keybinds).
  - *Electric Vehicles:* Dedicated bidirectional **Power / Regen `kW`** meter, **`P / R / N / D`** drive selector, **Battery `%` SOC**, and **`EV READY`** feedback (configurable under `Display -> EV Cluster Mode`: `Off`, `Auto`, or `Always`).
- **Dash Warnings:** Automotive ISO telltales for all 4 headlight modes (`Off`, `Low Beam` green, `High Beam` blue, `Auto` yellow), Parking Brake (`P`), Door Lock / Ajar, TPMS Tire Pressure, and a conditional **Convertible Roof** indicator (`TOP OPEN` / `MOVING`) on convertibles.
- **Speed Limit, Perf & Trip Computer Pro:** Live road speed limit sign (highlights when speeding), cumulative odometer (saved per owned vehicle in `1World-Dashboard-Odometer.ini`; session-only for NPC cars), lateral G-load / slip, and optional 3-page **Trip Computer Pro** (`ODO` -> `AVG / TIME` -> `RNG / ETA`).
- **Infotainment Bar:** Always-on **Live Radio Station** above scrolling **`ARTIST - Song`** across all **1,695** localized tracks (falling back cleanly to station name during DJ talk or `RADIO OFF`), in-game clock, compass heading, and ambient temperature (`115%` default scale for crisp 1440p/4K readability).
- **GPS Nav Bar:** Turn-by-turn maneuver guidance (`CONTINUE STRAIGHT` on long highway stretches switching cleanly to exact turn/exit callouts within `500–650 m`), live active-leg **ETA** and multi-stop counter (`STOP 1/3`, `PIT STOP`, or `DEST`), and bespoke per-theme **Drive Assist** integration (Classic Cruise, Smart Cruise, and Autopilot). *(Tip: disable the game's native GPS bar in `Settings -> UI` to use this cleanly in its place.)*

---

### 2. Sea Vehicles — Boats & Watercraft

Nautical knot logs, marine throttle/trim helm quadrants, rotating compass & live heel inclinometer, scrolling seabed depth sonar with shallow-water alerts, and live helm switches.

<p align="center">
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/Boat-Digital-v2.jpg" alt="Sea Digital Dashboard" width="49%" />
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/Boat-Analog-v2.jpg" alt="Sea Analog Dashboard" width="49%" />
</p>

- **Marine Knot Log & Propulsion:** Nautical speed log (`Knots` default, or match Land units), propeller RPM, throttle & trim lever quadrants, and Fuel, Engine, and Hull integrity meters.
- **Marine Compass & Heel:** Rotating compass rose / heading tape with live boat heel (list) inclinometer.
- **Depth Sounder & Conditions:** Scrolling seabed depth sonar contour / fathometer with shallow-water alerts, wave swell height, and wind speed.
- **Helm Controls:** Live **Anchor** (`Anchored` / `Anchor`, interactive when One-Button Boat Anchor is enabled) and **Engine** (`On` / `Off`) marine helm switches.
- **Infotainment Bar:** Shared live radio track, clock, compass, and temperature.

---

### 3. Planes — Fixed-Wing Aircraft

Aviation instrumentation with V-speed `KIAS` airspeed, live pitch/roll Artificial Horizon, Altimeter & VSI, HSI heading tape, 3-Green landing gear, and transparent collimated fighter HUDs on `Street Scene` & `Tactical MIL` Digital.

<p align="center">
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/Plane-Digital-v2.jpg" alt="Plane Digital Dashboard" width="49%" />
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/Plane-Analog-v2.jpg" alt="Plane Analog Dashboard" width="49%" />
</p>

- **Airspeed Indicator (`KIAS`):** Aviation ASI dial with V-speed color arcs (Analog) or vertical scrolling glass-cockpit / transparent collimated fighter HUD `KIAS` tape (Digital).
- **Artificial Horizon (`ADI`):** Live pitch & roll gyro horizon (Analog) or glass-cockpit / synthwave CRT / transparent collimated fighter HUD pitch ladder (Digital).
- **Altimeter & VSI:** Dual-hand Altimeter + VSI dial (Analog) or vertical scrolling Altitude tape (`ASL` + Radar `AGL`) with VSI climb/sink scale and `PULL UP` alerts (Digital).
- **Heading Tape / HSI:** Aviation HSI compass rose (Analog) or top scrolling heading tape with wind readout (Digital).
- **Master Caution & EICAS:** 3-Green Landing Gear (`L N R`), Fuel / Engine / Airframe health meters, and `PULL UP` / `STALL` / `LOW FUEL` master warning annunciators.
- **Infotainment Bar:** Shared live radio track, clock, compass, and temperature.

---

### 4. Helicopters — Dedicated Rotorcraft Cockpit

Split cleanly from fixed-wing planes with Main Rotor `NR%` / Torque / Collective, a live **2D Hover & Drift Vector Scope**, Radar `AGL` altimeter, and Main/Tail Rotor health + lighting cautions.

<p align="center">
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/Heli-Digital-v2.jpg" alt="Helicopter Digital Dashboard" width="49%" />
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/Heli-Analog-v2.jpg" alt="Helicopter Analog Dashboard" width="49%" />
</p>

- **Rotor & Torque Cluster:** Live **Main Rotor `NR%`**, **Torque `%`**, **Collective `%`**, and **`KIAS`**.
- **2D Hover & Drift Vector Scope:** Real-time forward/lateral horizontal drift scope (`FWD` / `LAT` velocity vector + Radar `AGL`), featuring transparent collimated gunship hover HUDs in `Street Scene` & `Tactical MIL` Digital and a 3D synthwave perspective drift grid in `Coastline` Digital.
- **Radar `AGL` / `ASL` Altimeter & VSI:** Aviation altimeter and vertical speed indicator tuned for low-altitude rotorcraft flight.
- **Heading & Wind:** Aviation HSI compass rose or scrolling heading tape with live wind speed.
- **Rotorcraft Caution Panel:** `LOW NR`, `LOW ALT`, `ENG`, and `TRQ` master cautions paired with **Fuel**, **Main Rotor**, and **Tail Rotor** health meters — plus conditional **Searchlight (`SPOT`)** and **Auxiliary / Flood Lights (`FLOOD`)** indicators on equipped rotorcraft.
- **Infotainment Bar:** Shared live radio track, clock, compass, and temperature.

---

### 5. Motorcycles — Dedicated Rider Cockpit

High-revving **14,000 RPM** superbike handlebar cluster with shift lights, a live tilting **Lean Angle & Wheelie Pitch** inclinometer (with peak L/R lean tracking), and compact front/rear tire warnings.

<p align="center">
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/Moto-Digital-v2.jpg" alt="Motorcycle Digital Dashboard" width="49%" />
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/Moto-Analog-v2.jpg" alt="Motorcycle Analog Dashboard" width="49%" />
</p>

- **Moto Speed & 14k Shift Cluster:** High-revving **14,000 RPM** superbike tachometer with shift lights, speed, gear, throttle/brake pressure, fuel, and engine health.
- **Lean Angle & Wheelie Module:** Live tilting bike silhouette and roll inclinometer (`L`/`R` lean degrees + session peak lean + lateral G-load) paired with live **Wheelie / Stoppie** pitch readout.
- **Rider Warnings:** Motorcycle-specific telltale strip for Headlights, **Front & Rear Tire** pressure/burst status, Engine, and Low Fuel (zero car door or handbrake clutter).
- **Speed Limit & Trip Pro, GPS Nav Bar & Infotainment Bar:** Shared road navigation and trip suite.

---

### 6. Commercial — Heavy Rigs, Semis & Tow Trucks

Low-RPM `0–3,000 RPM` heavy diesel tachometer with eco-torque band, dedicated `0–120 PSI` Air-Brake gauge, and a live tilting rig silhouette tracking **Road Grade `%`** slope and **Trailer / Tow Hitch Lock**.

<p align="center">
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/Commercial-Digital-v2.jpg" alt="Commercial Digital Dashboard" width="49%" />
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/Commercial-Analog-v2.jpg" alt="Commercial Analog Dashboard" width="49%" />
</p>

- **Diesel Speed, Low-RPM Tach & Air-Brake Cluster:** Authentic `0–3,000 RPM` heavy diesel tachometer with green eco-torque band, live `0–120 PSI` Air-Brake pressure gauge, speed, heavy gear, fuel, and engine health.
- **Trailer / Tow Hitch & Road Grade `%`:** Live tilting semi-rig / tow-truck silhouette showing real-time uphill/downhill **Road Grade `%`** plus live **Trailer / Tow Hitch Locked** status.
- **Heavy Rig Warnings:** Dedicated `TRAILER`, `P-BRK`, `LIGHTS`, `ENG`, `FUEL`, and `TYRE` annunciator strip.
- **Speed Limit & Trip Pro, GPS Nav Bar & Infotainment Bar:** Shared highway navigation and trip suite.

---

### 7. Emergency — Police, EMS & Fire Pursuit Cockpit

High-contrast pursuit gauges with live **Peak Speed Capture**, animated lightbar strobe, conditional Searchlight readout, and either a clean vanilla **`STANDBY` / `SIREN ON`** display (default) or full **Code 2 / Code 3 & Make Way** telemetry.

<p align="center">
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/Emergency-Digital-v2.jpg" alt="Emergency Digital Dashboard" width="49%" />
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/Emergency-Analog-v2.jpg" alt="Emergency Analog Dashboard" width="49%" />
</p>

- **Pursuit Speed, RPM & Peak Capture Cluster:** High-contrast pursuit speedometer & tach with live **Peak Pursuit Speed Capture**, gear, fuel, engine health, and active pursuit accents.
- **Siren & Make Way Module:** Shows a clean `STANDBY` / `SIREN ON` (`BEACON`) status on vanilla sirens, or expands to live `STANDBY` / `CODE 2` / `CODE 3` status, animated dual-zone red/blue strobe, live **Make Way Yielding Vehicle Counter**, and 3-lane highway parting view when enabled.
- **Patrol Warnings:** Dedicated `SIREN`, `CODE 2/3`, `SPOT` *(conditional)*, `LIGHTS`, `BRAKE`, `ENG`, and `FUEL` annunciator strip.
- **Speed Limit & Trip Pro, GPS Nav Bar & Infotainment Bar:** Shared pursuit navigation and trip suite.

---

### 8. Trains — Dedicated Locomotive Cab Cockpit

Full 4-zone **Locomotive Control Stands** (mechanical throttle notch gate, railway tachograph dome / ETCS DMI + target speed bug, Westinghouse `0–90 PSI` manometer, and `FWD/N/REV` reverser) paired with our optional native **Railroad Engineer** module.

<p align="center">
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/Train-Digital-v2.jpg" alt="Train Digital Dashboard" width="49%" />
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/Train-Analog-v2.jpg" alt="Train Analog Dashboard" width="49%" />
</p>

- **Loco Speed, Notch Gate & Westinghouse Air-Brake (`0–90 PSI`):** Live speed, yellow target-speed setpoint bug, mechanical throttle notch (`N8..N1 / IDLE / BRK / EMER`), `FWD / N / REV` reverser, and brake-pipe pressure manometer.
- **Consist, Track Grade `%` & 3-Lens Railway Signal Mast:** Live tilting locomotive & trailing consist silhouette with carriage count, real-time track grade `%`, and a 3-lens signal mast reacting live to cab state (`CLEAR LINE`, `SERV BRAKE` / `REVERSE LINE`, `E-BRAKE HOLD`).
- **Cab Signal Annunciators:** Dedicated `E-BRK`, `HORN`, `REV`, `BRK`, and `AIR` locomotive warning strip.
- **Infotainment Bar:** Shared live radio track, clock, compass, and temperature.

---

## The 15 Built-In Core HUD Themes

Every theme below works in **both Analog and Digital** across all 8 vehicle domains + EV + GPS Drive Assist, scales cleanly from `20%` translucent glass to `100%` solid, and even has its own **1-to-1 matching Frosted-Glass Menu Theme** inside the `HUD Styles` pack!

| # | Theme | Era / Aesthetic | Analog & Digital Identity |
| :---: | :--- | :--- | :--- |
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

---

*[← Back to Main README](../README.md) · Next: [Customization, Layout Editor & DLC Guide →](CUSTOMIZATION-GUIDE.md)*
