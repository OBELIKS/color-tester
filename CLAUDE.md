# E-ink Color Tester

## Purpose
One static web page (`index.html`) for choosing pen and highlighter colors that look good on colour and
black-and-white e-ink screens. Users test colors in the browser on the device and copy the hex codes into
their note apps. See [README.md](README.md). Published with GitHub Pages from `main` (root).

## Run / test
No build, no dependencies. Open `index.html` in a browser (a `file://` URL works). To check it headless,
use Playwright: load the page, star a few colors, open `#c/0080FF` and `#fav`, and confirm there are no
console errors. Real colour rendering can only be judged on an e-ink device.

## Code map
Everything is in `index.html`: CSS in `<style>`, the app in one `<script>`.
- Storage: `LS` wrapper over `localStorage` (keys `ect-favs`, `ect-custom`, `ect-opts`)
- Color math: `hex2rgb`, `rgb2hex`, `hsl2hex`, `hex2hsl`, `luma` (Rec. 601 gray), `norm` (hex input)
- Palettes: `SETS` (key → [label, generator])
- Patterns: `wave`, `strokesSVG`, `shapesSVG`
- Views: `renderGrid` (`card`), `renderDetail` (`varCell`), `renderFavs`; router `render()` on `location.hash`
  (`#`, `#c/RRGGBB`, `#fav`); one delegated click handler for all buttons

## Conventions
- Keep it one self-contained file: no frameworks, no CDN, no build step, so it works offline on the device.
- E-ink first: white background, black UI, no animations or transitions, no hover-only controls, tap targets ≥ 44 px.
  Re-render keeps the scroll position (`rerender`) to avoid extra full-screen refreshes.
- Stroke widths are CSS px: SVG patterns have no `viewBox`, so widths are not scaled.
- Anything that deletes user data (favorites, custom colors) asks with `confirm()` first.
- Do not rename the `localStorage` keys: users' saved favorites depend on them.
- Pull requests go against `main`; list user-facing changes under `## Unreleased` in `CHANGELOG.md`. `main` gets
  one squashed commit per release: accepted PRs are applied in the development repo, closed, and ship with the next release.
