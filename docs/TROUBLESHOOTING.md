# Troubleshooting & Compatibility

*[← Back to Main README](../README.md) · [Cockpits & Themes Gallery](COCKPITS-AND-THEMES.md) · [Customization & Editor Guide](CUSTOMIZATION-GUIDE.md) · [Immersion & Quick Nav Guide](IMMERSION-AND-NAV-GUIDE.md)*

---

## Requirements & Verified Environments

- **Target Build:** Build `1.0.2.1` on Windows x64.
- **Plugin Host:** Standard `.asi` plugin for **VISE / ViceHook** (port-agnostic — no launcher-specific features required).
- **Recommended VISE Version:** **VISE `v0.9.8+` (`ABI 1.10`)** for native in-process DX12 rendering (with automatic **HDR10 / scRGB** compositing and zero Frame Generation stutter) and Multi-Stop Secondary Quick Nav routing. Older setups gracefully fall back automatically.
- **Verified On:** `larp-more-better v0.9.1` native runtime + `VISE v1.1.0+` / `v1.2.x`, as well as legacy `v0.8.1` hosted + `VISE v0.9.8+`.
- **Controllers:** Full **XInput** and **DualSense / DualShock** live telemetry, menu navigation, and custom 1–2 button controller combos via SDL3 + XInput.

---

## Common Questions & Quick Fixes

### `PageDown` or `PageUp` Doesn't Open the Menu (or Conflicts With Another Mod)
- Open **`Quick Menu -> System -> Controls & Keybinds`** to rebind either menu key live in-game — or assign an optional **1–2 button controller combo** (no `.ini` editing needed).
- Built-in **Wheel-Hold Combo Guarding** ensures 2-button controller combos (such as `RB + D-Pad Left`) never hijack held game wheels (`D-Pad Left` Radio Wheel, `LB` Weapon Wheel, or `D-Pad Down` Wheel).
- If you cannot open the menu initially because `PageDown` is bound elsewhere, open `plugins\1World-Dashboard.ini` in Notepad and change `QuickMenuKey=` to another virtual-key code (for example `118` for `F7` or `45` for `Insert`).

### Camera or Controls Behave Oddly on an Alternate Runner / External M&K Mod
- Open **`Quick Menu -> System -> Controls & Keybinds`** and toggle **`Block Controls in Menu`** off (or set `BlockGameInput=0` in `1World-Dashboard.ini`).
- Closing the menu always explicitly releases VISE input capture, `ClipCursor`, and Raw Input handoff cleanly, and menu-scoped native blocking prevents `LB` tab switching from drawing a weapon.

### The HUD Disappears When I Alt-Tab, Enter a Mod Shop, or Open the Phone
- **This is intentional!** The dashboard automatically hides whenever the game window loses focus, during pause menus, maps, cutscenes/cinematics, **Auto Repair / Mod Shops**, Phone, weapon/radio wheels, in-vehicle NPC interaction prompts, and optional First-Person view (`Display -> Hide in First Person`). It reappears automatically as soon as you return to driving.
- Remember that **HUDs also hide while you are a passenger** — only active drivers/pilots see the cockpit (unless you open the Quick Menu or Layout Editor, which automatically displays a live preview).

### Overlay Flickering or Missing on Older Non-VISE Setups
- On VISE `v0.9.8+`, native in-process DX12 rendering runs automatically with zero external windows.
- If you are running an older standalone ViceHook build without VISE's in-process DX12 hook, open `plugins\1World-Dashboard.ini` and set `InProcessOverlay=0` to force the external overlay fallback.

### External Theme DLC Pack Isn't Showing Up
1. Double-check the folder structure sits directly at:
   `plugins\1World-Dashboard-Themes\<YourPackFolder>\pack.json` *(not nested an extra folder deep, and not named `pack.json.txt`)*.
2. Click **`Quick Menu -> System -> Appearance & Theme Packs -> Reload Theme Packs`** in-game.
3. Open **`plugins\1World-Dashboard.log`** in Notepad and search for **`ThemeDLC`** — any JSON syntax error or missing PNG path is printed with its exact filename, line number, and column!

### Preserving Your Settings When Updating or Backing Up
All player configuration lives neatly in four small `.ini` files inside your `plugins\` folder:
- `1World-Dashboard.ini` — Core settings, `Profiles`, Menu Theme, Keybinds, and Immersion preferences.
- `1World-Dashboard-Presets.ini` — Optional 18-class `Presets` layouts.
- `1World-Dashboard-Garage.ini` — Per-owned-vehicle `My Garage` overrides.
- `1World-Dashboard-Odometer.ini` — Persistent per-vehicle odometer mileage.

Replacing only `1World-Dashboard.asi` keeps every single one of those files intact.

---

## Still Stuck? Report a Bug

Please open an issue on **[GitHub Issues](https://github.com/1World-Studios/1World-Dashboard/issues)** and include:
1. Your runtime/runner and VISE/ViceHook version.
2. Whether you are using Keyboard & Mouse or Controller (and any external M&K control mod).
3. Your **`plugins\1World-Dashboard.log`** file — it contains safe diagnostic details with zero personal data.

---

*[← Back to Main README](../README.md)*
