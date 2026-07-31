# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Coldtype is a Python library for programmatic typography, vector graphics, and animation (used for Goodhertz projects and text animations). Users write a `.py` "source file" with an `@renderable`-decorated function that returns a `P` (pen/path tree); the `coldtype` CLI watches that file, executes it, and displays/exports the result, typically in a live-reloading GUI window.

## Repo layout

This is a `uv` workspace (`pyproject.toml` → `members = ["packages/*"]`) with two packages that are versioned and released together:

- `packages/coldtype-core/` — **all real source code**, at `src/coldtype/`. Has no GUI/rendering-backend deps baked in as hard requirements beyond what's needed generally (still depends on skia-pathops, fontTools, coldtype-fontgoggles, etc.).
- `packages/coldtype/` — a thin wrapper package with no source of its own; it just depends on `coldtype-core` and adds the GUI/runtime stack (`glfw`, `PyOpenGL`, `skia-python`, `potracer`, `mido`, pyobjc on macOS). This is what most users install.

When editing "coldtype", you are almost always editing files under `packages/coldtype-core/src/coldtype/`.

## Commands

Setup:
```
uv sync --extra dev
```

Run/preview a coldtype source file (opens a live-reloading GUI window):
```
uv run ct examples/animations/808.py
uv run coldtype path/to/file.py
```

Render a file headlessly to disk instead of opening a window (add `-a`/`--all` for all frames):
```
uv run coldtype path/to/file.py -a
```

Run the full test suite (`run_tests.sh` does both of these):
```
ADD_UI=0 uv run python -m unittest discover test/
ADD_UI=0 uv run coldtype tests -td
```

Run a single unittest module/case (the plain-assertion suite in `test/`):
```
uv run python -m unittest test.test_geometry
uv run python -m unittest test.test_geometry.SomeTestCase.test_something
```

Interactively open a single visual test file from `tests/` (see Testing below):
```
uv run coldtype tests/test_pens.py
```

Blender integration (see `README.md` for version-matching caveats):
```
uv run coldtype demoblender
uv run coldtype demoblender -p b3dlo
uvx b3denv python --version   # find embedded Blender's Python version
```

There is no linter/formatter configured in this repo (no ruff/black/flake8/mypy config) — don't invent one.

Release (maintainers only): `release.sh` builds `coldtype-core` then `coldtype` and publishes via `uv-publish`.

## Architecture

### Entry points and the render loop

`coldtype` / `ct` / `ctb` (see `packages/coldtype-core/pyproject.toml`) all point at `coldtype.renderer:main` (`ctb` uses `main_b3d`, a Blender-profile variant). The flow:

1. `Renderer` (`renderer/__init__.py`) parses CLI args and owns the whole session.
2. `SourceReader` (`renderer/reader.py`) resolves config (embedded defaults → `~/.coldtype.py` → project `./.coldtype.py`, which is gitignored/per-machine — used for font search dirs, `FFMPEG_COMMAND`, custom `SRC_MACROS` source preprocessing, etc.), then `.reload()` executes the target file via `runpy` and scans its resulting globals for `renderable`/`runnable` instances (or a `RENDERABLES` list).
3. `Renderer.render()` invokes the found renderable(s) for the current frame(s).
4. `Winmans` (`renderer/winman/`) manage the GLFW+Skia GUI window, MIDI/audio inputs, and a Blender bridge; a headless `passthrough` winman handles `-a`/`-b`/`-rls` (build/release/all) one-shot modes with no window. The GUI winman's `run_loop()` polls file mtimes and re-triggers reload+render on save, which is what makes editing feel live.

### The `@renderable` decorator

Defined in `renderable/renderable.py`. A bare `renderable` renders one still image per invocation; `runnable` is a non-visual variant. Notable subclasses in `renderable/animation.py`: `animation` (adds a `Timeline`/fps and per-frame `active_frames()`), `aframe` (single-frame animation), `image_sequence`, `skia_direct`/`skia_direct_animation` (raw Skia canvas access), `iconset` (multi-size export), `fontpreview`. `FFMPEGExport` turns rendered frame sequences into video/gif.

### Core data model

- `Rect`/`Point` (`geometry/`) are the base geometric primitives — richly chainable (`inset`, `take`, `divide`, `align`, `union`, `rotate`, etc.).
- `Runon` (`runon/runon.py`) is a generic recursive tree base class: each node holds either a scalar value or child nodes, and every method returns `self`/a new node, which is what makes fluent chaining like `.inset(10).outline(10).f(hsl(0.65))` possible.
- `P` (`runon/path.py`, the "pen") and `Scaffold` (`runon/scaffold.py`, a `Rect`-tree used for grid layout) both subclass `Runon`. `P` wraps a `fontTools` `RecordingPen` plus a tree of child `P`s (e.g. one per glyph) and is the object nearly everything in coldtype produces and chains off of.
  - **`runon/path.py` is generated, not hand-written** — `scripts/inline_mixins.py` inlines the mixin modules under `runon/mixins/` (drawing, styling, geometry, layout, fx, glyph, pathops, segmenting, serialization, sonification) into one flat `P` class body. To change `P`'s behavior, edit the relevant mixin in `runon/mixins/` and regenerate, not `path.py` directly.
- Text: `Font` (`text/font.py`) wraps `coldtype-fontgoggles` for font loading, variable-axis introspection, and HarfBuzz shaping. `StSt(text, font, fontSize, **kwargs)` (`text/composer.py`) is the main user-facing entry point for shaping text into a `P` (variable-font axes like `wdth=1` are passed as kwargs); `Composer`/`Graf`/`Lockup`/`Slug` handle multi-line/paragraph layout, also producing `P` trees.
- Color: `Color` plus `hsl()`/`rgb()`/`bw()` constructors (`color/__init__.py`) feed `P.f()`/`.s()` fill/stroke styling.
- `pens/` holds one-off, non-chainable output adapters that a `P` is ultimately replayed into for rendering/export: `skiapen.py`, `svgpen.py`, `drawbotpen.py`, `reportlabpen.py`, `blenderpen.py`, `axidrawpen.py` (pen-plotter), plus utilities like `outlinepen.py` (backs `P.outline()`).

### Testing has two distinct halves

- `test/` — plain `unittest` (`test_geometry.py`, `test_p.py`, etc.): fast, no window, pure logic/geometry assertions. `test_pens_rendered.py` hashes rendered PNGs with `imagehash` but the actual comparisons are currently commented out (not enforced).
- `tests/` — a directory of coldtype **source files** using the `@test` decorator (`test.py`, a `renderable` subclass). `coldtype tests -td` cycles through every file in the directory headlessly as a smoke test (does it render without crashing?), not a pixel-diff regression suite. You can also open one interactively with `uv run coldtype tests/test_pens.py`.

### Docs

The hosted docs (coldtype.xyz, coldtype.goodhertz.com) are themselves coldtype-rendered sites, sourced in-repo at `examples/sites/coldtype.xyz/` and `examples/sites/coldtype.goodhertz.com/` and deployed to S3 via `upload_docs.sh`. They are not regenerated automatically from library code changes, so when behavior is in question, prefer reading `packages/coldtype-core/src/coldtype/` directly over trusting the hosted docs to be current. `examples/` (top-level scripts plus `animations/`, `blender/`, `drawbot/`, `axidraw/`) is the best source of real usage patterns.
