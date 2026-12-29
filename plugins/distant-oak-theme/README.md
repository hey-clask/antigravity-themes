# Distant Oak

<p align="left">
  <img src="./assets/logo.svg" alt="Distant Oak logo" width="96" height="96" />
</p>

A `Dark` custom UI theme plugin for **Google Antigravity**, pairing a painterly **brushed dark-blue and charcoal ground** with a serene **Japanese fineliner (`ペン画`) landscape**—a calm, rolling grassland stretching across a low horizon and a single majestic ancient oak perched far away in the right corner.

## Previews

| Home Wallpaper (`assets/dark-home.svg`) | Chat Wallpaper (`assets/dark-chat.svg`) |
| :---: | :---: |
| ![Distant Oak Home Wallpaper](./assets/dark-home.svg) | ![Distant Oak Chat Wallpaper](./assets/dark-chat.svg) |

## Palette & Surfaces

Registered under the **`Distant Oak`** preset (`distant-oak-dark`), tuned for effortless long-session legibility (`15.0:1` body contrast, `>= 5.0:1` across every syntax token on all surfaces):

- **Ground & Chrome:** Deep brushed indigo-charcoal base (`#10151D`), dark slate-indigo sidebar (`#131A24`) and cards (`#151D28`), translucent steel-mist hairlines (`#88A4C724`), and dedicated Strong contrast overrides (`sidebarStrong` `#0D1219`, `cardStrong` `#192331`, `borderStrong` `#88A4C740`, `cardBorderStrong` `#88A4C752`).
- **Typography & Accents:** Moonlit washi bone-silver text (`#E5E9F0`), pale ice-ivory primary highlights (`#DCE6F2`), mineral cerulean inline code (`#9CC4E4`), horizon blue links (`#8BB8DF`), meadow sage (`#8FB89B`), dry-grass ochre (`#D9B26F`), and muted seal vermilion (`#DE8C7E`).

### Token Summary

| Token | Value (`distant-oak-dark`) |
| :--- | :--- |
| `background` | `#10151D` |
| `foreground` | `#E5E9F0` |
| `primary` / `primaryForeground` | `#DCE6F2` / `#10151D` |
| `sidebar` / `card` | `#131A24` / `#151D28` |
| `sidebarStrong` / `cardStrong` | `#0D1219` / `#192331` |
| `codeForeground` | `#9CC4E4` |
| `link` | `#8BB8DF` |
| `success` / `warning` / `error` | `#8FB89B` / `#D9B26F` / `#DE8C7E` |

## Artwork & Accessibility

- **Painterly Hake-Brush Ground:** Built from layered wet-into-wet Prussian/midnight blue (`#102845`–`#214977`) and matte sumi charcoal (`#111317`–`#23262D`) flat-brush ribbons, anisotropic bristle-fiber displacement, and dry-brush (*kasure*) hair striations—never a flat solid fill or mechanical radial gradient.
- **Japanese Fineliner Distant Horizon:** Six occluded rolling grassland ridges along the lower horizon with multi-pass Micron contour lines, S-curving topographic slope hatching, and tiny wind-combed distant grass drift ribbons, leaving vast negative space (*Ma*) across the upper sky.
- **Corner-Anchored Composition (`xMaxYMax slice`):** Anchors the lower-right horizon so the far-away oak and rolling hills remain framed in the right corner across standard, split-pane, and ultrawide window aspect ratios.
- **Calm Chat Reading Column:** `dark-chat.svg` gently attenuates brushwork contrast and central-column linework behind scrolling messages and the composer while keeping the distant oak crisp in the right margin.
- **Reduced Motion:** A whisper-subtle `24s` breeze on the distant oak canopy automatically halts under `@media (prefers-reduced-motion: reduce)`.

## Installation

### Via Antigravity CLI (`agy`)

```bash
agy plugin install https://github.com/hey-clask/antigravity-themes/tree/main/plugins/distant-oak-theme
```

Or from a local clone of the repository:

```bash
agy plugin install ./plugins/distant-oak-theme
```

### Applying the Theme

1. Open **Plugins → Installed → Distant Oak** in Antigravity and click **Apply** under **Themes** (or select **Distant Oak** under **Settings → Appearance → Preset** in Dark mode).
2. Open **New Chat** (Home) or an active conversation to view the Home and Chat wallpapers.
