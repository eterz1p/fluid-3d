# Work already done

A short handover for any agent picking this project up. Keep it current after bigger changes. Last updated 2027-01-01.

## Goal

The same kind of browser fluid simulator as the 2D one, but in 3D. It is a separate project with its own repo.

The 2D project is in `../fluid` (https://github.com/eterz1p/fluid). Read `../fluid/WORK_ALREADY_DONE.md` for how it works
and what was tried and rejected there. Its `web/index.html` has one very long base64 line: avoid printing it.

## State

- Chosen approach: the same split as 2D. Velocity in Blood (WASM, CPU), ink on the GPU (WebGL2).
- `lib.blood` has the velocity physics on a 32 x 32 x 32 grid (34 with borders), a port of the 2D code: `fluid_len`,
  `fluid_step`, `fluid_splat`. `blood test` covers it. Its WASM build is embedded in the page as one
  long base64 line: avoid printing it. Rebuild steps are in `README.md`.
- **Fast enough for 60 FPS** (a frame is about 16 ms, shared with drawing). Median time per step in the desktop app's browser pane (Chromium), 2027-01-01:
  0 pressure iterations 2.4 ms, 10: 4.3 ms, 20: 6.2 ms, 30: 8.3 ms.
- 64 x 64 x 64 was tried first and dropped as too slow: 18.6 ms with 0 iterations, 73.7 ms with 30.
- `--opt 3` gives the same WASM file as the default build. Blood's WASM has one thread, but does support SIMD.
- Live page: https://eterz1p.github.io/fluid-3d/web/ (GitHub Pages; updates a minute or more after `main` is pushed).
- `web/index.html` draws a made-up blob of ink in two random colors per visit (128 x 128 x 128, WebGL2 3D texture) in an outlined box. Each pixel
  steps a ray through the volume. One draw takes about 1.3 ms at 2560 x 1440 on a GTX 1660 SUPER.
- The physics runs 60 times per second and carries the ink. The blob stays still until it is stirred, as the user asked.
  From then on all ink fades (0.995 kept per step, as in 2D): faint after 10 seconds, gone by 20. Reset ink restarts that.
  Physics, moving the ink and drawing together take about 13 ms on the same computer, and a drag event 0.5 ms more.
- **Left-drag** stirs the fluid at the depth of the middle of the box. Each drag adds ink in a new random color, as in 2D.
  **Right-drag** rotates.
  On phones, one finger stirs and two fingers rotate. The debug menu cannot be opened there.
- **The scroll wheel** moves the camera between 5 and 0 from the middle of the box, which is the world origin. Near 0,
  stirring happens 0.25 ahead of the eye, as nothing would move at the eye itself. On phones, pinching does the same.
- **Debug menu** on the `` ` `` key, like the 2D one: stats, sliders, a bounding box switch (off by default), Pause, Reset ink, Reset values. No color picker or text.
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
