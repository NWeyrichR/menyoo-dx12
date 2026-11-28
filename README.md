<div align="center">

# Menyoo DX12

**The classic Menyoo trainer menu, rebuilt in pure Rust as a native DirectX 12 overlay for the new GTA.**

Same look you know from Menyoo PC on GTA V: the cyan titlebox with its spinning globe glare, Pricedown title, see-through option list, green/red globe toggles and the `1 / 10` footer. It's drawn by its own renderer and runs single-player only.

<br/>

[![Rust 2024](https://img.shields.io/badge/Rust-2024_Edition-f74c00?style=for-the-badge&logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![DirectX 12](https://img.shields.io/badge/DirectX_12-Native_Swapchain-00d4ff?style=for-the-badge&logo=windows&logoColor=white)](docs/INSTALL.md)
[![Schema v11.0](https://img.shields.io/badge/External_Schema-v11.0_(190_RVAs)-ff2e9f?style=for-the-badge)](config/rvas.example.json)
[![Single-player only](https://img.shields.io/badge/Mode-Single--player_only-00e676?style=for-the-badge)](#-disclaimer)

<br/>

<img src="docs/screenshots/in_scene.png" alt="Menyoo DX12 Player Options open over a city skyline at dusk, with the cyan titlebox, globe glare and green/red toggles" width="100%"/>

<sub>Rendered by <code>cargo test readme_gallery</code> straight from the overlay's 1080p canvas, over a procedural backdrop.</sub>

<p>
  <a href="#-the-classic-menyoo-look"><b>Classic Look</b></a> &nbsp;·&nbsp;
  <a href="#-gallery"><b>Gallery</b></a> &nbsp;·&nbsp;
  <a href="#-complete-feature-matrix"><b>Features</b></a> &nbsp;·&nbsp;
  <a href="#-quick-install"><b>Install</b></a> &nbsp;·&nbsp;
  <a href="#-controls--keybinds"><b>Controls</b></a> &nbsp;·&nbsp;
  <a href="#-credits"><b>Credits</b></a>
</p>

</div>

---

## 🎯 The Classic Menyoo Look

Every measurement comes from MAFINS's original [`Menu.cpp`](https://github.com/MAFINS/MenyooSP/blob/master/Solution/source/Menu/Menu.cpp), mapped onto a 1920×1080 canvas, and was checked against in-game screenshots of Menyoo PC.

| Element | Menyoo PC (GTA V) | Menyoo DX12 |
| :--- | :--- | :--- |
| **Panel** | `0.20` wide, centred on `0.16` | 384 px wide, left edge at 115 px |
| **Titlebox** | `Gradient_Nav` in `RGBA(0,255,255,247)` + `MP_MENU_GLARE` | Same colour, wireframe globe glare that slowly turns |
| **Title** | Font 7 (Pricedown), scale `0.75 / 0.62 / 0.51` by length, outlined when white | Pricedown if installed, Impact otherwise, same three sizes |
| **Options** | 14 visible rows of `0.035` (38 px), Font 4 (Chalet Comprimé) at `0.40` | 14 rows × 38 px, Chalet if installed, Bahnschrift otherwise |
| **List background** | `Gradient_Bgd` at `RGBA(10,10,10,200)` | Same, with the world showing through |
| **Selection** | `Gradient_Nav` white @ 211, black text | Same |
| **Submenu arrow** | `"  ~b~>"` in HUD blue | Blue `>` in `(93,182,229)` |
| **Toggles** | `rankglobe_21x21_colour`, green `(102,255,102)` / red `(255,102,102)` | Filled globe oval with grid lines, same colours |
| **Section breaks** | Font 1 (HouseScript), centred | HouseScript if installed, Segoe Script otherwise |
| **Footer** | Titlebox colour, thin white line, `shop_arrows_upANDdown`, `n / total` | Same, outline chevrons only when the list scrolls |
| **Scrolling** | `GTA_MAXOP 14`, `GTA_SCROLLOP 8`, `GTA_BETOP 6` | Same window maths |
| **Shop banners** | Ammu-Nation / Los Santos Customs art above a 22 px stripe | Same layout with built-in banner art |

### Use the real fonts (optional)

GTA's own fonts can't ship with this repo. To get a 1:1 match, drop font files you have into `menyooStuff/Fonts/` and they're picked up on the next launch:

| Slot | Looks for | Falls back to |
| :--- | :--- | :--- |
| Titles (font 7) | `Pricedown Bl`, `Pricedown` ([free from Typodermic](https://typodermicfonts.com/pricedown/)) | Impact |
| Options (font 4) | `Chalet Comprime Cologne`, `Chalet Comprime` | Bahnschrift SemiCondensed |
| Breaks (font 1) | `HouseScript`, `House Script` | Segoe Script |
| Values / count (font 0) | `Chalet London` | Segoe UI |

Fonts installed system-wide work too. Sizes are calibrated per face, so swapping fonts doesn't change the layout.

---

## 🎨 Gallery

### Classic Cyan: Main Menu · Player Options · Ammu-Nation
<div align="center">
  <img src="docs/screenshots/menu_classic.png" alt="Main Menu, Player Options with green and red globe toggles, and Weapon Options under the Ammu-Nation shop banner, all in Menyoo Classic Cyan" width="100%"/>
</div>

### Built-in themes: Elegant Purple · Black & Red · Black & Green
<div align="center">
  <img src="docs/screenshots/menu_themes.png" alt="Vehicle Spawner in Elegant Purple, World Landmarks in Black and Red, and the Themes list in Black and Green" width="100%"/>
</div>

---

## ⚡ Complete Feature Matrix

<details open>
<summary><b>👤 Player Powers, 6-Star Wanted Uncap, Survival Cores &amp; Wardrobe</b></summary>
<br/>

| System | Capabilities |
| :--- | :--- |
| **Wanted & Heat Control** | **True 6-Star Wanted Scale (`0..=6`)** raising native max cap, **Never Wanted**, **Wipe All Crime Heat & ID** (clears wanted, bounty, vehicle heat & blood/dirt), **CCTV / Surveillance Shield**, **No Open-Carry Panic**, **Heat Shield (No Witnesses)**. |
| **Powers & Camera** | **Live Vertical Camera FOV Override (`45°–120°`)**, **FreeCam / No-Clip Flight**, **Breathe Fire**, **Ghost Rider Mode**, **Forcefield Repulse Aura**, **Player Scale (`0.5x–2.0x`)**, **Player Opacity (`0–255`)**, **Super Run / Super Jump / Super Swim**, **Sky-Launch Parachute**, **Scuba / Infinite Breath**, **Drunk Mode**, **Max All Stats**. |
| **Survival & Proofs** | **Invincibility (God Mode)**, granular **Damage Proofs** (Bullet, Fire, Collision, Melee, Explosion, Projectile), **No Ragdoll**, **Seatbelt**, **Ignored By Everyone**, **Infinite Cores / Stamina / Special / Eagle Eye**, **One-Shot NPCs**, **Never Drown**, **Bulletproof Inside Vehicles**. |
| **Wardrobe, Emotes & Cash** | **Animations, Emotes, Moods & Walking Styles**, **6 Per-Slot Wardrobe / Grooming Dials**, Deterministic Outfit Seeds (`0..255`), **Saved Outfits (`menyooStuff/Outfits/*.json`)**, and **Pocket / Wallet / Bank Cash Editor**. |

</details>

<details open>
<summary><b>🏎️ Vehicle Spawner, Menyoo Customs, Extras (1–13), Auto-Pilot &amp; Physics</b></summary>
<br/>

| System | Capabilities |
| :--- | :--- |
| **Spawner & Auto-Pilot** | Live catalog streaming spawner with ground-drop settling, **AI Auto-Pilot Driver** (Drive to Waypoint / Cruise Wander / Speed & Driving Style), **Bodyguard Escort Convoy**, **Keep Spawned Cars**, **Spawn Inside**, Search & Hash64 input. |
| **Menyoo Customs & Neon** | **One-Click Max Upgrade & Repair**, **Per-Channel Underglow Neon (`Left / Right / Front / Back`)**, **Rainbow Paint & Rainbow Neon**, Primary & Secondary RGB, **Custom Plate Tag**, **Symmetrical Toggle Mods (incl. Subwoofer Mod 25)**, **Vehicle Extras `#1–#13`**, **Paint Gloss / Sheen**, **Livery Index**, **Window / Clearcoat Tint**, **Vehicle Opacity (`0–255`)**, **4-Layer Super Wash**. |
| **Physics, Tires & Tech** | **Native Vehicle Gravity Presets (`Zero-G` to `3x Downforce`)**, **Bulletproof Tires**, **Drift / Low-Grip Tires**, **Persistent Custom Tire Grip Multiplier (`0.25x–2.50x`)**, **Drive On Water**, **Drive On Walls**, **Phantom Wedge / Ramp Plow**, **Lowered Stance / Slam**, **Slipstream Draft Boost**, **Vehicle Tow / Winch Magnet**, **Wheel Fire / Steam Trails**, **Car Jump / Super Brake / Sticky Tires**, **Vehicle Stunts**, **Real-Time Fuel & Burn Rate (`0.0x–5.0x`)**, **High-Security Locks, Alarm, Radio Mute, Engine Power & Doors**, and **Full JSON Vehicle Builds (`menyooStuff/Vehicles/*.json`)**. |

</details>

<details open>
<summary><b>🔫 Ammu-Nation, Optics, 3-Channel Wear &amp; 18 Live 3D Fun Guns</b></summary>
<br/>

| System | Capabilities |
| :--- | :--- |
| **Arsenal & Maintenance** | **Balanced Multi-Class Loadout**, **Give All Weapons** (batched hitch-free grant), **Reserve Ammo Refill**, **Weapon Strip**, **Live Weapon Attachments & Optics Scanner + Direct Equip**, **Tactical Flashlight / Laser Toggle**, **3-Channel Soot / Dirt / Rust Wear Sliders**, **No Weapon Degradation Hardware Lock**, **Auto-Grant Alternate Ammo Cycling**. |
| **Combat Hax** | **Infinite Ammo**, **No Reload**, **Fast Reload**, **One-Hit Kill**, **Damage Multiplier**, **Explosive Ammo**, **Fire Ammo**, **Explosive Melee**, **Rapid-Fire (`4–25 Hz`)**, **Soft-Lock Aimbot (`RMB+LMB`)**, **Triggerbot**, **Tranquilizer / Freeze Rounds**, and **Custom Crosshairs**. |
| **18 Camera-Ray Fun Guns** | `Teleport` · `Explosive` · `Delete` · `Vehicle Launcher` · `Gravity / Magnet` · `Airstrike Barrage` · `Slingshot Launch` · `Bodyguard Spawner` · `Attacker Spawner` · `Flame Stream` · `Grapple Hook` · `Freeze Entity` · `Vehicle Hijack` · `Soul-Switch` · `Revive Gun` · `Rope / Tow Tether` · `Paintball Gun` · `Lightning Strike`. |

</details>

<details>
<summary><b>🛡️ Armed Squads, Pets, 3D Object Spooner, Portals &amp; World Chaos</b></summary>
<br/>

| System | Capabilities |
| :--- | :--- |
| **Armed Squads & Pets** | **Summon Armed Defending Bodyguards** & **Armed Attacking Hitmen** (live combat tasks & relationship groups), **Bodyguard Escort Car**, **3v3 Gang War**, **Clone Player (Friendly / Evil Twin)**, **Tamed Pet Companion**, **Ride Nearest Ped (Mount)**, **Warp Into Nearest Train**, **Ped Riot Mode**. |
| **3D Object Spooner** | Camera-aligned 3D Free-Cam, **Crosshair Ray Entity Picker (`Grab Aimed Entity`)**, **Entity Database** (`Teleport To`, `Bring Here`, `Clone`, `Freeze`, `God Mode`, `Per-Entity Alpha / Scale / Collision`, `5 Ped Task Sequences`, `Delete`), **9-Slot Attach Bone Selector**, **6-DOF Menya-Car Attachment** (`Player`, `Vehicle`, or `Prev Entity` with XYZ + Pitch/Roll/Yaw), **Teleporter Portals (`Portal A ↔ Portal B`)**, and **Full Attached Scene JSON Save/Load (`menyooStuff/Spooner/*.json`)**. |
| **World, Weather & Post-FX** | **69-Type Native Explosion Tag Selector** (incl. **Lightning Strike** & **6-Burst Firework Show**), **Native Weather / Wind Intensity**, **Native Engine Night Vision & Thermal FX**, Live Weather Catalog + Lock, World Clock + Pause + Game Speed / Bullet Time, **31 World Landmarks**, Moon Gravity, Anti-Gravity & Rainbow Traffic, Black Hole Vortex, Meteor Shower, **16 Built-In Themes + Custom Theme Save/Load**, Cinematic `2.39:1` Letterbox, and **Procedural WinMM PCM Audio**. |

</details>

---

## 🏗️ Architecture

<div align="center">
  <img src="docs/architecture.svg" alt="Menyoo DX12 Architecture Diagram" width="100%"/>
</div>

- **No UI crates.** `render.rs` is its own premultiplied-BGRA rasterizer with anti-aliased GDI text, Menyoo's gradients, the titlebox glare, globe toggles and colour swatches.
- **Nothing to pay when closed.** `has_overlay_to_draw()` checks one relaxed `AtomicBool` before touching any DirectX 12 command list.
- **No hardcoded offsets.** All 190 runtime globals, offsets and functions load from an external JSON schema ([`config/rvas.example.json`](config/rvas.example.json)). Press `Ctrl + F7` to hot-reload it, and entity handles are checked against their pools before use.

---

## 🚀 Quick Install

### Prerequisites
- **Windows 10 / 11 (x64)** with a DirectX 12 GPU
- **Rust `1.88+`** ([rustup.rs](https://rustup.rs/)) and the MSVC build tools

### Option 1: Standalone preview window

```powershell
git clone https://github.com/joeplenty/menyoo-dx12.git
cd menyoo-dx12
powershell -ExecutionPolicy Bypass -File .\scripts\install.ps1 -LaunchPreview
```

This stages `menyooStuff/` (`Outfits/`, `Vehicles/`, `Spooner/`, `Sounds/`, `Fonts/`, `menyooConfig.ini`, `rvas.example.json`), builds `menyoo-preview.exe`, and opens the desktop preview so you can click through every submenu, theme and sound.

### Option 2: Integrate into a DirectX 12 swapchain host

```toml
[dependencies]
menyoo-dx12 = { git = "https://github.com/joeplenty/menyoo-dx12.git" }
```

```rust
use menyoo_dx12::host_bridge::{HostPerfSnapshot, update_perf};

// 1. Optional: push host telemetry for the top-right HUD
update_perf(HostPerfSnapshot {
    fps, frame_ms, gpu_ms, draws, vram_used_mb, vram_budget_mb,
    ..Default::default()
});

// 2. One atomic load when the menu and HUD are hidden
if menyoo_dx12::has_overlay_to_draw() {
    menyoo_dx12::record_present_overlay(
        &device,
        &command_list,
        &backbuffer,
        backbuffer_format,
        (width, height),
    );
}
```

> 📖 **[docs/INSTALL.md](docs/INSTALL.md)** covers environment variables (`MENYOO_DX12`, `MENYOO_DX12_DIR`, `MENYOO_DX12_LIVE_HOOKS`, `MENYOO_DX12_BACKDROP`), custom `.wav` sounds, fonts and schema hot-reload.

---

## 🎮 Controls & Keybinds

| Action | Keyboard | Controller (XInput) |
| :--- | :--- | :--- |
| **Open / Close Menu** | `F7` *(change it in Settings)* | `RB + D-Pad Left` |
| **Navigate Up / Down** | `↑` / `↓` or `Numpad 8` / `2` | `D-Pad Up` / `Down` |
| **Adjust Sliders / Values** | `←` / `→` or `Numpad 4` / `6` | `D-Pad Left` / `Right` |
| **Select / Toggle** | `Enter` or `Numpad 5` | `A` |
| **Back / Close** | `Backspace` or `Numpad 0` | `B` |
| **Hot-Reload `rvas.json`** | `Ctrl + F7` | — |
| **Free-Cam / No-Clip Flight** | `W A S D` + `Space` / `Ctrl` + `Shift` | Left Stick + Triggers |
| **Fun Gun / Gravity Gun** | `Left Mouse Button` *(hold for Gravity Gun)* | `RT` |

---

## 🧪 Tests & Screenshots

```powershell
cargo test
```

- `hook::tests::five_byte_callsite_hook_executes_and_restores_cleanly`: installs a live x64 callsite trampoline, runs it, and restores the original bytes exactly
- `trainer::tests::custom_vehicle_and_spooner_scene_roundtrip`: vehicle and Spooner scene JSON save/load
- `trainer::tests::weapon_categories_and_balanced_loadout`: weapon classes and the balanced wheel loadout
- `tests::renders_menyoo_main_postfx_banners_and_mouse_cleanly`: full 1080p menu render, shop banners, Post-FX and mouse hit-testing
- `previews::tests::png_encode_decode_and_preview_cache_roundtrip`: the pure-Rust `zlib-rs` PNG codec
- `sound::tests::all_synthesized_cues_are_nonempty_and_bounded`: synthesized WinMM UI sounds
- `render::tests::font_chain_detects_installed_faces_and_falls_back`: real-font detection and the stock-font fallback for every Menyoo font slot

To regenerate the README screenshots (writes one BMP per scene):

```powershell
$env:MENYOO_GALLERY_DIR = "gallery"; $env:MENYOO_DX12_BACKDROP = "C:\path\to\backdrop-1920x1080.png"
cargo test --release readme_gallery -- --ignored
```

---

## 📢 Disclaimer

Menyoo DX12 is an unofficial fan project for **single-player / offline play only**. It is not affiliated with or endorsed by Rockstar Games or Take-Two Interactive. Don't use it in online sessions: that breaks the game's terms of service and can get your account banned. Game names, logos and fonts belong to their owners.

## 🙏 Credits

- **[MAFINS](https://github.com/MAFINS/MenyooSP)** for the original Menyoo PC trainer for GTA V (GPL-3.0). Its menu layout, colours, fonts and behaviour are the reference this project recreates.
- **Ray Larabie / Typodermic** for the Pricedown typeface.

<div align="center">

See [LICENSE](LICENSE) · Built in pure Rust for DirectX 12

</div>
