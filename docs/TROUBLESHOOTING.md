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
- `1World-Dashboard` intentionally **never** calls `RegisterRawInputDevices()` so third-party Keyboard & Mouse mods (such as `jf-pc-native-controls` or TrueKeys) never lose Raw Input capture when closing menus.
- **Note on Alt-Tab / Native Raw Input Mouse-Look:** On native `0.9.x` builds running a dedicated Raw Input mouse-look thread, waking mouse-look outside a menu (or Alt-Tabbing out and back into the game) can allow the background camera to follow mouse movement while a menu is open. All clicks, widget dragging, console text highlighting, and keyboard input inside the menu continue working normally; this is an intentional safety tradeoff to keep third-party M&K mods 100% intact.

### Built-In 1World Diagnostic Console (`~` / Tilde) & Standalone `x3Console.dll` Compatibility
- Press **`~` (Tilde)** anytime in-game to open the frosted-glass **1World Diagnostic Console** (zero CPU/GPU overhead when closed).
- **Quick Bug Reporting:** Click **`Copy Errors`** to copy only warnings/errors straight to your clipboard, click **`Copy Log`** for the full session log, or click-and-drag across any lines to highlight text character-by-character and press **`Ctrl+C`**.
- **Customizing the Console:** Click **`Settings ▾`** inside the console to pick an independent **Theme Pack** & **Theme** (`1World Originals`, `HUD Styles`, or installed DLC packs), adjust **Height (`20%–100%`)**, **Text Size**, **Opacity**, **Debug Lines**, or rebind the **`~`** toggle key (saved to `plugins\1World-Console.ini`).
- **Want All-Mods Logging? (`x3Console.dll` Auto-Interop):** Our built-in console is adapted from **Alexr03's** MIT-licensed `x3Console` specifically for 1World Studios mods. If you install standalone **[x3Console.dll](https://github.com/Alexr03/x3Console)** to log every third-party mod in your game, `1World-Dashboard` automatically detects it, pauses its built-in console with zero hotkey conflict, and forwards all ANSI-colored logs, commands (`reload`, `status`, `menu`, `update`), and action buttons directly into `x3Console` automatically.
- **Disk Space Protection:** `plugins\1World-Dashboard.log` enforces an automatic **256 KB rolling cap**, trimming the oldest entries cleanly so log files never grow unbounded over time.

### The HUD Disappears When I Alt-Tab, Enter a Mod Shop, or Open the Phone
- **This is intentional!** The dashboard automatically hides whenever the game window loses focus, during pause menus, maps, cutscenes/cinematics, **Auto Repair / Mod Shops**, Phone, weapon/radio wheels, in-vehicle NPC interaction prompts, and optional First-Person view (`Display -> Hide in First Person`). It reappears automatically as soon as you return to driving.
- Remember that **HUDs also hide while you are a passenger** — only active drivers/pilots see the cockpit (unless you open the Quick Menu or Layout Editor, which automatically displays a live preview).

### Overlay Flickering or Missing on Older Non-VISE Setups
- On VISE `v0.9.8+`, native in-process DX12 rendering runs automatically with zero external windows.
- If you are running an older standalone ViceHook build without VISE's in-process DX12 hook, open `plugins\1World-Dashboard.ini` and set `InProcessOverlay=0` to force the external overlay fallback.

### External Theme DLC Pack Isn't Showing Up
1. Double-check the folder structure sits directly at:
   `plugins\1World-Themes\<YourPackFolder>\pack.json` *(not nested an extra folder deep, and not named `pack.json.txt`)*.
2. Click **`Quick Menu -> System -> Appearance & Theme Packs -> Reload Theme Packs`** in-game.
3. Press **`~` (Tilde)** in-game (or open **`plugins\1World-Dashboard.log`** in Notepad) and check **`ThemeDLC`** lines — any JSON syntax error or missing PNG path is printed with its exact filename, line number, column, and plain-English fix hint!

### Preserving Your Settings When Updating or Backing Up
All player configuration lives neatly in small `.ini` files inside your `plugins\` folder:
- `1World-Dashboard.ini` — Core settings, `Profiles`, Menu Theme, Keybinds, and Immersion preferences.
- `1World-Dashboard-Presets.ini` — Optional 18-class `Presets` layouts.
- `1World-Dashboard-Garage.ini` — Per-owned-vehicle `My Garage` overrides.
- `1World-Dashboard-Snapshots.ini` — 5 Full-Suite Saved Layout Snapshot Slots.
- `1World-Dashboard-Odometer.ini` — Persistent per-vehicle odometer mileage.
- `1World-Console.ini` — Independent Diagnostic Console hotkey, theme, height, font size, and opacity.

Replacing only `1World-Dashboard.asi` keeps every single one of those files intact.

---

## Still Stuck? Report a Bug

Please open an issue on **[GitHub Issues](https://github.com/1World-Studios/1World-Dashboard/issues)** and include:
1. Your runtime/runner and VISE/ViceHook version.
2. Whether you are using Keyboard & Mouse or Controller (and any external M&K control mod).
3. Your diagnostic log — simply press **`~` (Tilde)** in-game and click **`Copy Errors`** or **`Copy Log`** (or attach **`plugins\1World-Dashboard.log`**); it contains safe diagnostic details with zero personal data.

---

*[← Back to Main README](../README.md)*
