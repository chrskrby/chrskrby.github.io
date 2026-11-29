# Changelog

Reductive structural typography, by Chris Kirby. Every version was saved as it was made; dates are Melbourne time. How the current version behaves is in RULES.md, which uses the same rule numbers referred to here.

## v33 · 29 Nov 2026

- **link** button: copies a link that opens the composition exactly as it is, motion included. Links always point at https://chrskrby.com/typography/, whichever copy of the tool made them.
- Exported png and svg files carry the site's address as their source.
- The page title no longer carries the version number.

## v32 · 29 Nov 2026

- First version published at https://chrskrby.com/typography/.
- About page: the motion paragraph cut to two sentences, since people are meant to explore and need enough to start, not how it works. The shape line now says the composition always fills its proportions.

## v31 · 29 Nov 2026

- Text morphing reworked into three phases, every letter together: retract, travel, grow. Only strokes that join the same way in both shapes travel, so letters never fall apart mid-change: none of 1,566 tested frames had a letter in pieces, against about three quarters of frames in v30.
- Letters pair by character, in order, so a retyped word matches letter for letter. A leftover letter grows in place from its most central stroke; in v30 it peeled off its nearest neighbour as a copy, which showed doubled letters (two r's, two s's) whenever pairing failed.
- Each letter moves on one curve for all its numbers. Before, each number had its own curve, and through three or more keyframes a letter's joints could drift apart mid-way.
- A corner that is an L in one shape only squares off and rounds while strokes retract and grow, not mid-travel, which had cut the stroke running past it into fragments. A rounding fades if a stroke runs past its corner.
- Shape is held exactly, on an even scale from 1:4 through a square (the slider snaps there) to 10:1. Before, shape was only the layout's target, and outlines were off by about 40% at the median; the middle of the slider also changed abruptly. A single letter at 10:1 now becomes a long flat strip. Default 659, the same proportions as the old 560.
- Recipe format 2. Older files are translated to the new shape scale, and reopen at the proportions they were saved at, laid out a little differently.

## v30 · 29 Nov 2026

- Text morphing: letters pair between keyframes, and a letter that goes and one that comes nearby morph into each other. New strokes grow out of the strokes they join, ring by ring, at full weight; strokes that go retract outermost first. Skeletons record which strokes join.
- A rounded corner is never bigger than either of its strokes while they grow.

## v29 · 29 Nov 2026

- Editing a keyframe's text keeps the letters that survive the edit: chaos → champ keeps c, h and a.
- Letters typed separately pair by character during playback.
- A new letter grows in place, stroke by stroke from each bar's centre, at full weight. v28 shrank a missing letter to a point at its centre, which read as zooming.
- Rounded corners appear only once both their strokes reach them.

## v28 · 29 Nov 2026

- Each keyframe has its own text; the text box edits the selected one. A copied keyframe keeps its letters' identities, so a letter in two keyframes travels between them; one in only some keyframes grows in or shrinks away.
- Framing became the keyframes' own outlines, blended between them. v21–v27 framed each moment around the letters on screen, which zoomed growing letters up, so typing on looked like thickening, not growing.
- Recipes store each keyframe's text and letter ids.

## v27 · 29 Nov 2026

- Touch screens: finger-sized targets for the action buttons and keyframe squares, without changing how they look. ↻ a size up.

## v26 · 29 Nov 2026

- Fixed: below density 0.55 the canvas had stopped updating while typing (since v21), so Enter or ↻ was needed.

## v25 · 29 Nov 2026

- Making room grows the composition where heavy strokes need it, then stretches the other axis back to the shape.

## v24 · 28 Nov 2026

- Making room kept the layout's own outline and shared weight out within it. Tall and narrow shapes came out thin with large voids, because one-step gaps used up the space. Replaced in v25.

## v23 · 28 Nov 2026

- Make room for weight: letters are pushed apart so every stroke gets its full weight. Before, weight was clamped to the space left, and at heavy weights about a fifth of strokes lost weight, so stems that should match came out at different widths. v23 pushed outward only, so heavy verticals could turn a square into a long strip.

## v22 · 28 Nov 2026

- Keyframes are independent: each is laid out from its own settings and seeds, exactly as its still. v21 held every letter to the first keyframe's map, so later keyframes didn't match their own stills, and copying, deleting or rerolling the first keyframe changed the others.
- A letter whose map changes morphs stroke by stroke instead of swapping.
- The actions moved onto their own line under the sliders.

## v21 · 28 Nov 2026

- Motion: keyframes on a line, +, −, play, loop, length and square video export. Suggested by a friend on 24 Nov; built as the minimal version.
- Corners grow from square (a square corner is a radius of 0) instead of the letter swapping.
- A fixed frame around every keyframe was tried and dropped: keyframes of different sizes ended up small and off in a corner.

## v20 · 25 Nov 2026

- About page: svg, png and open moved from the parameters into "using it".

## v19 · 25 Nov 2026

- No notes kept.

## v18 · 25 Nov 2026

- New defaults, chosen to look clean and invite playing with composition first, before stress and uneven weights. Grain 5 by default (4 before).

## v17 · 25 Nov 2026

- c alternate: the G flipped top to bottom.

## v16 · 25 Nov 2026

- About page in Chris's own words.

## v15 · 25 Nov 2026

- Renamed reductive structural typography (Parametric Typography before).

## v14 · 25 Nov 2026

- Contrast renamed stress, the type-design term.

## v10–v13 · 25 Nov 2026

- Colour slider tuning: v11's middle was about twice as steep as now and read as a jump; v12's was about half and read as muddy. Other notes not kept.

## v9 · 24 Nov 2026

- Weight direction, called contrast at first: thick horizontals, mixed, thick verticals. Diagonals weighted by angle.

## v2–v8 · 21–23 Nov 2026

- Early development; detailed notes weren't kept. By 22 Nov the tool had the numbered composition rules, nesting, shape, stretch and density, alternate maps, and tweening between layouts.

## v1 · 21 Nov 2026

- First version, as Parametric Typography: characters defined by maps, a canvas, a text field, sliders and svg download.
