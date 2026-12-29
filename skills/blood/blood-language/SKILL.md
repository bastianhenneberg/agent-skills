---
name: blood-language
description: Our measured traps for writing Blood (blood-lang.org, by Anomaly) beyond the official `blood` skill — a toolchain whose system Clang miscompiles, a BLOOD_CC wrapper that keeps the compiler cache, keywords and operator precedence that bite, std.json views, moves into Option fields, and checking a port against the original's frozen outputs. Use when setting up Blood on a machine, when a Blood build is slow or refuses headers, when a diagnostic below appears, or when porting a program from another language to Blood.
---

# Blood: what the official skill doesn't say

Checked against **Blood 0.0.26**. Load the official `blood` skill (`blood guide`) first. This skill
adds only what we ran into building a real application with it, and does not repeat the official
trap list (`$$` for a dollar, `r#region`, `.copy()` retired, `MemFs` in tests are all there).

## Toolchain

**A system Clang that Blood warns about.** Blood warns that Clang 23.1.5 miscompiles loop
vectorisation at `-O2`/`-O3`. Don't ignore it, and don't replace the distribution's Clang (the
package manager owns it). Install the official LLVM release next to it (for example
`~/.local/llvm-<ver>`; the `.tar.zst` needs `zstd -d --long=31 --memory=2048MB`) and point
`BLOOD_CC` at it.

**A wrapper as `BLOOD_CC`** (to add include and library paths, such as for wgpu-native) must:

- **pass Blood's probe through unchanged.** Blood calls `$BLOOD_CC -v [--target=…]` to verify the
  compiler. If the wrapper appends linker flags to that call, the probe fails with
  "cannot verify Clang default config … compiler caches disabled", and every build takes ~16 s
  instead of ~3 s.
- **have Clang's resource headers under its own prefix.** Blood trusts only headers under
  `<wrapper prefix>/lib/clang` and `<wrapper prefix>/include`, with symlinks resolved. Otherwise
  you get "`…/__stddef_header_macro.h` is outside package root". Symlink
  `<wrapper prefix>/lib/clang` to the real LLVM's `lib/clang`.

Set `BLOOD_CC` for every `blood check`, `blood test` and `blood build`. Without it, Blood quietly
takes the system Clang again.

**`blood build` inside a package needs `-o FILE`.**

**Dependencies only via `blood pkg add`.** A `Dep` typed into `package.blood` by hand fails
against `package.lock`. Packages with native code need their grants on the command line, e.g.
`blood pkg add ui --allow-ffi --allow-callback blood_ui_live_relayout_cb`,
`blood pkg add mcp.stdio --caps Stdio`.

## Language traps

| Symptom | Cause | Fix |
|---|---|---|
| `a ?? "" == b` is refused | `??` binds looser than `==` | `(a ?? "") == b` |
| `syntax_error` on a parameter or field called `namespace` | `namespace` is a keyword everywhere | `r#namespace`, or rename |
| A raw string with JSON colours like `"#1a1c2c"` ends early | `r#"…"#` ends at the first `"#` | `r##"…"##` |
| `use_after_move: use of moved value t` after `e.field = .Some(t)` | assigning into the field moves `t` | take everything you still need from `t` (status text, a flag) into locals **before** the assignment |
| A copy of a `std.json` value still changes with the source / dies with it | `get_view`/`at_view` return views; `.clone()` of a view is a view | `.to_owned()` for an owned JSON value (`str` has `.clone()`, no `to_owned`) |
| `match err { image.Error { .. } => … }` does not compile | `image.Error` is an enum | match its variants or `_` |
| CLI program is called `cmd` in `--help` | `@derive(cli.Command)` on an enum makes subcommands, the name comes from elsewhere | `@cli.Command(name: "…")` on the enum |

## Porting a program to Blood

**Compare with the original's output, not with your idea of it.** Build a tiny program in the
original language beside the original's core (a path dependency) that writes its outputs for your
test inputs, and freeze those files as test data. The Blood tests then compare text byte for byte
and images pixel by pixel. PNG bytes differ between encoders, so compare pixels, not files. This
finds what no self-written test finds: in our port, a file-stem helper left `.tilemap.json` on a
name, and the exported scene was called `edited.tilemap.json.tscn`.

**Floating-point blending:** to get identical pixels, rebuild the original's arithmetic exactly
(same float width, `std.f32.round`, `std.f32.clamp` in the same places), not an equivalent formula.

**Images as code.** Data such as sprites, palettes or levels can live as Blood literals in `.blood`
files: they compile, any Blood program imports them, and a `test` block beside each one proves it
valid. A tool that writes them back should keep everything outside the literal byte for byte and
rewrite only the literal.
