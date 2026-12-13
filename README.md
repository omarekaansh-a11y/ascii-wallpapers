# ASCII Wallpapers

[![Live Demo](https://img.shields.io/badge/Live_Demo-asciiart--wallpaper.vercel.app-111111?style=for-the-badge)](https://asciiart-wallpaper.vercel.app)
[![Rust & WebAssembly](https://img.shields.io/badge/Rust_%2B_WASM-SIMD128-orange?style=for-the-badge&logo=rust)](https://www.rust-lang.org/)
[![WebGL2](https://img.shields.io/badge/WebGL2-Accelerated-005A9C?style=for-the-badge&logo=webgl)](https://get.webgl.org/webgl2/)
[![Wallpapers](https://img.shields.io/badge/Wallpapers-30_Scenes-2ea44f?style=for-the-badge)](#30-wallpaper-catalog)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)

**30 real-time procedural ASCII and dot-matrix live wallpapers powered by Rust/WebAssembly (`simd128`) and WebGL2, paired with a `Doto` dot-matrix odometer clock and live weather.**

Built for modern browsers, **Lively Wallpaper**, and **Wallpaper Engine** on Windows.

[Live Demo](https://asciiart-wallpaper.vercel.app) | [Key Features](#key-features) | [30-Wallpaper Catalog](#30-wallpaper-catalog) | [Performance](#performance-and-architecture) | [Windows Setup](#windows-live-wallpaper-setup) | [Customization](#customization) | [Build from Source](#local-development-and-building-from-source)

---

## Key Features

### Real-Time Procedural ASCII & Dot-Matrix Wallpapers
- **30 Interactive Wallpapers**: Combines the signature procedural **ASCII Knight** (breathing/swaying rig, multi-strand Bezier cloak cloth physics with tattering and embers, and depth-sorted procedural grass) with **29 animated dot-matrix scenes** adapted from [bas3line/ascii](https://github.com/bas3line/ascii).
- **High-Density 1.5x Resolution**: Scenes render at `300x150` dot-matrix resolution (`1.5x` grid density) with shader-level `cover` and `contain` viewport fitting so every wallpaper fills ultrawide, 16:9, and vertical monitors cleanly without bottom cutoff.

### Theme Switcher & Personalization
- **2-Column Animated Picker**: Organized in vertical columns (`1-15` left, `16-30` right) with color swatches, staggered row entrances, trigger-origin popover transitions, and sliding squircle hover/active highlights.
- **Drag-and-Drop Reordering**: Hold and drag any wallpaper card to reorder your list with smooth FLIP slot animations; custom order persists in `localStorage`.
- **Randomize Mode (`?`)**: Toggleable setting that selects a fresh random wallpaper on page load, desktop wake/visibility, and next/previous navigation.
- **Keyboard & Button Navigation**: Switch themes anytime using `ArrowLeft` / `ArrowRight`, `[` / `]`, or the `<` / `>` bar controls.

### Doto Odometer Clock & Live Weather
- **Unified `Doto` Dot-Matrix Typography**: Displays day (`// SUNDAY`), time with a pulsing two-dot colon, `AM`/`PM` indicator, date, weather, and year in a matching dot-matrix aesthetic.
- **Odometer Roll & Click Interactions**: Vertical odometer roll transitions on digit, date, and weather updates; click the time to toggle `12h` / `24h` format (saved in `localStorage`), or click day/date/year to preview.
- **Realtime Weather via Open-Meteo**: Fetches current temperature and sky conditions (defaulting to Kanpur), cached for 15 minutes and refreshable on click.
- **Adaptive Radial Scrim**: Per-wallpaper radial vignette behind the clock ensures crisp legibility over bright scenes while remaining invisible on dark themes like ASCII Knight.

### Power & Battery Aware
- Automatically pauses and resumes simulation loops on tab visibility, viewport intersection, page lifecycle events, and Lively / Wallpaper Engine pause signals.
- Automatic 2D-canvas fallback when WebGL or WebAssembly is unavailable.

---

## 30-Wallpaper Catalog

| # | Wallpaper | # | Wallpaper | # | Wallpaper |
| :-: | :--- | :-: | :--- | :-: | :--- |
| `?` | **Randomize** (Dynamic) | 11 | **Gangaur Ghat** | 21 | **Night Highway** |
| 1 | **ASCII Knight** (Signature) | 12 | **Jal Mahal** | 22 | **Ocean Sunset** |
| 2 | **Alpine Dawn** | 13 | **Jungle Falls** | 23 | **Prism City** |
| 3 | **Amer Fort** | 14 | **Kite Festival** | 24 | **Saturn Rise** |
| 4 | **Aurora Fjord** | 15 | **Kyoto Dusk** | 25 | **Snow Train** |
| 5 | **Black Prism** | 16 | **Lake Pichola** | 26 | **Storm Plains** |
| 6 | **Cloud Sea** | 17 | **Lantern Lake** | 27 | **Taj Dawn** |
| 7 | **Command City** | 18 | **Marine Drive** | 28 | **Tokyo Rain** |
| 8 | **Deep Reef** | 19 | **Misty Forest** | 29 | **Varanasi Ghats** |
| 9 | **Desert Night** | 20 | **Night Coast** | 30 | **Volcano Night** |
| 10 | **Earthrise** | | | | |

---

## Performance and Architecture

All 30 wallpaper simulations are written in Rust (`wasm32-unknown-unknown` with `simd128` and release LTO) and compiled into four WebAssembly modules paired with a shared WebGL2/WebGL1 instanced/quad renderer:

- **6.07x Aggregate Speedup**: Total frame simulation time across all 30 wallpapers reduced from `1,424.92 ms` to `234.85 ms` (`47.50 ms` down to `7.83 ms/frame` average).
- **Zero Per-Frame Heap Allocations**: Static-layer caching, precomputed lookup tables, and branchless math inside `wasm/knight.wasm`, `wasm/scenes_a.wasm`, `wasm/scenes_b.wasm`, and `wasm/scenes_c.wasm`.
- **Minimal GPU Submission Overhead**: `renderer/webgl-ascii.js` uses a 16x16 DPI-aware glyph atlas and single-upload `RGBA8` `texSubImage2D` updates (`2` GL calls/frame at `1.351 us/frame` JS/GL overhead on non-bloom scenes; 5-pass FBO bloom on ASCII Knight).
- **88.68% Rust/WASM Codebase**: Core simulation math runs in compiled WebAssembly while `index.html` and `renderer/webgl-ascii.js` handle UI, clock/weather, and GPU presentation.

---

## Windows Live Wallpaper Setup

### Option 1: Lively Wallpaper (Recommended)
1. Install **Lively Wallpaper** from the [Microsoft Store](https://apps.microsoft.com/detail/9ntm2qc6qws7) or [GitHub Releases](https://github.com/rocksdanister/lively/releases).
2. Click **Add Wallpaper (+)**.
3. Choose one of the following:
   - **URL (Easiest, Always Up to Date)**: Paste `https://asciiart-wallpaper.vercel.app/` (use `https://` without `www.`).
   - **Local File**: Select [index.html](index.html) from a cloned copy of this repository (keep `renderer/`, `wasm/`, and `themes/` in the same folder).
4. Click **OK** to apply.
5. **Enable Mouse & Keyboard Input**: In Lively Settings -> Wallpaper Input, enable mouse/keyboard forwarding if you want to switch themes or drag cards directly on your desktop.

### Option 2: Wallpaper Engine (Steam)
1. Open Wallpaper Engine and navigate to **Wallpaper Editor** -> **Create Wallpaper**.
2. Choose **Web Wallpaper** and point to `index.html` or `https://asciiart-wallpaper.vercel.app/`.
3. Save and apply.

---

## Customization

- **Weather Location**: In [index.html](index.html), update the Open-Meteo `latitude` and `longitude` parameters (currently set to Kanpur: `26.4499, 80.3319`) to display your local weather.
- **12h / 24h Clock**: Click anywhere on the clock digits to switch formats (`localStorage` persisted).
- **Theme Order**: Drag and drop wallpapers inside the top-right switcher menu to pin your favorites at the top.

---

## Local Development and Building from Source

### Run Locally
Because the app loads ES modules (`renderer/webgl-ascii.js`) and `.wasm` binaries (`wasm/*.wasm`), serve the repository over HTTP rather than opening `index.html` via `file://`:

```bash
# Node.js
npx serve .

# Or Python
python -m http.server 3000
```

Then open `http://localhost:3000`.

### Rebuild Rust/WASM Modules (Optional)
Requires Rust with the `wasm32-unknown-unknown` target (`rustup target add wasm32-unknown-unknown`):

```bash
cargo build --manifest-path rust/knight/Cargo.toml --target wasm32-unknown-unknown --release
cargo build --manifest-path rust/scenes-a/Cargo.toml --target wasm32-unknown-unknown --release
cargo build --manifest-path rust/scenes-b/Cargo.toml --target wasm32-unknown-unknown --release
cargo build --manifest-path rust/scenes-c/Cargo.toml --target wasm32-unknown-unknown --release
```

### Run Rust Tests
```bash
cargo test --manifest-path rust/knight/Cargo.toml --release
cargo test --manifest-path rust/scenes-a/Cargo.toml --release
cargo test --manifest-path rust/scenes-b/Cargo.toml --release
cargo test --manifest-path rust/scenes-c/Cargo.toml --release
```

---

## Credits and License

- Scene themes in `themes/` and `rust/scenes-*` are adapted from [bas3line/ascii](https://github.com/bas3line/ascii) (MIT License).
- Released under the [MIT License](LICENSE).
