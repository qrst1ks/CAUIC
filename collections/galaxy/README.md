# Uiverse Galaxy

Community-made UI elements from [Uiverse.io](https://uiverse.io/), collected from the official [uiverse-io/galaxy](https://github.com/uiverse-io/galaxy) repository.

- **Source:** https://github.com/uiverse-io/galaxy
- **Upstream commit:** `adbd2adde0a299a3956ea288fb444ec01891ca41`
- **Collected:** 2026-12-31
- **Items:** 3802 elements, one self-contained `.html` file each (plain CSS or Tailwind utility classes in markup)
- **License:** MIT, Copyright (c) 2023 Uiverse.io — see [LICENSE](LICENSE). Upstream asks (not requires) that you credit the original creator and Uiverse.io when you use an element; each filename carries its creator, and [INDEX.md](INDEX.md) links every element to its Uiverse page.

Upstream layout is preserved: one folder per category, files named `<author>_<element>.html`. The upstream `README.md` was not copied; this file replaces it. Elements are archived byte-for-byte and were not executed or rendered during collection.

## Categories

| Category | Elements |
| --- | ---: |
| [Buttons](Buttons/) | 1231 |
| [Cards](Cards/) | 726 |
| [Checkboxes](Checkboxes/) | 171 |
| [Forms](Forms/) | 180 |
| [Inputs](Inputs/) | 226 |
| [Notifications](Notifications/) | 23 |
| [Patterns](Patterns/) | 103 |
| [Radio-buttons](Radio-buttons/) | 102 |
| [Toggle-switches](Toggle-switches/) | 260 |
| [Tooltips](Tooltips/) | 62 |
| [loaders](loaders/) | 718 |
| **Total** | **3802** |

Full element index: [INDEX.md](INDEX.md).

## Fonts

No element loads a font: there is no `@font-face`, `@import`, Google Fonts link, or external script/style anywhere in the collection (verified by scan). Elements name font families in `font-family` and rely on the viewer system. Per CAUIC rule 6, every openly licensed family named by the elements was downloaded from [Google Fonts](https://fonts.google.com/) into [fonts/](fonts/) (latin subset, woff2, weights 400-700 where the family offers them), so the elements can be self-hosted exactly as designed:

| Family | Elements naming it | Downloaded |
| --- | ---: | --- |
| Montserrat | 16 | [montserrat-400.woff2](fonts/montserrat/montserrat-400.woff2), [montserrat-500.woff2](fonts/montserrat/montserrat-500.woff2), [montserrat-600.woff2](fonts/montserrat/montserrat-600.woff2), [montserrat-700.woff2](fonts/montserrat/montserrat-700.woff2) |
| Roboto | 12 | [roboto-400.woff2](fonts/roboto/roboto-400.woff2), [roboto-500.woff2](fonts/roboto/roboto-500.woff2), [roboto-600.woff2](fonts/roboto/roboto-600.woff2), [roboto-700.woff2](fonts/roboto/roboto-700.woff2) |
| Lato | 9 | [lato-400.woff2](fonts/lato/lato-400.woff2), [lato-700.woff2](fonts/lato/lato-700.woff2) |
| Poppins | 10 | [poppins-400.woff2](fonts/poppins/poppins-400.woff2), [poppins-500.woff2](fonts/poppins/poppins-500.woff2), [poppins-600.woff2](fonts/poppins/poppins-600.woff2), [poppins-700.woff2](fonts/poppins/poppins-700.woff2) |
| Inter | 5 | [inter-400.woff2](fonts/inter/inter-400.woff2), [inter-500.woff2](fonts/inter/inter-500.woff2), [inter-600.woff2](fonts/inter/inter-600.woff2), [inter-700.woff2](fonts/inter/inter-700.woff2) |
| Roboto Mono | 1 | [roboto-mono-400.woff2](fonts/roboto-mono/roboto-mono-400.woff2), [roboto-mono-500.woff2](fonts/roboto-mono/roboto-mono-500.woff2), [roboto-mono-600.woff2](fonts/roboto-mono/roboto-mono-600.woff2), [roboto-mono-700.woff2](fonts/roboto-mono/roboto-mono-700.woff2) |
| Orbitron | 2 | [orbitron-400.woff2](fonts/orbitron/orbitron-400.woff2), [orbitron-500.woff2](fonts/orbitron/orbitron-500.woff2), [orbitron-600.woff2](fonts/orbitron/orbitron-600.woff2), [orbitron-700.woff2](fonts/orbitron/orbitron-700.woff2) |
| VT323 | 1 | [vt323-400.woff2](fonts/vt323/vt323-400.woff2) |
| Ropa Sans | 2 | [ropa-sans-400.woff2](fonts/ropa-sans/ropa-sans-400.woff2) |
| Heebo | 1 | [heebo-400.woff2](fonts/heebo/heebo-400.woff2), [heebo-500.woff2](fonts/heebo/heebo-500.woff2), [heebo-600.woff2](fonts/heebo/heebo-600.woff2), [heebo-700.woff2](fonts/heebo/heebo-700.woff2) |
| Open Sans | 1 | [open-sans-400.woff2](fonts/open-sans/open-sans-400.woff2), [open-sans-500.woff2](fonts/open-sans/open-sans-500.woff2), [open-sans-600.woff2](fonts/open-sans/open-sans-600.woff2), [open-sans-700.woff2](fonts/open-sans/open-sans-700.woff2) |
| Lora | 1 | [lora-400.woff2](fonts/lora/lora-400.woff2), [lora-500.woff2](fonts/lora/lora-500.woff2), [lora-600.woff2](fonts/lora/lora-600.woff2), [lora-700.woff2](fonts/lora/lora-700.woff2) |
| Titillium Web | 1 | [titillium-web-400.woff2](fonts/titillium-web/titillium-web-400.woff2), [titillium-web-600.woff2](fonts/titillium-web/titillium-web-600.woff2), [titillium-web-700.woff2](fonts/titillium-web/titillium-web-700.woff2) |
| Damion | 1 | [damion-400.woff2](fonts/damion/damion-400.woff2) |
| Rajdhani | 1 | [rajdhani-400.woff2](fonts/rajdhani/rajdhani-400.woff2), [rajdhani-500.woff2](fonts/rajdhani/rajdhani-500.woff2), [rajdhani-600.woff2](fonts/rajdhani/rajdhani-600.woff2), [rajdhani-700.woff2](fonts/rajdhani/rajdhani-700.woff2) |
| Gruppo | 1 | [gruppo-400.woff2](fonts/gruppo/gruppo-400.woff2) |
| Fira Mono | 1 | [fira-mono-400.woff2](fonts/fira-mono/fira-mono-400.woff2), [fira-mono-500.woff2](fonts/fira-mono/fira-mono-500.woff2), [fira-mono-700.woff2](fonts/fira-mono/fira-mono-700.woff2) |
| Pacifico | 1 | [pacifico-400.woff2](fonts/pacifico/pacifico-400.woff2) |
| Caveat | 1 | [caveat-400.woff2](fonts/caveat/caveat-400.woff2), [caveat-500.woff2](fonts/caveat/caveat-500.woff2), [caveat-600.woff2](fonts/caveat/caveat-600.woff2), [caveat-700.woff2](fonts/caveat/caveat-700.woff2) |
| Staatliches | 1 | [staatliches-400.woff2](fonts/staatliches/staatliches-400.woff2) |
| Julius Sans One | 1 | [julius-sans-one-400.woff2](fonts/julius-sans-one/julius-sans-one-400.woff2) |
| Cookie | 1 | [cookie-400.woff2](fonts/cookie/cookie-400.woff2) |
| Plus Jakarta Sans | 0 | [plus-jakarta-sans-400.woff2](fonts/plus-jakarta-sans/plus-jakarta-sans-400.woff2), [plus-jakarta-sans-500.woff2](fonts/plus-jakarta-sans/plus-jakarta-sans-500.woff2), [plus-jakarta-sans-600.woff2](fonts/plus-jakarta-sans/plus-jakarta-sans-600.woff2), [plus-jakarta-sans-700.woff2](fonts/plus-jakarta-sans/plus-jakarta-sans-700.woff2) |
| Dela Gothic One | 1 | [dela-gothic-one-400.woff2](fonts/dela-gothic-one/dela-gothic-one-400.woff2) |
| Space Mono | 1 | [space-mono-400.woff2](fonts/space-mono/space-mono-400.woff2), [space-mono-700.woff2](fonts/space-mono/space-mono-700.woff2) |
| Mulish | 1 | [mulish-400.woff2](fonts/mulish/mulish-400.woff2), [mulish-500.woff2](fonts/mulish/mulish-500.woff2), [mulish-600.woff2](fonts/mulish/mulish-600.woff2), [mulish-700.woff2](fonts/mulish/mulish-700.woff2) |
| AR One Sans | 1 | [ar-one-sans-400.woff2](fonts/ar-one-sans/ar-one-sans-400.woff2), [ar-one-sans-500.woff2](fonts/ar-one-sans/ar-one-sans-500.woff2), [ar-one-sans-600.woff2](fonts/ar-one-sans/ar-one-sans-600.woff2), [ar-one-sans-700.woff2](fonts/ar-one-sans/ar-one-sans-700.woff2) |

Google Fonts families are distributed under open licenses (SIL Open Font License for most; check the family page on fonts.google.com for the exact license text before redistributing a font on its own). Element code was not rewritten to point at these files; add your own `@font-face` rules when you use an element.

Other families named by elements are operating-system or proprietary fonts that cannot be redistributed here (Arial, Segoe UI, Verdana, Helvetica, Courier New, Franklin Gothic Medium, Gill Sans, Lucida Sans, Trebuchet MS, Menlo, Consolas, Bahnschrift, Whitney, Impact, Calibri, Comic Sans MS, Times New Roman, and a few personal-use display faces). Those elements render with the named font where the viewer system has it, and fall back otherwise — the same behavior as upstream.

## External references

A scan of all elements found no external scripts or stylesheets. Remaining external references, left as-is in the archived code:

| Reference | Elements | Note |
| --- | ---: | --- |
| `https://uiverse.io/build/_assets/astronaut-WTFWARES.png` | 28 | Uiverse site artwork used inside a card design; license not stated upstream, so not copied. Replace with your own image. |
| `https://uiverse.io/logo-png.png` | 1 | Uiverse logo; not copied. |
| `https://via.placeholder.com/150` | 1 | Placeholder image service. |
| Figma signed image URL (`s3-alpha-sig.figma.com`) | 1 | Signed URL expired 2024-06-09; already dead upstream. |
| Social/profile links (Instagram, Twitter/X, Discord, GitHub, CodePen, etc.) | ~100 | Plain `<a href>` links inside element markup, mostly Uiverse social accounts. |
| `http://www.w3.org/2000/svg` | 1022 | SVG namespace identifier, not a fetched resource. |

