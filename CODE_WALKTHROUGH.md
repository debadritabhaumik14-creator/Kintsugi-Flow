# How Kintsugi Flow works (plain-language walkthrough)

This is meant to help you explain the code in your own words — not to be
pasted anywhere. Read it once, and you'll be able to talk through any
part of `index.html` if someone asks how you built it.

## 1. The big idea

There's one HTML5 `<canvas>` element that fills the screen. Everything
you see — the branching gold lines, the little flecks, the background —
is drawn onto that canvas with JavaScript's 2D drawing API (`ctx`).
There are no images, no external libraries, no downloaded assets. Every
pixel is computed.

## 2. Setting up the canvas (`resize()`)

Screens have different pixel densities (a MacBook's screen is sharper
than a cheap monitor), so the code multiplies the canvas size by
`devicePixelRatio` and then scales the drawing context back down. This
is a standard trick to keep lines crisp on high-density ("Retina")
screens instead of blurry. `resize()` runs once on load and again any
time the window resizes.

## 3. Palettes — a simple lookup table

`palettes` is just a JavaScript object where each key (`gold`, `silver`,
`jade`, `copper`) maps to a small set of values: a background color pair,
a "bright" RGB color, a "deep" RGB color, a fleck color, and an accent
color. Nothing fancy — it's a settings table. When you click a swatch,
the code just swaps `currentPalette` to point at a different entry in
this table, then calls `applyPaletteBackground()` to update the CSS
background. Every drawing function reads colors from `currentPalette`
instead of hardcoding them, which is what makes the whole piece re-skin
instantly.

## 4. Density modes — the same idea, simpler

`densityModes` is the same pattern, but for behavior instead of color:
each mode (`delicate`, `balanced`, `wild`) sets two numbers — how much to
add to the maximum recursion depth, and how likely a branch is to split
into two. Clicking a density button just swaps `currentDensity`.

## 5. The core algorithm: recursive branching (`grow()`)

This is the heart of the piece. `grow(x, y, angle, length, width, depth, maxDepth)`
draws one short curved line segment starting at `(x, y)`, pointed roughly
in `angle`, and then **calls itself** to draw the next segment continuing
from where that one ended. That's recursion: a function that calls a
smaller version of itself until some stopping condition is met.

Each call does a few things:

1. **Stop condition** — if `depth` has gone past `maxDepth`, or the
   segment has gotten too short, the function just returns and that
   branch stops growing. This is what keeps the recursion from running
   forever.
2. **Wander** — it nudges the angle by a small random amount
   (`wander`), so the line doesn't go perfectly straight. This
   randomness is what makes every crack look organic instead of
   mechanical, and is also why no two pieces are ever identical.
3. **Draw the segment** — it draws a curved line (`quadraticCurveTo`)
   from the old point to the new point, colored using `goldColorAt()`
   (see below), and pushes it into a `segments` array so it can be
   redrawn later if the window resizes.
4. **Maybe drop a fleck** — about 18% of the time, it adds a tiny dot
   near the new joint, in either the fleck color or (rarely) the accent
   color. This mimics the flecks of loose gold you'd see in a real
   lacquer repair.
5. **Recurse forward** — it calls `grow()` again from the new endpoint,
   with `depth + 1`, a slightly shorter `nextLength`, and a slightly
   thinner `nextWidth`. This is why cracks taper as they extend — each
   generation is a bit shorter and thinner than the last.
6. **Maybe branch** — based on `currentDensity.splitChance`, there's a
   chance it also calls `grow()` a second time from the same point, at a
   different angle, creating a fork. That's what makes the pattern a
   tree instead of a single line.

## 6. Color gradient along a branch (`goldColorAt()`)

Given how deep into the recursion a segment is (`depth`) versus the
total depth it's allowed to reach (`maxDepth`), this function computes a
ratio `t` from 0 (start of the crack) to 1 (its very tip), then does
straightforward linear interpolation between the palette's "bright" RGB
color and its "deep" RGB color. That's just: `bright + (deep - bright) * t`
for each of red, green, and blue. This is a very common technique
("lerp," short for linear interpolation) for producing smooth color
transitions without needing a gradient image.

## 7. Turning mouse movement into branches (`seedFromDrag()`)

When you press and drag the mouse (or touch and drag on mobile), the
code doesn't call `grow()` on every single pixel of movement — that
would spawn way too many branches. Instead:

- It **throttles**: `seedFromDrag()` checks how much time has passed
  since it last fired (`lastSeedTime`) and skips if it's been less than
  90 milliseconds. This keeps a fast drag from overwhelming the canvas.
- It figures out the **angle of travel** by comparing the current point
  to the last one (`Math.atan2`), so branches grow in the direction
  you're dragging rather than a random direction.
- It picks a random `maxDepth` and starting `width`/`length` (adjusted
  by the current density mode) and calls `grow()` to start a new crack
  from that point.
- About half the time, it also grows a shorter branch in the *opposite*
  direction, so each drag point looks like a real joint with lines
  radiating both ways, not just a single stroke.

## 8. Mouse vs. touch (`pointerPos()`, event listeners)

`pointerPos()` normalizes mouse events and touch events into the same
`{x, y}` shape, so the same `startDrag` / `moveDrag` / `endDrag`
functions work whether someone is using a mouse or a finger on a phone.
The canvas's bounding box is subtracted off so coordinates are relative
to the canvas itself, not the whole page.

## 9. Buttons: Start Over, Save Image, swatches, density

- **Start Over** just empties the `segments` and `flecks` arrays and
  clears the canvas — the underlying JavaScript arrays are the real
  "state" of the piece; the canvas is just a picture of that state.
- **Save Image** calls `canvas.toDataURL('image/png')`, which asks the
  browser to encode whatever's currently drawn on the canvas as a PNG
  file, then triggers a download of it.
- The **swatch buttons** and **density buttons** are generated in a loop
  from the `palettes` and `densityModes` objects, so adding a fifth
  palette later is just adding one more entry to that object — no other
  code needs to change.

## 10. Ambient dust motes

Separately from all of the above, `spawnMotes()` creates a handful of
small `<div>` elements positioned randomly on screen, each animated with
a plain CSS `@keyframes` drift animation (defined and injected into the
page by the script itself). These have nothing to do with the canvas or
the branching logic — they're pure decoration to make the page feel
alive before anyone interacts with it.

## If someone asks you to walk through it live

A natural order to talk through it out loud:
1. "There's one canvas that fills the screen, everything's drawn with
   JavaScript, no images."
2. "Dragging the mouse calls a function that seeds a branch."
3. "That branch is drawn by a recursive function — it draws a segment,
   then calls itself to draw the next one, until it's gone deep enough
   or gotten too short."
4. "Color and behavior both come from small lookup objects — palettes
   and density modes — so swapping a color scheme is just pointing at a
   different entry in that object, not rewriting drawing code."
5. "Randomness is sprinkled into the angle, length, and branch chance at
   each step, which is why it never repeats."
