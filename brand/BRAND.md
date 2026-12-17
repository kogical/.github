# Kogical brand kit

## Logo
- `logos/svg/kogical-logotype-on-dark.svg`: main logotype, used in the site header
- `logos/svg/kogical-logotype-on-light.svg`: logotype for light backgrounds
- `logos/svg/kogical-mark-on-dark.svg` / `-on-light.svg`: the gear mark alone (footer uses on-dark)
- `logos/svg/kogical-app-icon-rounded.svg` / `-square.svg`: app icons (rounded one is the favicon)
- `logos/png/`: raster exports. Marks and icons at 64/192/512/1024 px, logotypes at 600/1200/2400 px wide
- The logotype is outlined paths, so no font is needed to render it.

Logo colors: blue `#5b9cf6` (same as cobalt), light `#e6edf3`, dark `#0e1114`.

## Banners
1280×400, pixel art: a cog-wheeled engine with the logotype on its boiler pulls a cog wagon, a plain car and a boxcar across a trestle. No project names, so they don't need updating when a project is added.
- `banners/svg/kogical-banner-links.svg`: tagline plus GitHub and kogical.com links. For READMEs and the website.
- `banners/svg/kogical-banner-roblox.svg`: tagline, no links or URLs. For Roblox, where off-platform links aren't allowed.
- `banners/svg/kogical-banner-clean.svg`: train only, no tagline or links.
- `banners/png/`: raster exports of each at 1280 and 2560 px wide.
- All text is outlined paths, so no font is needed to render them.

## Typography (Google Fonts, SIL OFL)
| Role | Family | Weights | Used for |
|---|---|---|---|
| Display | Fraunces (optical size 9–144) | 500, 600 | h1–h3 |
| Body | IBM Plex Sans | 400, 500, 600 | everything else |
| Mono | JetBrains Mono | 400, 500 | code, meta lines |

https://fonts.google.com/specimen/Fraunces
https://fonts.google.com/specimen/IBM+Plex+Sans
https://fonts.google.com/specimen/JetBrains+Mono

## Colors
Dark-only. oklab is the source of truth; hex is the sRGB equivalent.

| Token | Hex | Role |
|---|---|---|
| canvas | `#000000` | page background (browser theme-color `#010102`) |
| surface | `#0b0e12` | raised panels |
| well | `#050709` | inset areas |
| line | `#1a2027` | hairlines |
| line-strong | `#354250` | emphasized rules, link underlines |
| ink | `#eef2f5` | primary text |
| ink-soft | `#a1aebc` | secondary text |
| ink-muted | `#7d8d9e` | meta text |
| cobalt | `#5b9cf6` | accent: cog dial, gear diagram, focus ring, logo |
| detent | `#2dd4bf` | teal accent, mechanism only |

Full values in `tokens/kogical.css` and `tokens/kogical.json`.

## Rules of thumb
- Dark only, no light mode.
- Accents belong to the mechanism. Text, links and hover states stay in the ink grays; links get an underline, not a tint.
- Rounded pills only for interactive controls. Content sits on the 32px drafting grid with hairlines.
- Concrete copy over slogans. Plain words first, tech names in the small meta lines.
- No middle-dot separators, go easy on em dashes.
