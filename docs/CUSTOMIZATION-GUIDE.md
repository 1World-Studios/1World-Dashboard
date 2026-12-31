# Customization, Layout Editor & Theme DLC Guide

*[← Back to Main README](../README.md) · [Cockpits & Themes Gallery](COCKPITS-AND-THEMES.md) · [Immersion & Quick Nav Guide](IMMERSION-AND-NAV-GUIDE.md) · [Troubleshooting](TROUBLESHOOTING.md)*

---

**1World-Dashboard** is built to scale with how you play. You can make a quick tweak in ten seconds, or customize every single vehicle class and owned car in your garage — all live in-game without touching a single `.ini` file.

---

## Opening & Navigating the 5-Tab Quick Menu

Press **`PageDown`** anytime in-game *(even on foot!)* to open the Quick Menu. Your active dashboard automatically renders a **live interactive preview** on screen whenever the Quick Menu or Layout Editor is open.

- **Switch Tabs:** `Q` / `E`, Controller `LB` / `RB`, or click any tab along the top.
- **Navigate & Adjust:** Arrow Keys / D-Pad / Left Stick, Mouse Click & Drag on sliders, or click directly on any segmented pill (`Off | On`, `KM/H | MPH`, `Off | Immersive | Free`).
- **Plain-English Info Cards:** Press **`I`** / **`Y`** or click the small **`[i]`** button next to a setting to read an in-game explanation of what it does.
- **Back / Close:** Press `Esc` / `B` / Right-Click to step back out of a sub-page, or `PageDown` to close cleanly. Re-opening the menu always returns to the top page automatically.

### What Each Tab Does

| Tab | What Lives Here |
| :--- | :--- |
| **`Profiles`** *(or `Presets`)* | Master HUD On/Off, **Class Presets Mode** switcher, **`Curated Styles & Saved Slots`** *(1-click Showcase, Reset All & 5 Snapshot Slots)*, 8-domain **Vehicle Profile** selector *(or 18 live-previewed Class Presets)*, **Edit Layout (`Drag & Grid >`)**, and **Reset Defaults**. |
| **`My Garage`** | Always-available list of every vehicle you own or store in garages across playable characters — give any specific owned car its own bespoke dashboard. |
| **`Display`** | Clickable segmented pills for **Land Speed Units** (`KM/H | MPH`), **Sea & Air Units** (`KTS / FT | Match Land`), **Hide in First Person**, **Show Nitro Only If Fitted**, and **EV Cluster Mode** (`Off | Auto | Always`). *(The HUD automatically hides in cutscenes & cinematics.)* |
| **`Immersion`** | 5 spacious category hubs (*Driving & Assist*, *Navigation & Trip*, *Radio & Media*, *Vehicle Systems*, *Emergency & Rail*) — see the [Immersion & Quick Nav Guide](IMMERSION-AND-NAV-GUIDE.md). |
| **`System`** | Centered **Hero Version Stamp** above 3 category hubs: **`Appearance & Theme Packs`** *(Menu Themes & Hot-Reload)*, **`Controls & Keybinds`** *(hotkeys, controller combos & input blocking)*, and **`Updates & Support`** *(auto-check toggle, GitHub Releases & Bug Reports)*. |

---

## Three Layers of Dashboard Customization

You never have to choose between simplicity and depth — all three layers work together cleanly:

### Layer 1: Classic `Profiles` (Default Out of the Box)
Works immediately on install with **8 independent vehicle profiles** (*Land*, *Sea*, *Planes*, *Helicopters*, *Motorcycles*, *Commercial*, *Emergency*, *Trains*). Pick any domain in `Profiles` and click **`Drag & Grid >`** to move, resize, hide, or restyle its modules.

### Layer 2: `Vehicle Class Presets` (Optional — 18 Classes)
Want rusted beaters to automatically run `Rustbelt`, Muscle cars to run `Retro Chrome`, JDM sports cars to run `Tokyo 88`, Off-Road trucks to run `Outback`, Supercars to run `Corsa` or `Apex F1`, and aircraft to run `Tactical MIL`?

1. Open **`Profiles`** and click **`Class Presets Mode -> Enable Mode >`**.
2. Confirm the quick explanation popup *(check "Do not show this again" if you like)*. The `Profiles` tab seamlessly becomes **`Presets`**.
3. You'll see a live **`CURRENT VEHICLE`** strip at the top (with a **`LIVE`** badge highlighting your current class) and a scrollable list of all **18 vehicle classes** (`Super`, `Sports`, `Sports Classics`, `Muscle`, `Coupes`, `Sedans`, `Compacts`, `SUVs`, `Off-Road`, `Vans`, `Utility`, `Motorcycles`, `Commercial`, `Emergency`, `Sea`, `Planes`, `Helicopters`, and `Trains`; EVs share their car's class preset while rendering the EV cluster).
4. Hovering or scrolling across any row **live-previews that class's cockpit in real time** behind the menu, and each row has inline **`On/Off`**, **`Edit`**, and **`Reset`** controls.
5. **100% Reversible:** Class Presets save to their own separate `1World-Dashboard-Presets.ini`. Turning Class Presets back **Off** restores your classic `Profiles` setup immediately without losing your saved class presets.

### Curated Showcase & 5 Saved Layout Snapshot Slots (`Profiles` or `Presets` -> `Curated Styles & Saved Slots`)
Want every vehicle type or car class to look distinct immediately without manually configuring 18 dashboards one by one — or want to safely test new setups and swap back anytime?

- **1-Click `Apply Curated Showcase`:** Instantly applies hand-crafted, zero-overlap **safe-zone layouts** (clearing the bottom-left minimap, **bottom-right phone text notifications**, top-left vitals, and top-right cash HUD) with authentic Analog / Digital / Hybrid mixes tailored to each vehicle:
  - In **`Profiles` Mode:** Styles all **8 Domains** in **8 completely unique Core themes** (zero repeats).
  - In **`Presets` Mode:** Styles all **18 Classes** showcasing **all 15 Core themes** (max 2× each, never 3×) across 4 distinct Land cockpit layouts plus custom non-Land suites.
- **1-Click `Reset All to Clean Default`:** Restores all 8 Domains or all 18 Classes back to clean monochrome Default.
- **5 Saved Layout Snapshot Slots (`1World-Dashboard-Snapshots.ini`):** Click **`Save`**, **`Load`**, or **`Delete`** on any of the 5 slots to back up and restore **BOTH** all 8 Profiles AND all 11 Land Class Presets together with one click (no typing required).
- **2-Step Overwrite Protection & `My Garage` Safety:** Every destructive action opens a frosted-glass confirmation modal (defaulting safely to **`Cancel`**) reminding you that **`My Garage`** per-car overrides are **never** touched or overwritten.

### Layer 3: `My Garage` (Always Available — Per-Owned-Vehicle Overrides)
Want one specific car you own to have a completely unique dashboard without affecting random NPC cars of the exact same model?

1. Open the **`My Garage`** tab — it automatically lists every owned and garaged vehicle across all playable characters (displaying all 327 build `1.0.2.1` model names, license plates, class/EV tags, `Active` / `Garaged` status, and a **`LIVE`** badge when you are seated in it).
2. Duplicate models number naturally (`Sultan`, `2 Sultan`, `3 Sultan`) and are tracked independently by their unique persistent ID.
3. Every car inherits your Profile or Class Preset (`Default`) until you click **`Edit`**, which clones its current setup into the Layout Editor (`CURRENTLY EDITING: <VEHICLE> [<PLATE>] (MY GARAGE)`). Scrolling the list previews each car's dashboard live on screen.
4. Click **`Reset`** *(or press `Del` / `X`)* anytime to clear that car's custom override from `1World-Dashboard-Garage.ini` and return it to Profile/Preset inheritance. Reloading an earlier save restores sold-car overrides cleanly!

---

## Using the Draggable `940px` Layout Editor (`128x72` Grid)

All visual styling — moving widgets, resizing, opacity, Analog/Digital switching, Theme Pack & Theme selection, and hiding widgets — happens live inside the interactive **Layout Editor** so you see every change directly on your screen.

- **Move the Toolbar Out of Your Way:** Click and drag the top header strip of the `940px` toolbar to place it anywhere on screen while positioning widgets near the top edge!
- **Safe Single-Widget Default (`[A] Scope: One`):** Every time you open the Layout Editor, **`[A]`** resets safely to **`One`** so scrolling themes or styles only edits the currently selected widget — click **`[A]`** (or press `A`) to switch to **`All`** whenever you want to restyle the entire dashboard at once.

### Layout Editor Controls Cheat Sheet

| Input / Chip | What It Does |
| :--- | :--- |
| **Left-Click & Drag Widget** | Select and move any widget on the `128x72` grid *(hold `Shift` or toggle `G` for snap)* |
| **Mouse Scroll Wheel** | Adjusts whichever Row 1 mode chip is currently active (`R`, `O`, `S`, `P`, or `T`) |
| **`[R]` Scale** | Resize the selected widget (`50%`–`220%`) |
| **`[O]` Opacity** | Adjust background glass opacity (`20%` translucent glass to `100%` solid) |
| **`[S]` Style** | Switch between **Analog** and **Digital** *(honors `[A]` One / All)* |
| **`[P]` Pack** | Switch between `1World Core` and installed DLC packs *(only appears when `1+` HUD DLC packs are installed; honors `[A]` One / All)* |
| **`[T]` Theme** | Cycle themes inside the active pack with live color-swatch dot & `(X/M)` counter *(honors `[A]` One / All)* |
| **`[A]` Scope** | Toggle `One` *(selected widget only — default on open)* vs. `All` *(whole cockpit)* |
| **`[V]` Profile / Preset** | Cycle across all **8 Domains** in `Profiles` mode, or all **18 Classes** in `Presets` mode *(hold `Shift` to step backward; locked to the chosen car in `My Garage`)* |
| **`[G]` Grid Snap** | Toggle pixel-flush `128x72` grid snapping |
| **`[X]` Hide Widget** | Hide or restore the currently selected widget |
| **`[F]` Show Hidden** | Show or hide translucent ghost outlines for hidden widgets so you can click to restore them |
| **`Tab` / Controller `X`** | Cycle to the next widget |
| **`Esc` / `Enter` / `B` / Right-Click / `DONE`** | Save and return to the Quick Menu |

---

## Customizing Your Frosted-Glass Menu Theme

Open **`PageDown -> System -> Appearance & Theme Packs`**:

1. **`Menu Theme Pack`:** Switch cleanly between:
   - **`1World Originals`** — 6 signature defaults (`Sunset Glass`, `Coastal Mist`, `Art Deco`, `Midnight Neon`, `Carbon Sport`, `Frost Clear`).
   - **`HUD Styles`** — 15 glass skins matched 1-to-1 to every Core HUD theme (`Default` through `Tokyo 88`).
   - **Installed DLC Packs** — any external pack containing `"menuThemes"` (such as `Starter DLC` with `Brass Salon` and `Holo Glass`).
2. **`Menu Theme`:** Cycle skins inside the chosen pack — the Quick Menu, Quick Nav, Draggable Layout Editor Toolbar, Info Cards, Floating Capsules, and your **faceted frosted-glass pointer cursor** update live immediately!

---

## External Theme DLC Packs (Installing & Creating Your Own)

Want more HUD themes, a matching menu skin, or a one-of-a-kind dashboard built just for your own personal playthrough? **You do not need to know how to code.**

- **Installing Any Pack:** Drop the pack folder into `plugins\1World-Themes\<PackFolder>\pack.json` and click **`System -> Appearance & Theme Packs -> Reload Theme Packs`** *(legacy `1World-Dashboard-Themes\` folders also stay auto-detected)*.
- **Cross-Pack Mixing:** Mix `1World Core` and multiple DLC packs widget-by-widget on the same vehicle!
- **Safe Uninstall:** Deleting a DLC pack folder never corrupts your `.ini`, `Presets.ini`, or `Garage.ini` files — affected widgets smoothly fall back to `1World Core` (and uninstalled DLC menu themes fall back to `Sunset Glass`), restoring automatically if you reinstall the pack later.
- **Create Your Own Pack (Zero C++, Live Hot-Reload):** Visit our open-source companion repository **[github.com/1World-Studios/1World-Dashboard-DLC](https://github.com/1World-Studios/1World-Dashboard-DLC)** for:
  - **`StarterPack v2.1.0`** — Complete playable examples of all 3 creator workflows: `Luxury Brass` (PNG + JSON hybrid HUD), `Holo Vector` (100% Pure JSON Vector HUD), plus `Brass Salon` and `Holo Glass` (Custom DLC Menu & Cursor Themes).
  - **`THEME-CREATOR-GUIDE.md`** — Full beginner-friendly step-by-step tutorial covering transparent PNGs, 18 built-in vector primitives, live telemetry `{tokens}`, custom frosted-glass menus & cursors, and non-locking live in-game Hot-Reload.

---

*[← Back to Main README](../README.md) · Next: [Driving, Immersion & Quick Nav Guide →](IMMERSION-AND-NAV-GUIDE.md)*
