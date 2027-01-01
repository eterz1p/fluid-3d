# Fluid 3D

Open `web/index.html` in a browser. Click (or tap) to blow a puff, drag to stir, right-drag (two fingers on a phone) to rotate the box, scroll (or pinch) to move closer or into it. Press the key under Esc for the debug panel.
The velocity physics is in `lib.blood`; the ink is moved and drawn by WebGL2 shaders in `web/index.html`.

After changing `lib.blood`, run these in this folder:

```powershell
blood test
```

```powershell
blood build fluid_3d --target wasm32-unknown-unknown --emit cdylib -o "$PWD\web\fluid.wasm"
```

```powershell
$h = [IO.File]::ReadAllText("$PWD\web\index.html") -replace "const FLUID_WASM = '[^']*';", "const FLUID_WASM = '$([Convert]::ToBase64String([IO.File]::ReadAllBytes("$PWD\web\fluid.wasm")))';"; [IO.File]::WriteAllText("$PWD\web\index.html", $h)
```
