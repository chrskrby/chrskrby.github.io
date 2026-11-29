# reductive structural typography

What is the least we need to define about a letter for it to remain that letter?

A parametric typeface and composition tool. Each character is reduced to a map of its essential strokes and how they join. Lengths, proportions, weights and corners are free to vary within that structure, and letters nest and interleave to fill a composition.

**Live:** https://chrskrby.com/typography/
By Chris Kirby, first made 21 November 2026.

## Files

- `index.html`: the whole tool. No build step and no dependencies: open it in a browser and it runs.
- `RULES.md`: the spec. How it behaves, and why.
- `CHANGELOG.md`: what changed in each version, with dates.

## The code

- **The engine** is the first `<script id="engine-js">` block. It has no DOM: character maps (the `def(...)` lines, one per map), the layout search (`Composer`), fill, making room for weight, corner rounding and path output.
- **The page** is the second script: controls, colour, motion, export and the about page.
- **Layout runs in a Web Worker** built from the engine block's text, so an engine edit applies to both. If the worker can't start, layout runs on the main thread.

## Licence

- **Code:** MIT (see `LICENSE`). Use it, change it, share it; keep the copyright notice.
- **Writing** (this readme, `RULES.md` and `CHANGELOG.md`): [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Reuse it with credit to Chris Kirby.

Fork it and play. To suggest a change back, open a pull request.
