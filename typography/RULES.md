# Reductive Structural Typography — Rules

The spec: how the tool behaves, and why. By Chris Kirby, first made 21 November 2026. Describes v33. What changed in each version, and when, is in CHANGELOG.md.

## Terms

- **Character**: a letter or number.
- **Map**: a character's construction. It says which segments exist and how they join. A character has one or more maps.
- **Glyph**: a map with sizes, positions and weights filled in.
- **Font**: one setting of the controls. It's a range of possible glyphs rather than a fixed set. Every render is a random sample from it, and a seed pins one sample down.
- **Composition**: the placed glyphs for a word or phrase.
- **Square**: the letter grid. A default glyph is 1 × 2 squares.
- **Step**: the fine grid. Each square is *grain* steps wide (5 by default). Every line sits on a step, and spacing is measured in steps.
- **Keyframe**: its own text, every setting and every letter's seed, at a position along an animation. See Motion.
- **Skeleton**: a glyph as numbers: every stroke's rectangle, then a radius for every L-corner (0 = square), plus which way each stroke runs and which strokes join. Measured in 1/60 square, which is the same at every grain. Two glyphs with the same map have skeletons of the same shape, so they can morph number by number. Two with different maps are lined up stroke by stroke first (see Motion).

## Construction

1. A map fixes only which segments exist and how they join: corner (L), T, cross (+), or free end.
2. Segments are horizontal or vertical. Only V and X use diagonals.
3. Segment lines sit on the fine grid. Parallel lines within a glyph are at least 1 step apart.
4. Lengths and join positions are free. A T-join must stay strictly inside the segment it meets. Rule 3 guarantees this.
5. Default sizes, in squares:
   - 1 × 2 for most characters.
   - 2 × 2 for m, w, x, k, R (alternate) and N (alternate).
   - 2 × 1 for v.
   - 2 wide for anything with a centred stem: T, +, I (alternate), Y (alternate).
6. V is always symmetric: its apex sits midway between its two tops.
7. Characters that share a map share a glyph: g/9, o/0, i/1, s/5, z/2, B/8, q/9 (alternate), u/v (alternate). Height carries no meaning, so there's no x-height.
8. The app picks between a character's maps, favouring the primary one. Case is ignored. Every keyframe picks for itself.

## Weight

9. Every segment has its own thickness, drawn from the weight range. With **even** ticked, every segment gets the same thickness.
   - **Stress** decides which strokes get the heavy end of the range. Stress is the type-design term for the direction strokes thicken in:
     - In the middle (the slider snaps there), each stroke takes a random weight from the range.
     - Towards thick verticals, vertical strokes blend towards the maximum and horizontal strokes towards the minimum. At the end of the slider the split is complete.
     - Towards thick horizontals, it's the reverse.
     - Diagonals are weighted by angle: a steep V arm behaves almost like a vertical, a shallow one like a horizontal.
     - Stress needs a weight range. It's switched off while every stroke has the same weight: with even ticked, or with both weight handles on the same spot.
10. Strokes grow inward:
    - A stroke on the glyph's outer edge grows inward.
    - An inner stroke that borders a closed counter on one side grows into that counter.
    - Any other stroke grows equally both ways.
11. Thickness is relative, not capped. The layout makes room for each stroke's full weight first, then stretches to the shape (see Making room), so these limits rarely bite. They still apply, as a last resort, wherever room couldn't be made:
    - Within a glyph there is always a gap of at least 0.15 steps between strokes.
    - A stroke never grows past the far end of a stroke it joins. This keeps a c's mouth open at heavy weights.
    - Strokes of different glyphs never overlap unless the glyphs touch. Clearance counts a neighbouring stroke's full thickness, not just its centre line.
12. Diagonal thickness is measured across the stroke, so V and X match straight strokes optically. Their ends are cut flat.

## Composition

13. Glyphs never cross or overlap. The gap between glyphs is set by Density:
    - Touching at the top end.
    - Then a 1-step hairline, which stays small compared with the letters.
    - Widening as density drops, to about 3.5 squares at the sparse end.
14. Reading order: each glyph's **anchor** is the leftmost point of its topmost line. Within a line, anchors go strictly left to right.
    - **Dense (density 0.65 up):** no letter rises above its word's first letter, except along a slope of up to 30° going right. This makes the first letter's top the word's top-left. Later letters can still nest below it and climb back to the top. Fill and free ends obey this too.
    - **Sparse:** only the left-to-right rule applies, so a first letter can sit lower as long as it's further left.
15. A glyph may sit inside a closed counter of an earlier glyph, never a later one.
16. *Preference, not a rule:* the solver favours each glyph's centre sitting right of the previous glyph's centre.
17. **Breaks.** Separators are never drawn, and lines never wrap on their own. A break only changes what may cross it:

    | Typed | Break | Across it |
    |---|---|---|
    | nothing | within a word | Full nesting |
    | space | interleaved word break | Letters may slot around each other, but no letter's box overlaps a letter's box from the other word, so nothing nests |
    | two spaces | clean word break | The next word sits entirely right of everything before it on the line |
    | `/` | interleaved new line | The new line starts at the left edge. The boundary is jagged, checked line by line: in its own column, a letter sits below the letters of each earlier line. Where an earlier line has nothing in that column, the letter sits below that whole line, so it can't rise up beside the line above. Every anchor sits below every anchor in earlier lines |
    | `//` | clean new line | The new line sits entirely below everything before it |

    Any other character that isn't a letter or digit counts as a space. Free ends and fill (rules 19–20) respect every boundary.
18. Nothing else may enter a V's or X's bounding box.
19. **Free ends (seal-script rule):** from density 0.65 up, no stroke ends in empty space. Every free end runs on until it reaches the composition's edge or the gap before the next letter. This comes from nine-fold seal script, where strokes fold to fill the seal. Rules 13–18 still apply. Below 0.65, free ends keep their sampled lengths.
20. **Fill:** after layout and free ends, glyphs grow into empty space within the composition's bounds. They extend free ends, push edges outward and widen the V and X. Growth stops at the gap from rule 13, and rules 14–18 still apply.
    - Fill is full strength from density 0.9 up.
    - It fades out by density 0.55, so sparse compositions keep their raw variation.

All of rules 13–20 hold for every still and every keyframe. They don't hold between keyframes (see Motion).

## Corners

21. L-corners can be rounded, where two strokes meet end to end, and so can the bottom of the V. T-joins, crosses, free ends, the tops of the V and the X stay square.
22. **Corners** sets the share of L-corners that get rounded. Each rounded corner draws its radius from the **radius** range. With **even** ticked, every rounded corner uses the same radius. Radius is switched off while corners is at none, since nothing is rounded.
23. The radius is set on the outer edge as R. The outer curve is always a circle.
24. The inner corner's two radii are (R − vertical thickness, R − horizontal thickness).
    - If either is 0 or less, the inner corner stays sharp. This happens when R doesn't exceed the thicker stroke.
    - Otherwise the corner becomes a bent band. Its inner curve is an ellipse, or a circle when the two thicknesses match.
25. A radius can't run past the next join along either stroke.
    - Where both ends of an edge are rounded, their radii share the edge's length in proportion.
    - Against a free end, the curve may use the whole stroke, making a quarter-circle arm.
26. A bent band reaches into the space inside the corner. It's kept clear of other strokes, measured against their drawn thickness, falling back to a sharp inner corner if needed.
27. The V's apex follows the same idea:
    - The outer curve is a circle tangent to both outer edges, shortened if needed so it fits within the arms.
    - The inner notch is the concentric circle, with radius R minus the thicker arm. If that's 0 or less, the notch stays sharp.
28. Rounding is drawn only: it doesn't change the layout.
- A square corner is a corner with a radius of 0. So when corners or radius change, a corner grows its radius from nothing instead of the letter swapping.
- While strokes grow or shrink in motion, a rounded corner appears only once both strokes reach it, and it is never bigger than either stroke, so a corner rounds progressively as a stroke grows out of it. If a stroke runs past its corner for a moment, the rounding fades as it does and trims what's past it, so nothing is left hanging.

## Making room

Layout places strokes as lines on the grid. Before drawing, it makes room for every stroke's full weight, then holds the outline to the shape setting. Without this, weight would be clamped to whatever space was left (rule 11), and at heavy weights stems that should match would come out at different widths.

29. **The arrangement is kept.** Every letter's own rails stay in the same order, at least one step apart, so its map, joins, counters and growth directions don't change. Reading order (rule 14), breaks (rule 17), counters (rule 15) and V/X boxes (rule 18) are kept as well.
30. **Push apart, sideways then up and down.** Wherever two strokes face each other across a gap, rails are pushed apart until there is room for both strokes' full weights plus the gap: 0.15 steps within a letter, the density's drawn gap between letters, and never less than the density's grid gap (rule 13). A stroke that would grow past the far end of a stroke it joins lengthens that stroke instead (a c's arms grow to fit its stem). Pushes go only forward, in whole steps, so lines stay on the grid. Up to three rounds.
31. **Stretch to the shape.** Pushing grows the composition along the axis that needed room (heavy verticals widen it). Then the short axis is stretched until the outline has exactly the shape setting's proportions: every rail along it spreads by the same factor, rounded to the grid, so no gap shrinks and the order of everything is kept. Letters get taller (or wider) at full weight, and the hairline gaps along the axis that needed room stay hairlines. A second push repairs anything the rounding nudged (the V's apex is recentred); up to three rounds. The drawn outline lands within 0.6% of the setting at the median, 8% at worst (at 10:1, from grid rounding).
32. **Grow back.** Letters then grow into any space that opened (fill and free ends, rules 19–20), except that a step is only taken if it takes no weight from anything.
33. **The shape is a hard constraint.** Every composition is stretched to it, not only ones that needed room. A text too short to arrange in the shape is stretched to fill it: a single letter at 10:1 becomes a long flat strip. Where a text can't stretch at all (a lone i is one rail wide), it keeps its own proportions.
34. **Safety net.** If the pushes can't settle, the last complete round is kept. If making room would break a rule the layout kept, the layout is used as it was and weight clamps (rule 11).
- **Why grow first?** Sharing weight out within the layout's own outline doesn't work in tall or narrow shapes. There the layout can be only about two grid steps per letter wide, and every gap and every rail spacing costs at least one whole step whatever the weight, so those fixed costs use up the box and weight gets the leftovers: thin strokes and large voids. Growing first adds grid steps where the weight needs them, so the one-step gaps become hairlines next to heavy strokes; stretching then restores the shape. Growing evenly is not the same as thinning, because the one-step costs don't shrink.
- **Costs:**
  - Letters drift from their sampled proportions at heavy weights, and stretched letters can get very tall (or wide). With full vertical stress, horizontals keep their own light weight, so in a tall stretch they read as hairlines.
  - There's no barrier: weight keeps getting heavier until compositions are close to solid.
  - Weight and stress move letters, and change letter proportions, but not the outline's shape. Keyframe animation morphs between keyframes, so it stays smooth.
  - Speed: typically 60–80 ms per layout; long texts at extreme shapes and maximum weight take up to about 1.5 s (in the background, so the controls stay responsive).
- The about page's specimens make room too.
- Tested on 350 random compositions across texts, weights 0.07–0.8 squares, all stresses, densities 0.4–1 and grains 2–6: no composition breaks a rule, strokes keep 99.8% of their weight on average, and with even weight every vertical draws at the same width.

## Colour

- One slider picks a pair of colours: the ink (letters and every control) and the paper (everything else). Nothing else on the page uses any other colour.
- **Left end:** black on white, the default. **Right end:** white on black.
- **In between:**
  - Both hues run **backwards** from coral (OKLCH hue 25). The paper goes **twice** round the wheel and the ink **four times**, so the pairings keep changing.
  - Ink and paper are **opposite hues** at both ends and at the centre, where their lightness meets.
  - They **share a hue** at the quarter points, where there's plenty of lightness between them, giving tonal pairs like red on pink and pink on rust. Any extra ink turn must pass through the paper's hue somewhere; four turns keeps that well away from the centre. (Three would put it at the centre, where the letters would vanish.)
  - Running backwards means dark inks open in crimson, purple and blue, which stay vivid when dark. Light inks close in yellow and peach, which stay vivid when light.
  - Lightness carries dark ink on pale paper through to pale ink on deep paper. Saturation is high through most of the range.
- **Curves:** lightness for both colours is steep at the ends and gentle through the middle.
  - Each half of a curve blends a tangent curve, for the steep end, with a straight line that fixes the middle slope. Both halves meet at that slope, so there's no kink at the centre.
  - Middle slopes per full slider: ink 0.5, paper 0.6 of the lightness scale. That's enough to keep the two colours apart without the paper jumping. About twice as steep reads as a jump; about half as steep reads as muddy.
  - Black and white tip straight into colour: by 10% the ink is a clear colour. Saturation falls away only in the last few percent at each end.
- **The crossing:** the swap from dark-on-light to light-on-dark has to pass through equal lightness at the centre (both at OKLCH lightness 0.65). Lightness contrast is low from about 41% to 59%. There, ink and paper are told apart by opposite hues at high saturation.
- **How it's built:** the ramp is defined in OKLCH, a perceptual colour space, so the flow looks even to the eye, like the mixer in the Paper app. Colours that sRGB can't show are reduced in saturation, keeping lightness and hue.
- **Between keyframes** colour mixes straight from one keyframe's pair to the next, not along the slider (see Motion).
- **Export:** files carry both colours: in the SVG, a `background` rectangle in the paper colour and the letters in the ink colour; the PNG and video are drawn in the same two.

## Motion

Opened from **motion** in the actions. It adds one row above the text; closed, the tool is the still tool.

- **A keyframe** is its own text, every setting and every letter's seed.
- **Editing:** the selected keyframe (filled square) is what's on screen, and the text box and every control edit it, live. There's no "set key" button. ↻ rerolls only the selected keyframe, so two keyframes that differ only in seeds make a reshuffle move. Fixing a typo fixes it in the selected keyframe only.
- **Letters keep their identity.** + copies the selected keyframe's letters as they are, so a letter present in two keyframes is the same letter and travels between them. Every new letter is new to every keyframe.
  - **Editing keeps letters.** With motion open, the text box matches the new text against the old, letter by letter in order (longest common subsequence, ignoring case), so letters that survive an edit keep their identity and look. Select all and type chaos → champ keeps c, h and a; deleting a letter and typing it back gets the same letter back. Only unmatched letters are new. With motion closed, retyping a letter gives a new one.
- **Text morphing.** Between neighbouring keyframes, letters are paired, in this order:
  1. **The same letter.**
  2. **The same character, in order**: the longest run of matching characters between the two texts. A word retyped, so its letters are new, still matches letter for letter.
  3. **A letter that goes and a letter that comes**, within about a third of the outline of each other: one morphs into the other, nearest pairs first (the same character wins a tie).
  - Pairs 1 and 2 hold if the texts are similar (the same, or at least half their letters shared in order) or the letters stay near. Otherwise a letter that would cross the composition (more than 0.75 square away and more than a fifth of the outline) counts as two letters, one going and one coming, so a c doesn't slide from the start of chaos to the middle of reductive.
  - **Any letter left over grows in place** (or retracts in place) from its most central stroke.
- **Three phases.** A step between keyframes in which any stroke comes or goes runs in three phases, every letter together:
  1. **Retract** (a quarter of the step): strokes that go retract, outermost ring first, all letters finishing together.
  2. **Travel** (half the step, eased): the strokes the two shapes share move from the old geometry to the new, on a straight blend. The framing moves with them.
  3. **Grow** (a quarter of the step): new strokes grow, innermost ring first, all letters starting together. Rings share their phase's time evenly, at a steady pace.
  - Phases that don't happen are dropped and the rest share the time (typing on is all growing). A step where nothing comes or goes keeps the smooth curve through the keyframes.
  - **Shared strokes** pair up as in a variant change (nearest stroke of the same direction, within each letter's own box), but only the largest group of them that join each other the same way in both shapes travels. A paired stroke outside that group retracts and grows back. So a letter is always in one piece: tested on 1,566 frames of random morphs, none falls apart.
  - **Growing:** a new stroke grows out of a stroke it joins, from the point where they meet, at full weight and its own length. Rings: the strokes joined to what stays first, then those joined to them. A letter growing in place starts from its most central stroke, from that stroke's middle: a k grows its bar, then its stem and risers together; an s grows its middle bar, then its two uprights, then its top and bottom. An end hidden inside the stroke it grows from is there from the start, so a corner rounds as the stroke grows round it.
  - Retracting and growing happen in one keyframe's exact geometry, never while strokes travel, so strokes always grow out of what's drawn, rounded corners included. A corner that is an L in one shape and not the other squares off at the end of retracting and rounds at the start of growing; rounding it mid-travel would cut the stroke running past it into fragments.
  - A v or an x can't share strokes with bars: it unfolds from its apex (or grows from its centre) in place while letters grow, folds while they retract, and only morphs into another v or x.
  - An empty keyframe is allowed. A v and its u cup can't morph and switch halfway, so a missing one simply isn't drawn.
- **The line is the whole video.** Keyframes sit on it as positions, not times, so changing the length stretches everything and adding a keyframe never retimes the others. It always fits the width.
  - The first keyframe is pinned to the start and can't be dragged.
  - The others drag freely; dragging one past a neighbour reorders them. With a keyframe focused, ← and → nudge it 1% (10% with shift), and Delete or Backspace deletes it.
  - **After the last keyframe:** with loop off, the video holds on the last frame. With loop on, it's the trip back to the first, shown as a hollow mark at the end of the line. The hollow mark can't be moved or edited; drag the last keyframe to change the trip. Flipping loop moves nothing.
- **+** copies the selected keyframe and drops the copy halfway to the next one, or halfway to the end if it's the last. The copy is selected. Up to 12 keyframes.
- **−** deletes the selected keyframe. If it was the first, the next one moves to the start.
- **play / stop** plays from the start. Changing any control, the text or the selection stops it, so you see the keyframe you're editing. With loop off it rests on the end for 0.6 s, then returns to the selected keyframe.
- **loop** is on by default.
- **length** is the whole video, 1 to 30 s on a curved scale (default 6 s), shown beside the label: to 0.1 s below 10 s, whole seconds above. No other timing controls.
- **Every keyframe is independent.** It's laid out from its own settings and seeds only, exactly as the still it would be. So + makes an exact copy, rerolling one keyframe never changes another, and deleting the first leaves the next one as it was.
- **A letter that changes map between keyframes morphs stroke by stroke**, rather than swapping. Each stroke pairs with the nearest stroke of the same direction in the other map, measured within each glyph's own box. A stroke with no partner shrinks to a point where it sat, or grows from one. A corner keeps its radius where both its strokes and the join carry over, and goes square where they don't. Each keyframe still draws exactly its own letter. Variant changes are rare: the solver favours primary maps.
  - The one exception is v and its u-cup alternate (a diagonal against bars): it switches halfway.
  - The same morph runs in the short tween when a slider change makes a letter change map, in still mode too.
- **In-between frames don't follow the rules.** Each keyframe is laid out as usual. Between them, the skeletons morph number by number, so letters can briefly overlap or pass through each other.
- **The curve:** one smooth curve through every keyframe that never overshoots. There are no easing controls.
  - **Each letter has one curve for all its numbers**, so strokes that join stay joined. A separate curve per number lets a letter's joints drift apart mid-way through three or more keyframes.
  - At a keyframe the letter heads straight on to the next keyframe, as fast as it can without any number overshooting. So a letter still heading the same way flows straight through a keyframe; if any part of it turns around, it slows and eases there.
  - Two identical keyframes in a row hold still, easing in and out by themselves.
  - Without loop it starts from rest and settles on the last keyframe. With loop the curve wraps, so the loop point is as smooth as anywhere else.
- **Colour** mixes straight between keyframes in OKLCH: lightness, saturation, and hue the short way round, reduced in saturation where sRGB can't show it, as on the slider.
  - Black, white and greys have no hue, so they borrow the nearest coloured keyframe's.
  - Every keyframe is a slider position, but in-between pairs can be ones the slider never makes.
  - Where ink and paper swap light for dark (black on white → white on black), they pass through equal lightness and the letters fade out and back in. Accepted: it reads as an invert.
- **Framing:** each keyframe's own outline, blended between keyframes on the same curve (in a three-phase step, with the travel), widened at any moment to take in a letter that strays outside. At a keyframe it is exactly that keyframe's outline, so keyframes look as they do when selected, and nothing is ever cropped. An empty keyframe borrows its nearest neighbour's outline.
  - Why not something simpler: one fixed frame around every keyframe leaves keyframes of different sizes small and off in a corner, and framing each moment around the letters on screen zooms growing letters up, so typing on looks like thickening, not growing.
- **Closing** motion keeps the keyframes. Reopening makes what's on screen the selected keyframe.

## Controls

In order along the bar. Every control has a hover tip saying what it does and what its ends are.

| Control | What it does | Off when |
|---|---|---|
| Text | Letters and digits. A space or two spaces split words; `/` or `//` start a new line (rule 17). | — |
| Weight | Min–max range, in squares. Tick **even** for one thickness everywhere. | — |
| Stress | Thick horizontals ↔ mixed ↔ thick verticals. Snaps to the middle. | every stroke has the same weight |
| Corners | Share of L-corners that are rounded. | — |
| Radius | Min–max corner radius, 0–2.5 squares. Tick **even** for one radius everywhere. | corners is at none |
| Stretch | How far proportions can drift from default. 0 gives a clean seven-segment look. | — |
| Density | Sparse to maze to touching. Sets the gap between glyphs, how big an empty hole may be, how hard the solver nests, and how strongly fill runs. | — |
| Shape | Proportions of the whole composition, held exactly: 1:4 tall at the left, square in the middle (it snaps there when let go within 2.5%), 10:1 strip at the right, on an even scale. | — |
| Grain | Fine steps per letter square, 1–6. Higher gives finer proportions and relatively smaller gaps. | — |
| Colour | Black on white ↔ every hue ↔ white on black. Last of the sliders: it's the finishing touch. | — |
| ↻ | New random seed for every character (in motion, the selected keyframe's). Enter does the same. | — |
| svg | Downloads what's on screen, with credit and recipe in its metadata (see Export). | — |
| png | Downloads a 2160 × 2160 square card, with credit and recipe (see Export). | — |
| link | Copies a link that opens what's on screen exactly as it is, motion included (see Export). | — |
| video | Downloads a square video of the animation (see Export). | hidden unless motion is open with 2+ keyframes |
| open | Reopens a png or svg made here, from its recipe. Dropping one anywhere on the page does the same. | — |
| motion | Opens or closes the motion row. Underlined while open. | — |
| about | Opens the about page (below). Esc or × closes it. | — |

Motion row, left to right: the line with its keyframes, **+**, **−**, **play**, **loop**, **length**. − , play and loop are hidden while there's only one keyframe; + is hidden at 12.

Actions: always on their own line under the sliders. ↻, svg, png, link and video sit on the left; open, motion and about sit in the right corner, so video appearing never moves them and motion can be toggled without moving the pointer.

Touch screens: every action button, and every keyframe square, gets a finger-sized target (about 44 × 44 px for the action buttons) without looking any bigger. The extra area is invisible and reaches only halfway into the gaps, so neighbours never overlap. The action row sits 12px lower so targets don't reach the slider above. ↻ is a size up on touch screens (an icon reads smaller than a word at the same size) and stays the only icon button. Considered and not done: tapping the canvas to reroll (it would take the gesture kept for rerolling one letter), and a text label for ↻ ("shuffle" would be the word).

Why the motion row sits above the text, not by the actions: it chooses which keyframe every control below is editing, so it reads top-down (pick a keyframe, then edit it), and directly under the canvas it reads like a video's timeline.

**Defaults:** chosen to look clean and invite playing with composition first, before stress and uneven weights.

| Control | Default | Notes |
|---|---|---|
| Weight | 258 of 1000 (about 0.07 squares), **even** on | Max handle kept at 300 for when even is unticked |
| Stress | middle (mixed) | Off while weight is even |
| Corners | all | |
| Radius | 288 of 1000 (about 0.2 squares), **even** on | Max handle kept at 490 |
| Stretch | 800 | |
| Density | 900 | |
| Shape | 659 (about 2:1) | |
| Grain | 5 | |
| Colour | black on white | |
| Loop | on | |
| Length | 527 of 1000 (6 s) | |

- **Gates come first:** a control that can switch another off sits before it (weight before stress, corners before radius).
- **One-way gates:** a radius of zero also makes corners meaningless, but corners stays live. Gating both ways could lock both off.
- **Off looks like this:** dotted track, hollow handle, dotted checkbox. It keeps to the two colours. The value is kept, and the hover tip says why it's off.

## Behaviour

- The default text is `reductive/structural/typography`: three interleaved lines.
- Each typed character gets its own seed. Backspacing and retyping gives a new look.
- The canvas reflows live as you type and backspace, at every density.
- Adding a letter re-solves only the last two glyphs, so earlier ones stay put while the previous letter can adjust (an O can grow to hold a V). The current layout gets a small bonus for staying where it is. Deleting the last letter restores the previous letter to the shape it had before that letter arrived.
- **The layout is a pure function of the text, each letter's seed and the settings**, weight and stress included (through making room; changing them re-runs making room on the same layout, not the whole search). Whatever order you typed, edited or moved sliders in, a fresh rebuild gives the same result. That's what lets a file or link reopen exactly.
- Changing a slider re-solves everything with the same seeds. Layout runs in a background worker, so the controls stay smooth. In motion, every keyframe has its own layout in the worker; only the ones that changed are re-solved.
- Changes tween briefly (220 ms) by morphing skeletons: a corner grows from square instead of the letter swapping, and a letter whose map changes morphs stroke by stroke into the new map (see Motion). Only v ↔ its u cup swaps in place.
- Each letter is drawn, and exported, as a single path, with every piece running clockwise so overlaps fill as one shape. In Figma each letter arrives as one layer.
- How the solver scores a layout (lower is better):
  - **Shape:** distance from the target proportions of the whole composition, across all lines. On the first line, width is projected as if the word were 7 letters long, so early glyphs commit to a height.
  - **Holes:** the share of the bounding box that isn't covered, where covered means within a hole radius of a line. The radius is about half a square at the top of Density and grows as density drops. This is what makes the maze, without forcing letters to be small.
  - **Nesting:** the composition's box compared with the sum of the glyphs' own boxes. It rewards glyphs that share space.
  - **Small penalties:** a glyph's centre falling behind the previous one's, drifting vertically away from it, or using an alternate map.
  - **Jitter:** a little randomness, which grows as density falls.

## Export

- **svg:** the composition at 40 px per square, one path per letter. The metadata holds Dublin Core fields (title, creator Chris Kirby, date, "Made with reductive structural typography" and the version, and the source: the site's URL) and the recipe, in a `recipe` element in the namespace `urn:reductive-structural-typography:recipe`. In motion it's the selected keyframe.
- **png:** a 2160 × 2160 square card. The composition is centred on the paper colour, scaled so its longer side fills 80% of the card, with no caption. In motion it's the selected keyframe. Text chunks after the header:
  - `Title` (iTXt): the text.
  - `Author` (tEXt): Chris Kirby.
  - `Software` (tEXt): reductive structural typography and the version.
  - `Creation Time` (tEXt): when it was saved, in the PNG convention (RFC 1123).
  - `Source` (tEXt): the site's URL, https://chrskrby.com/typography/.
  - `rst-recipe` (iTXt, UTF-8, uncompressed): the recipe.
- **video:** a 1080 × 1080 square at 60 fps, each frame framed like the png card (the letters' longer side at 80%).
  - With loop on, exactly one loop, ending one frame before it starts again, so it repeats cleanly. With loop off, the whole length plus the final frame.
  - MP4 (H.264) where the browser can record it, else WebM. Chrome makes MP4.
  - Recorded in real time: the button counts up in percent, and clicking it again cancels. Keep the tab in front while it records.
  - Known issue: the recorder occasionally drops a frame (a 2 s loop came out at 119 frames instead of 120 in some test runs), which can leave a tiny hitch at the loop point.
  - No credit or recipe inside the video. Trimming is left to other tools.
- **Recipe** (format 2): everything needed to rebuild a composition.

  ```json
  { "recipe": 2, "text": "…", "seeds": [one per drawn letter],
    "settings": { "weight": 258, "weightMax": 300, "weightEven": true, "stress": 0, "corners": 1000,
                  "radius": 288, "radiusMax": 490, "radiusEven": true, "stretch": 800, "density": 900,
                  "shape": 659, "grain": 5, "colour": 0 },
    "motion": { "open": true, "loop": true, "length": 527, "selected": 1,
                "keys": [ { "t": 0, "settings": { … }, "text": "…", "seeds": [ … ], "ids": [ … ] }, { "t": 0.5, … } ] } }
  ```

  - Settings are raw slider positions, so reopening puts every handle back where it was.
  - The `recipe` number only goes up if a setting changes meaning; older recipes are then translated, never rejected. In format 1, shape was on a different scale: it's translated to the position with the same proportions (560 → 659; the old 10:1 end stays 1000; the old 1:3 end becomes 104).
  - **motion** is written only with 2+ keyframes. Each key has its position (0–1), every setting, its text, one seed per drawn letter, and one id per drawn letter: the same number in two keys is the same letter. A key without text (older files) takes the top-level text, with letters matched by position. The top-level settings and seeds are the selected keyframe's, so a version without motion opens an animation as a still of that keyframe.
- **Reading is forgiving**, so files survive controls being added or removed:
  - Unknown keys, at any level, are ignored.
  - Every recognised setting is applied.
  - A missing setting falls back to that control's default.
  - Numbers are clamped to the control's range and rounded to its step. A value of the wrong type is ignored, so the default applies.
  - Seeds apply to drawn letters in order. Letters without a usable seed get a fresh one, and extra seeds are ignored. In a key, a missing seed takes the top-level one.
  - Missing text falls back to the default text. Text is capped at 500 characters.
  - Keys: up to 12 are read. Positions are clamped to 0–1; missing ones are spread evenly; keys are sorted and the first is set to 0. The motion row opens if `open` isn't false. A recipe without motion clears any keyframes and closes the row.
  - A file with no recipe (any other image) changes nothing and shows "no recipe in that file" under the canvas.
  - Files from older versions reopen with the settings they were saved with, but can lay out a little differently where the layout has changed since.
- **Opening:** the **open** button (a file picker, which also works on phones) or dropping a file anywhere. While a file is dragged over the page, the whole page shows "drop to open" in the two colours. Opening closes the about page if it's open.
- **Link:** a recipe in the URL as `#r=` followed by the recipe JSON, base64url-encoded, is applied on load. The **link** button builds one for what's on screen, motion included, and copies it.
  - It always points at the site, https://chrskrby.com/typography/, whichever copy of the tool made it, so links open there.
  - If copying is refused, on the site the link goes into the address bar to copy from there; anywhere else the button says it couldn't copy.
  - A still's link is about 500 characters; a two-keyframe animation about 1,500. Tested: a still and a two-keyframe animation reopen from their links exactly (every letter's path identical; keyframes, texts and settings restored).
- **Where metadata survives:** sending the file directly (AirDrop, email, Dropbox) keeps it. Most social platforms and messaging apps strip PNG metadata, and Figma and SVG optimisers strip SVG metadata. The link is the form that always survives.

## Hosting

- Live at https://chrskrby.com/typography/, served from the `typography/` folder of the `chrskrby/chrskrby.github.io` repository.
- The page's title carries no version, so a tab or bookmark reads the same whatever version is live. The about page and exported files carry the version.

## About page

An overlay in the same two colours and type, opened from **about** (or `#about` in the URL). The page's own wording is the source of truth; this lists what's on it, top to bottom:

1. **Title and credit:** Chris Kirby · first made 21 November 2026 · version.
2. **What it is:** opens with the question "What is the least we need to define about a letter for it to remain that letter?", then the map idea and composition. No lineage section: the parallels (Crouwel, square Kufic, seal script) were found afterwards and didn't inform it.
3. **What is an "a"?** Twelve a's drawn live from the same map with different settings. ↻ draws twelve more. Samples flatter or taller than about 2.6 : 1 are skipped so each still reads as an a.
4. **The maps:** all 41 distinct maps, drawn at default proportions and one scale, each labelled with the characters that use it (e.g. "8 · b alt").
5. **The rules:** seven public rules under structure, form and composition. They're the principles; this document holds the detail.
6. **Using it:** what spaces, slashes and Enter do; svg, png, link and open; then motion, in a short paragraph followed by +, −, drag, loop, length and video. Kept short on purpose: people are meant to explore, so it gives enough to start, not how it works.
7. **Parameters:** one line per control.

## Not yet

- Tap a letter to reroll it.
- Stems that overshoot the composition.
- Lowering one arm of a V to help nesting.
- Letting rounded corners nest tighter.
- In motion: keeping letters that stay through a text change exactly in place (each keyframe is laid out on its own, so a kept letter can shift to make room), and scrubbing along the line.
- Video: encoding frame by frame (WebCodecs) to remove the occasional dropped frame.

## Maps

Notation: rows run top to bottom and columns left to right. "Free" means an end that joins nothing.

| Char | Primary map | Alternate |
|---|---|---|
| a | top bar (free left end), right stem, bowl at bottom left | A: box top half, two legs (free bottoms) |
| b | left stem (free top), bowl at bottom right | B = 8 |
| c | left stem, top and bottom arms (free ends) | C: the G flipped top to bottom. Full top bar, left stem, bottom bar (free right end), and a partial descender from the top bar's right end (free bottom) |
| d | right stem (free top), bowl at bottom left | — |
| e | box top half, left stem full height, bottom bar (free right end) | E: stem plus three bars (free right ends) |
| f | stem (free bottom), top bar and middle bar (free right ends) | — |
| g | = 9: box top half, right stem full height, bottom bar (free left end) | G: top, left stem, bottom, lower-right riser (free top) |
| h | left stem (free ends), middle bar, right leg (free bottom) | H: two stems, middle bar |
| i | single stem | I: stem with top and bottom bars |
| j | backwards L: right stem (free top), bottom bar (free left end) | — |
| k | 2 × 2: left stem full height; upper riser in column 2, lower riser in column 3; middle bar across | — |
| l | stem (free top), bottom bar (free right end) | — |
| m | top bar, three risers (free bottoms) | — |
| n | top bar, two risers (free bottoms) | N: 2 × 2 meander (Z turned 90°) |
| o | closed box | — |
| p | box top half, left stem (free bottom) | — |
| q | box top half, right stem (free bottom) | — |
| r | stem (free bottom), top bar (free right end) | R: k plus a top bar closing the upper-left box |
| s | = 5: top (free right end), upper left, middle, lower right, bottom (free left end) | — |
| t | top bar (free ends), centred stem | + |
| u | U cup (free tops) | — |
| v | diagonal V, 2 × 1, symmetric | U cup |
| w | bottom bar, three risers (free tops) | — |
| x | diagonal X, 2 × 2 | — |
| y | upper-left riser, middle bar, right stem, bottom bar (free left end) | Y: cup with centred stem |
| z | = 2 | — |
| 3 | right stem, three bars (free left ends) | — |
| 4 | upper-left riser, middle bar, right stem | — |
| 6 | top bar (free right end), left stem, box bottom half | — |
| 7 | top bar (free left end), right stem | — |
| 8 | two stacked boxes | — |
