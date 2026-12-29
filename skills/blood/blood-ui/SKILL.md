---
name: blood-ui
description: Our measured traps for desktop apps with Blood's pkg/ui beyond `blood guide ui` — pointer coordinates, drawing many pixels, a first tick and timers with file access, windowless tests of input, and driving a real window end to end in a headless Wayland compositor. Use when building or testing a pkg/ui window (editors, canvases, tools), when clicks land in the wrong place, when `v.canvas` runs out, or when you need proof that the real window works.
---

# Blood pkg/ui: what `blood guide ui` doesn't say

Checked against **Blood 0.0.26** with wgpu-native v29. Read `blood guide ui` first; this adds what
we measured building a pixel editor.

## Setup

A pkg/ui program built without wgpu-native v29 exits with code 2 ("built without the wgpu-native
v29 renderer"). Install the wgpu-native release and add its include and library paths through a
`BLOOD_CC` wrapper (see `blood-language` for the two things such a wrapper must do).

`main` must not list `ui.WindowHost` in `needs`. Provide it: `provide { ui.WindowHost } { run(cmd) }`.

## Pointer coordinates are already local

**Symptom:** `on_input` on a canvas container fires, but nothing is painted where you click.
**Cause:** `ui.InputEvent.x`/`y` are **relative to the node** already; `rect` is extra information.
Subtracting `ev.rect.x` gives negative coordinates.
**Fix:** `floor(ev.x / zoom)`.
Our first guess (a container without background isn't hit-testable) was wrong. Rebuild the bug in a
windowless test first (below), then fix.

## Many pixels: triangles, not `v.canvas`

`v.canvas` holds at most 256 strokes / 128 triangles. For a pixel grid use `v.tris(Vec<ui.engine.TriInst>)`
inside a fixed-size container: two `ui.engine.tri_solid(…, ui.engine.NO_CLIP, 56)` per pixel
(56 = all edges sharp, so no antialiasing seams). Coordinates are local to the container. Draw
transparency yourself over a checkerboard.

## A first tick, timers, and file access

`ui.run`/`ui.app.run` have no start hook, and `Window.run_with` cannot embed an `on` closure with
`needs { std.sys.Fs }` (`block_expand`). Use the runner:

```blood
let r = ui.app.Runner.open<ui.app.Main, Msg>()
defer r.close()
let started = false
while r.next(mut s,
        |_s, mut sh| sh.window(ui.app.MAIN, title, w, h),
        |_id, s, mut v| draw(s, mut v),
        |mut s, move msg, mut cmds| update(mut s, move msg, mut cmds)) {
    if !started && r.is_open(ui.app.MAIN) {
        started = true
        r.send(mut s, ui.app.MAIN, .Tick, on)      // first tick
    }
}
// in update: on .Tick do the work, then cmds.after(std.time.millis(ms.to_i64()), .Tick)
```

Polling a file's content on a 400 ms tick is a cheap, robust live reload for small files; no file
watcher needed.

## Windowless tests of input

Split `update` (with file access) from a pure `apply(state, msg)`. `input_with` needs an `on`
closure without `needs`. Then:

`ui.Scene.open` → `step_with(ui.FakeShell {}, ui.OutlineText {})` → `input_with(.Down/.Move/.Up …)`,
and find widgets with `rect_of(ui.key("canvas").child("cell"))`.

## End to end in a headless compositor

To prove the real window works on a machine without a screen, run a headless sway:

- `WLR_BACKENDS=headless` **with `WLR_RENDERER=vulkan`**. With `pixman`, wgpu finds no adapter.
- `swaymsg seat … cursor` answers success and does nothing (the seat has capabilities 0). Start a
  small client that creates a `zwlr_virtual_pointer_v1` and a `zwp_virtual_keyboard_v1` **before**
  the app; after that the seat has capabilities 3 and `wtype` types.
- Screenshot with `grim`. Stop with `SWAYSOCK=<your socket> swaymsg exit`. Other compositors may
  run on the same machine: always address your own socket.
- Symbols such as ◉ or 🔒 are missing from the window font and show as boxes. Use text.
