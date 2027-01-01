# CAUIC

**Collect All UI Components.**

A curated collection of public UI components — gathered, categorized, and credited to their original authors.

## Categories

| Category | Description |
| --- | --- |
| Buttons | Buttons, icon buttons, and call-to-action elements |
| Cards | Cards, tiles, and content containers |
| Navigation | Navbars, sidebars, tabs, breadcrumbs, and menus |
| Forms | Inputs, selects, checkboxes, toggles, and form layouts |
| Feedback | Alerts, toasts, badges, and progress indicators |
| Overlays | Modals, drawers, popovers, and tooltips |
| Data Display | Tables, lists, avatars, and stats |
| Layout | Grids, heroes, footers, and page sections |
| Loaders | Spinners, skeleton screens, and loading animations |

## Repository Structure

```text
collections/
  <source>/          # One folder per collected source (for example affectui/)
    README.md        # Provenance, author, license, and a full item index
    LICENSE          # The source's original license, verbatim
    components/      # Component source, when its license permits redistribution
    blocks/          # Complete sections, when the source provides them
    illustrations/   # Illustrations, when the source provides them
    motion/          # Motion effects, when the source provides them
```

Each collection mirrors its upstream layout so future updates are a simple diff against the source.

## Adding a Component

1. Only collect components that are publicly available.
2. Record the original source URL, author, and license in the collection's `README.md`, and keep the original `LICENSE` file in the collection folder.
3. Never remove copyright or license notices from collected code.
4. Include source code only when the original license permits redistribution. Otherwise, add an index entry linking to the original source instead of copying the code.
5. Prefer self-contained components with minimal dependencies, and note any required framework or library (for example React, Vue, Tailwind CSS, or plain CSS).
6. Download every asset a collected component references — fonts above all, plus any other files its code or styles point at — into the collection, at the path the code expects, with the asset's own license and source noted. A component that renders with a fallback because its font was left behind is not fully collected. (Demo media that no collected code references stays out.)

## Index

| Collection | Items | Source | License |
| --- | ---: | --- | --- |
| [affectUI](collections/affectui/) | 75 | [affectui.com](https://www.affectui.com/) | MIT |
| [Fenix UI](collections/fenix-ui/) | 408 | [BenMousaAmine/Fenix-ui](https://github.com/BenMousaAmine/Fenix-ui) | MIT |
| [Pin UI](collections/pin-ui/) | 52 | [pinui.xyz](https://www.pinui.xyz/) | MIT |
| [Uiverse Galaxy](collections/galaxy/) | 3802 | [uiverse-io/galaxy](https://github.com/uiverse-io/galaxy) | MIT |
| [Watermelon UI](collections/watermelon/) | 849 | [WatermelonCorp/watermelon-platform](https://github.com/WatermelonCorp/watermelon-platform) | MIT |
| [CottonCandy](collections/cottoncandy/) | 156 | [stochastichimp/cottoncandy](https://github.com/stochastichimp/cottoncandy) | MIT |
| [jal-co/ui](collections/jal-co-ui/) | 36 | [jal-co/ui](https://github.com/jal-co/ui) | MIT |
| [FreeUI](collections/freeui/) | 320 | [freeui-hq/freeui](https://github.com/freeui-hq/freeui) | MIT |

## License

Each collected component remains under its original license, as noted in its own folder. This repository does not relicense third-party work.
