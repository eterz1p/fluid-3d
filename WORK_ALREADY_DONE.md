# Work already done

A short handover for any agent picking this project up. Keep it current after bigger changes. Last updated 2027-01-01.

## Goal

The same kind of browser fluid simulator as the 2D one, but in 3D. It is a separate project with its own repo.

The 2D project is in `../fluid` (https://github.com/eterz1p/fluid). Read `../fluid/WORK_ALREADY_DONE.md` for how it works
and what was tried and rejected there. Its `web/index.html` has one very long base64 line: avoid printing it.

## State

- Chosen approach: the same split as 2D. Velocity in Blood (WASM, CPU), ink on the GPU (WebGL2).
- `lib.blood` has the velocity physics on a 64 x 64 x 64 grid (66 with borders), a port of the 2D code: `fluid_len`,
  `fluid_step`, `fluid_splat`. `blood test` covers it. There is no page and no ink yet.
- **Too slow for 60 FPS so far.** Median time per step in the desktop app's browser pane (Chromium), 2027-01-01:
  0 pressure iterations 18.6 ms, 10: 37.3 ms, 20: 55.5 ms, 30: 73.7 ms. A frame is about 16 ms.
- `--opt 3` gives the same WASM file as the default build. Blood's WASM has one thread, but does support SIMD.

## What the 2D version taught us

- It splits the work: velocity in Blood (WASM, CPU) on a coarse 128 x 128 grid, ink on the GPU (WebGL2) at high resolution.
  The motion is smooth, so a coarse grid is enough; the eye sees the ink.
- Its CPU step takes 2 to 3 ms for about 16 thousand cells, with 30 pressure iterations.
- The WASM is embedded in the page as base64, so the page also works from `file://`.
- WASM build command there: `blood build fluid --target wasm32-unknown-unknown --emit cdylib -o "$PWD\web\fluid.wasm"`.

## Open questions for 3D

- **Speed:** a smaller grid, fewer pressure iterations, fewer steps per second, or SIMD. Not decided.
- **Drawing:** the ink has to be seen through, usually by stepping a ray through the volume for each pixel.

## Working rules

- New branch for each feature, test it, then merge into `main`. Ask before pushing.
- Small steps: one change at a time, tried out by the user before the next.
- When the user says to talk it through first, don't write code yet.
