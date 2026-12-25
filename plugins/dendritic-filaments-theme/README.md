# Dendritic Filaments

<p align="left">
  <img src="./assets/logo.svg" alt="Dendritic Filaments logo" width="96" height="96" />
</p>

A dual-mode (`Light` + `Dark`) custom UI theme plugin for **Google Antigravity**, inspired by generative fine-liner ink art.

A single braided fine-liner dendritic tree emerges from the left edge and slowly grows across the viewport to the right over a meditative **90-minute (`5400s`) cycle**—progressively drawing out delicate capillary filaments, resting in stillness, slowly dissolving from root to tip into nothingness, and regrowing anew.

## Previews

| Light Mode (`assets/light-home.svg`) | Dark Mode (`assets/dark-home.svg`) |
| :---: | :---: |
| ![Dendritic Filaments Light Home Wallpaper](./assets/light-home.svg) | ![Dendritic Filaments Dark Home Wallpaper](./assets/dark-home.svg) |

## Modes & Palette

Both variants register under the shared preset label **`Dendritic Filaments`**, so toggling Antigravity between Light and Dark appearance modes seamlessly switches palettes and wallpapers:

- **Dendritic Filaments (Light):** Warm natural cream/parchment (`#F6F3EB`), soft bone/ivory surfaces (`#F0ECE2`) with delicate translucent stone-ink borders (`#66553924`), deep charcoal-indigo ink typography (`#1E2128`), fine slate (`#2B3342`) & warm sepia (`#8C6D58`) accents, and ultra-thin animated fine-liner SVG wallpapers.
- **Dendritic Filaments (Dark):** Deep midnight obsidian-charcoal (`#0D0E12`), dark slate surfaces (`#15171F`) with subtle translucent borders (`#8092B31F`), off-white bone typography (`#E5E2DA`), luminous pale ivory (`#F3F0E8`) & warm muted amber (`#DCAE5A`) accents, and ethereal silver-gray & bone-white animated SVG filaments.

### Token Summary

| Token | Light (`dendritic-filaments-light`) | Dark (`dendritic-filaments-dark`) |
| :--- | :--- | :--- |
| `background` | `#F6F3EB` | `#0D0E12` |
| `foreground` | `#1E2128` | `#E5E2DA` |
| `primary` / `primaryForeground` | `#2B3342` / `#F6F3EB` | `#F3F0E8` / `#0D0E12` |
| `sidebar` / `card` | `#F0ECE2` / `#F0ECE2` | `#15171F` / `#15171F` |
| `sidebarStrong` / `cardStrong` | `#EAE5D9` / `#ECE7DC` | `#101218` / `#191C26` |
| `codeForeground` | `#5C4333` | `#DCAE5A` |
| `link` | `#8C6D58` | `#DCAE5A` |
| `success` / `warning` / `error` | `#1E5652` / `#8B4513` / `#A0522D` | `#8EA88F` / `#E0993E` / `#DF9C66` |

## Animation & Accessibility

- **90-Minute (`5400s`) Generative Growth Cycle:**
  - **Growth (`0% – ~83%`, ~75 min):** Braided trunk segments and capillary tendrils draw progressively from left to right via SVG `stroke-dashoffset`, accompanied by subtle organic sway (`14.4s–18.0s`).
  - **Stillness (`~83% – ~89%`, ~5 min):** The full canopy rests across the canvas.
  - **Dissolution & Regrowth (`~87% – 100%`, ~10 min):** Filaments gently fade from root to tip before resetting cleanly for the next cycle.
- **Reduced Motion:** Respects `@media (prefers-reduced-motion: reduce)`—disabling motion and displaying the completed static fine-liner canopy immediately.

## Installation

### Via Antigravity CLI (`agy`)

```bash
agy plugin install https://github.com/hey-clask/antigravity-themes/tree/main/plugins/dendritic-filaments-theme
```

Or from a local clone of the repository:

```bash
agy plugin install ./plugins/dendritic-filaments-theme
```

### Applying the Theme

1. Open **Plugins → Installed → Dendritic Filaments** in Antigravity and click **Apply** under **Themes** (or select **Dendritic Filaments** under **Settings → Appearance → Preset**).
2. Open **New Chat** (Home) or an active conversation to view the Home and Chat wallpapers.
