# Work already done

A short handover for any agent picking this project up. Keep it current after bigger changes. Last updated 2027-01-02.

## Goal

The same kind of browser fluid simulator as the 2D one, but in 3D. It is a separate project with its own repo.

The 2D project is in `../fluid` (https://github.com/eterz1p/fluid). Read `../fluid/WORK_ALREADY_DONE.md` for how it works
and what was tried and rejected there. Its `web/index.html` has one very long base64 line: avoid printing it.

## State

- Chosen approach: the same split as 2D. Velocity in Blood (WASM, CPU), ink on the GPU (WebGL2).
- `lib.blood` has the velocity physics on a 32 x 32 x 32 grid (34 with borders), a port of the 2D code: `fluid_len`,
  `fluid_step`, `fluid_splat`. `blood test` covers it. Its WASM build is embedded in the page as one
  long base64 line: avoid printing it. Rebuild steps are in `README.md`.
- **Physics speed:** a step takes 3.2 ms with the default 40 pressure iterations (30: 2.7 ms, 60: 4.5 ms; a frame is about
  16 ms). Measured in the desktop app's browser pane (Chromium), 2027-01-01. Before SIMD it took 8.5 ms with 30.
- **How it got faster:** `project` updates four cells at a time with SIMD, and `advect` finds each cell's position once for
  all three velocity fields. Four at a time gets less done per iteration: 40 now are slightly more accurate than 30 before.
- 64 x 64 x 64 was tried before SIMD and dropped as too slow: 73.7 ms with 30 iterations. Not measured again since.
- `--opt 3` gives the same WASM file as the default build. Blood's WASM has one thread, but does support SIMD.
- Live page: https://eterz1p.github.io/fluid-3d/web/ (GitHub Pages; updates a minute or more after `main` is pushed).
- `web/index.html` keeps the ink in a 128 x 128 x 128 volume (WebGL2 3D texture) in a box with an optional outline. Each pixel
  steps a ray through the volume. One draw takes about 1.3 ms at 2560 x 1440 on a GTX 1660 SUPER.
- **The text:** `eterz1p` in 3D, in the 2D version's `#c2c2c2`, darker towards the back or it would look flat. It is a flat canvas
  drawing, repeated through the middle 16 layers. It is not an obstacle: the `carry` shader pulls the ink inside
  the letters 2% back to the text per step, so it heals after being smeared. It replaced a made-up blob.
  Ink density 1 made the letters see-through, hence 4. The refill adds no measurable time.
- The physics runs 60 times per second and carries the ink. All ink outside the text fades (0.995 kept per step, as in 2D).
  Loose ink from the text fades faster (0.945, its own slider; the user picked it), or the letters sit in fog after stirring. The `carry` shader tells it
  apart by being grey, as drags and puffs use pure colors. Opposite colors mixed together look grey too, so they also fade faster.
  Moving the ink and drawing it take about 5 ms more per frame, and a drag event 0.5 ms.
- **Lasting fog** (a debug menu switch, on by default; off is exactly the fading described above): ink from drags and puffs fades only until its average density is down to the
  `Lasting fog density` slider (0.05), then stays. The page estimates that average from what was added and faded.
  Thinning each spot to the same density instead was tried and dropped: it flattened the streaks into a plain tinted box.
  With the fog on, ink counts as text only when it is mostly grey, or mixed colors would still vanish.
- **Left-drag** stirs the fluid at the depth of the middle of the box. Each drag adds ink in a new random color, as in 2D.
  **Right-drag** rotates.
  On phones, one finger stirs and two fingers rotate. The debug menu cannot be opened there.
- **A click or tap** (less than 6 pixels of movement) blows a puff away from the eye through the clicked point. It starts just
  inside the box where that ray enters it, or ahead of the eye when inside, and pushes from that fixed spot for 10 steps, dying
  down. With the default force of 6 it reaches the text in about 0.2 s. No toggle, so that it works on phones.
  The user wants to tune the five Puff sliders and then give new defaults.
- **The scroll wheel** moves the camera between 5 and 0 from the middle of the box, which is the world origin. Near 0,
  stirring happens 0.25 ahead of the eye, as nothing would move at the eye itself. On phones, pinching does the same.
- **Debug menu** on the `` ` `` key, like the 2D one: stats, sliders, a switch for whether drags and puffs add ink (on by default; the text refills either way), a bounding box switch (off by default), a crosshair switch (on by default; off shows the normal arrow), Pause, Reset ink, Reset values. No color picker or text.
- **Orbit**: the camera circles the text and holds still during a drag.
  The debug menu has a switch (on by default) and a speed slider (7 turns per minute by default).
- **Arrow keys**: right swipes through the middle of the text, from its left to its right, in 0.2 seconds, whatever the
  camera angle. Left does the opposite. It uses the drag's sliders and a random color.
- **Space bar**: one swirl around a circle in the middle of the box (radius 0.25 box widths), in a plane tilted at random. It moves as
  fast as an arrow key swipe and uses the same sliders, so a turn takes 0.3 seconds.
- **Back link** to eterz1p at the top left, copied from the 2D page. The debug menu opens below it.

## What the 2D version taught us

- It splits the work: velocity in Blood (WASM, CPU) on a coarse 128 x 128 grid, ink on the GPU (WebGL2) at high resolution.
  The motion is smooth, so a coarse grid is enough; the eye sees the ink.
- Its CPU step takes 2 to 3 ms for about 16 thousand cells, with 30 pressure iterations.
- The WASM is embedded in the page as base64, so the page also works from `file://`.
- WASM build command there: `blood build fluid --target wasm32-unknown-unknown --emit cdylib -o "$PWD\web\fluid.wasm"`.

## Open questions for 3D

- **Phones:** the user says it works well on theirs (2027-01-01). Step times there are not measured.

## Working rules

- New branch for each feature, test it, then merge into `main`. Ask before pushing.
- Small steps: one change at a time, tried out by the user before the next.
- When the user says to talk it through first, don't write code yet.
