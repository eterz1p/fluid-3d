# Work already done

A short handover for any agent picking this project up. Keep it current after bigger changes. Last updated 2027-01-01.

## Goal

The same kind of browser fluid simulator as the 2D one, but in 3D. It is a separate project with its own repo.

The 2D project is in `../fluid` (https://github.com/eterz1p/fluid). Read `../fluid/WORK_ALREADY_DONE.md` for how it works
and what was tried and rejected there. Its `web/index.html` has one very long base64 line: avoid printing it.

## State

- Scaffolding only, no simulator code. `lib.blood` holds just its namespace, `fluid_3d`.
- `blood check` passes. `blood test` exits with "no matching tests" until the first test exists.
- No approach has been chosen yet. Talk the options through with the user before writing code.

## What the 2D version taught us

- It splits the work: velocity in Blood (WASM, CPU) on a coarse 128 x 128 grid, ink on the GPU (WebGL2) at high resolution.
  The motion is smooth, so a coarse grid is enough; the eye sees the ink.
- Its CPU step takes 2 to 3 ms for about 16 thousand cells, with 30 pressure iterations.
- The WASM is embedded in the page as base64, so the page also works from `file://`.
- WASM build command there: `blood build fluid --target wasm32-unknown-unknown --emit cdylib -o "$PWD\web\fluid.wasm"`.

## Open questions for 3D

- **Grid size:** 128 x 128 x 128 is about 2 million cells, 128 times the 2D grid. At the same cost per cell that is roughly
  300 ms per step, and 60 FPS leaves about 16 ms. These are estimates, not measurements.
- **Where the physics runs:** Blood with a much coarser grid (48 x 48 x 48 was suggested as a start), or the GPU, which
  leaves little for Blood to do.
- **Drawing:** the ink has to be seen through, usually by stepping a ray through the volume for each pixel.

## Working rules

- New branch for each feature, test it, then merge into `main`. Ask before pushing.
- Small steps: one change at a time, tried out by the user before the next.
- When the user says to talk it through first, don't write code yet.
