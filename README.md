# E-ink Color Tester

**Open it: https://obeliks.github.io/color-tester/** (works offline once saved: it is one HTML file).

A single-file web page (`index.html`) for finding pen colors that look good on e-ink screens
(color Kaleido/Gallery screens and black-and-white ones). Use the hex codes you pick as pen colors in your note-taking apps.

## How to use

1. Open the link above in the browser **on your e-ink device**, or copy `index.html` to the device and open it there.
2. Choose a palette (hue wheel, hue × lightness, dark pens, muted, highlighters, 16 grays) or add your own hex color.
3. Each card shows pen strokes from 1 to 7 px, text, and a highlighter sample. Tap ☆ on colors that look good.
4. **Test & fine-tune** opens a larger test page: strokes up to 12 px, shapes, hatching, text sizes,
   fills next to black and gray, the highlighter at 30, 50 and 100 %, and a grid of **variations** (lightness × saturation and hue shift).
   Tap a variation to switch to it. At the bottom it is drawn next to your favorites, so you can check that it looks different from each one.
5. **★ Favorites** shows all your picks together and lets you reorder them. You can copy or download the hex list from there.

Other features:
- **Grayscale sim**: preview on a PC how colors look on a black-and-white e-ink screen. Each card also shows its gray level out of 16.
- **Refresh screen**: a black and white flash that clears ghosting.

Favorites and custom colors are saved in the browser's localStorage, so they are kept only on that device and in that browser.
Clearing the browser data deletes them, so export your list first.

## Contributing

[CLAUDE.md](CLAUDE.md) holds the working notes for contributors: how to run and check the page, a code map and
the project's conventions. Coding assistants such as Claude Code read it automatically, but it is plain Markdown.

Open pull requests against `main` and list user-facing changes under `## Unreleased` in
[CHANGELOG.md](CHANGELOG.md). `main` receives one commit per release, so accepted pull requests are
applied by the maintainer and ship with the next release; the pull request is then closed, not merged.

## License

Copyright (C) 2026 OBELIKS

This program is free software: you can redistribute it and/or modify it under the terms of the
GNU General Public License as published by the Free Software Foundation, either version 3 of the
License, or (at your option) any later version. See [LICENSE](LICENSE).
