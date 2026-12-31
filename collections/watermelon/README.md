# Watermelon UI

Collected from [WatermelonCorp/watermelon-platform](https://github.com/WatermelonCorp/watermelon-platform) (site: [ui.watermelon.sh](https://ui.watermelon.sh)) at upstream commit 8868aa5d03834302ca9bbf8638d53750dbecb153 on 2026-12-31. Copy-only archive; nothing was executed, installed, or built, so runtime correctness is upstream and unverified here.

## License

MIT, Copyright (c) 2026 Watermelon Platform Contributors. The upstream LICENSE is reproduced verbatim in [LICENSE](LICENSE).

## What is collected (849 items)

| Category | Items | Local path |
| --- | ---: | --- |
| Animated components | 131 | src/data/contents/animated-components/ (+ MDX metadata in src/data/contents/registry/) |
| Blocks | 189 | src/data/contents/blocks/ (22 categories) |
| Base components | 516 variants in 30 categories | src/data/contents/components/ |
| Dashboards | 12 | src/data/contents/dashboards/ |
| Templates | 1 | src/data/contents/templates/ |

Full per-item index: [INDEX.md](INDEX.md) (849 rows). Upstream relative paths are preserved.

Shared dependencies the collected code imports are included: src/components/base-ui/ (55 files), src/components/ui/ (58), src/components/landing/ (16, composed by the landing-01 template), src/lib/utils.ts, src/lib/hugeicons.ts, src/hooks/use-mobile.ts, src/hooks/use-pagination.ts, src/assets/logo-icon.tsx, src/data/components-registry.ts, and the theme styles src/index.css + src/styles/ (CSS variables the components rely on).

Excluded: the platform site (src/pages, layout, routing, App/main), mcp/, worker/, scripts/, docs/, skills/, plugin folders, public/ site assets, package and config files, .env.example, and src/components/animate-ui (not imported by collected code).

## Stack and dependencies

React 19, TypeScript, Vite, Tailwind CSS 4, Motion. Upstream distributes items as shadcn registry entries (npx shadcn@latest add https://registry.watermelon.sh/r/<name>.json); MDX frontmatter in the collection lists per-item dependencies and install commands. Most-used npm packages across collected code: react, react-icons, lucide-react, motion, @hugeicons/react, framer-motion, sonner, react-use-measure, @tabler/icons-react, next-themes, radix-ui, recharts, react-day-picker, react-hook-form, zod.

## Fonts

Collected code references Geist, Geist Mono, Instrument Serif, and Playfair Display (via @fontsource imports and Google Fonts CSS imports in a few blocks/dashboards), and src/index.css loads Inter. All five families are openly licensed (SIL OFL 1.1); latin woff2 files were downloaded from the Fontsource CDN into [fonts/](fonts/): geist (400-700), geist-mono (400-600), inter (400-700), playfair-display (400-800, normal + italic), instrument-serif (400, normal + italic) — 23 files. Element code was not rewritten; self-host these files or keep the upstream CDN imports when reusing a component.

## External references (documented, not copied)

MDX metadata points at preview images/videos on assets.watermelon.sh and install JSON on registry.watermelon.sh (814 and 961 references). Demo content also hotlinks images.unsplash.com, i.pravatar.cc, api.dicebear.com, unavatar.io, picsum.photos, flagcdn.com, avatars.githubusercontent.com, randomuser.me and similar placeholder/avatar services; those are demo media with unclear redistribution terms and were not copied. A component reused as-is may therefore still load remote demo images until they are replaced.
