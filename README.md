# Antigravity Themes

Custom UI theme plugins for [Google Antigravity](https://antigravity.google), crafted with `/theme`. Each theme lives in its own standalone plugin directory under [`plugins/`](./plugins) so you can install only the ones you want.

---

## Available Themes

### <img src="./plugins/dendritic-filaments-theme/assets/logo.svg" alt="" width="28" height="28" align="top" /> [Dendritic Filaments](./plugins/dendritic-filaments-theme) `v1.2.0`

**Modes:** `Light` + `Dark` (paired under a single preset) · **Wallpapers:** Animated fine-liner SVG (`Home` & `Chat`)

A dual-mode generative fine-liner ink theme. A single braided dendritic tree emerges from the left edge and slowly grows across the viewport to the right over a meditative **90-minute (`5400s`) cycle**—progressively drawing out delicate capillary tendrils, resting in stillness, dissolving from root to tip into nothingness, and regrowing anew.

| Light Mode (`#F6F3EB` Parchment) | Dark Mode (`#0D0E12` Obsidian) |
| :---: | :---: |
| ![Dendritic Filaments Light](./plugins/dendritic-filaments-theme/assets/light-home.svg) | ![Dendritic Filaments Dark](./plugins/dendritic-filaments-theme/assets/dark-home.svg) |

#### Highlights

- **Paired Light & Dark Palettes:** Both presets register under **`Dendritic Filaments`**, automatically adapting UI surfaces, syntax highlighting, and wallpapers when switching between Light and Dark mode:
  - **Light:** Warm natural parchment (`#F6F3EB`), soft bone/ivory cards and sidebars (`#F0ECE2`), charcoal-indigo ink text (`#1E2128`), and slate (`#2B3342`), sepia (`#8C6D58`), deep teal (`#1E5652`), and sienna (`#A0522D`) accents.
  - **Dark:** Deep obsidian-charcoal (`#0D0E12`), muted slate surfaces (`#15171F`), warm bone typography (`#E5E2DA`), and pale ivory (`#F3F0E8`), muted amber (`#DCAE5A`), sage (`#8EA88F`), and terracotta (`#DF9C66`) accents.
- **Strong Contrast Support:** Dedicated `*Strong` surface and border overrides (`sidebarStrong`, `cardStrong`, `borderStrong`, `cardBorderStrong`) tuned for Antigravity's Strong contrast setting, alongside WCAG AA-compliant foreground and syntax token contrast.
- **90-Minute (`5400s`) Living SVG Wallpapers:** Separate compositions for **Home** and **Chat** in both modes (`light-home.svg`, `light-chat.svg`, `dark-home.svg`, `dark-chat.svg`), combining slow progressive `stroke-dashoffset` growth (`~75 min`), organic canopy sway (`14.4s–18.0s`), a quiet hold (`~5 min`), and a root-to-tip fade (`~10 min`).
- **Reduced-Motion Friendly:** Honors `@media (prefers-reduced-motion: reduce)` by halting animations and rendering the full static fine-liner tree.

---

## Installation

Each theme in [`plugins/`](./plugins) is an independent Antigravity plugin and can be installed on its own.

### Option 1: Install directly from GitHub (`agy` CLI)

Install a specific theme plugin straight from its subfolder URL:

```bash
agy plugin install https://github.com/hey-clask/antigravity-themes/tree/main/plugins/dendritic-filaments-theme
```

### Option 2: Install from a local clone

Clone the repository and install whichever theme plugin you want:

```bash
git clone https://github.com/hey-clask/antigravity-themes.git
cd antigravity-themes
agy plugin install ./plugins/dendritic-filaments-theme
```

### Option 3: Manual copy

Copy a theme plugin folder directly into your global Antigravity plugins directory:

```bash
mkdir -p ~/.gemini/config/plugins
cp -R plugins/dendritic-filaments-theme ~/.gemini/config/plugins/
```

### Applying a Theme

Installing or enabling a theme plugin registers its presets without overriding your active theme automatically:

1. In Antigravity, open **Plugins → Installed**, select the theme (e.g. **Dendritic Filaments**), and click **Apply** on the theme card under **Themes**—or select it directly in **Settings → Appearance → Preset**.
2. Open **New Chat** (Home) or a conversation to preview the Home and Chat wallpapers.
3. You can switch presets or revert to `Default` anytime under **Settings → Appearance → Preset**.

### Managing Installed Themes via CLI

```bash
# List installed plugins
agy plugin list

# Enable or disable a theme plugin
agy plugin enable dendritic-filaments-theme
agy plugin disable dendritic-filaments-theme

# Uninstall a theme plugin
agy plugin uninstall dendritic-filaments-theme
```

---

## Repository Structure

```text
antigravity-themes/
├── LICENSE
├── README.md
└── plugins/
    └── dendritic-filaments-theme/
        ├── plugin.json                         # Plugin manifest
        ├── README.md                           # Theme-specific documentation
        ├── assets/
        │   ├── logo.svg                        # Split light/dark plugin icon
        │   ├── light-home.svg                  # Light mode Home wallpaper (5400s cycle)
        │   ├── light-chat.svg                  # Light mode Chat wallpaper (5400s cycle)
        │   ├── dark-home.svg                   # Dark mode Home wallpaper (5400s cycle)
        │   └── dark-chat.svg                   # Dark mode Chat wallpaper (5400s cycle)
        └── themes/
            ├── dendritic-filaments-light.json  # Light mode palette, syntax & wallpapers
            └── dendritic-filaments-dark.json   # Dark mode palette, syntax & wallpapers
```

### Validating Themes

Before publishing changes or adding a new theme under `plugins/<theme-name>/`, run strict validation with the Antigravity CLI:

```bash
agy plugin validate --strict ./plugins/dendritic-filaments-theme
```

---

## License

Released under the [MIT License](./LICENSE). Copyright © 2026 Christian Lask.
