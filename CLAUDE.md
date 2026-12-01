# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Language Convention

- **Code comments** and **git commit messages** must be written in **English**.
- Other text output (docs, descriptions, user-facing strings) should prefer English where practical.

## Project

Fork of [xiaozhuang0433/mermaid-zoom](https://github.com/xiaozhuang0433/mermaid-zoom).
Obsidian plugin: Zoom & Pan for Mermaid diagrams.

## Commands

```bash
npm install
npm run dev    # Watch mode (esbuild, auto-rebuild on change)
npm run build  # Production build (tsc type-check + esbuild minified)
```

There are no tests.

## Architecture

- `main.ts` (~400 lines) — `MermaidZoomPlugin` (extends Obsidian `Plugin`): lifecycle, mermaid block detection (`MutationObserver` on any added `Element` — a re-rendered svg included, which is how Obsidian 1.15's renderer replaces a diagram — plus workspace event sweeps), inline decoration (alignment/border classes, then a per-sweep idempotent `syncInlineZoom` call), and the fullscreen modal (normalizes inline-zoom styles off the clone, measures it at open time; owns all modal zoom/pan interaction and its control bar; a Pele clone is tagged `PELE_ENGINE_CLASS` and given back its natural `viewBox`). Automatic decoration never sets sizes — user-initiated inline zoom is the one deliberate exception (see `inlineZoom.ts`).
- `inlineZoom.ts` — inline zoom on native `.mermaid` blocks, container-free, with one code path per diagram **engine**. The engine is detected per diagram — a root `<svg class="pele">` is Pele, anything else is Mermaid — never keyed on the Obsidian version, so the Mehrmaid plugin stays on the Mermaid path. Shared by both: the block becomes a horizontal scroller past the column width; a bottom-right cluster (zoom in/out/fit width/reset/lock/fullscreen) is kept in sync by the idempotent `syncInlineZoom`; per-block scale lives in `block.dataset.mzScale`; a lock toggle (default locked) gates gesture listeners — while locked a block carries zero listeners (the PR #8 scroll-hijack guarantee).
  - **Mermaid** (Obsidian ≤ 1.14, Mehrmaid): natural size from the svg's `viewBox` (re-read per event — nothing measured once and remembered), zoom writes the svg's inline width/height with the pristine styles snapshotted in a node-keyed `WeakMap`, scale 1 is the resting size, and the zoom-out floor is `min(INLINE_MIN_SCALE, fit-width scale)` so very wide diagrams (rendered with `useMaxWidth: false`) can be zoomed out to fully visible.
  - **Pele** (Obsidian ≥ 1.15): Pele's `mount()` restores the svg's inline size styles whenever the block is resized, and it fits wide diagrams into the column. So zoom sizes the svg through `--mz-svg-width` / `--mz-svg-height` set on the block plus an `!important` rule in `styles.css` that Pele's inline writes cannot override; natural size comes from the `width`/`height` attributes (Pele's own zoom rewrites `viewBox`); a wide diagram rests below scale 1, so steps start from the size actually shown and landing back on rest is a reset to Pele's responsive sizing (`peleRestAnchors` remembers the measured rest for the way back); and with gestures unlocked the plugin's listeners take the capture phase and cut off Pele's own zoom on the same block, so one pinch or Ctrl/⌘ + wheel never zooms twice. A locked block keeps no listeners, leaving Pele's zoom untouched. `teardownInlineZoom` strips everything on unload.
- `settings.ts` — `MermaidZoomSettings` interface, `DEFAULT_SETTINGS`, and `MermaidZoomSettingTab` (settings UI). Uses a type-only import of `MermaidZoomPlugin` from `main.ts` (no runtime cycle). Alignment/border/inline-zoom-button changes call `decorateAllMermaidBlocks()` so open notes update immediately.
- `gestures.ts` — `ZoomState` interface plus free functions `addWheelZoom` / `addDragPan` / `addTouchGestures` / `zoom` / `updateTransform` / `wheelZoomFactor`. Pure functions of `(container, contentWrapper, state)` with no `this`/settings dependency; the transform machinery is only used by the fullscreen modal — `wheelZoomFactor` (delta normalization + exponential scaling with `sensitivity`) is shared with `inlineZoom.ts`. Wheel zoom scales exponentially with the actual `deltaY` magnitude so high-resolution devices (trackpad/Magic Mouse) don't feel hair-triggered.
- Lifecycle: modal gesture functions each return a `() => void` cleanup function, collected by the modal's `closeModal`. Inline gesture listeners (only present while unlocked) are torn down by `teardownInlineZoom` from `onunload`; buttons/classes live inside the native `.mermaid` block and die with it, while live-preview re-attach is healed by every-sweep `syncInlineZoom`.
- Build: esbuild → `main.js` (CommonJS), TypeScript strict mode (`noImplicitAny`, `strictNullChecks`)

## Release

> **Never cut a release on your own initiative.** Do not bump the version, push a tag, run `gh release`, or trigger `workflow_dispatch` unless the user explicitly asks. Publishing a public GitHub release is hard to undo — always wait for an explicit instruction (e.g. "发版" / "release X"). Preparing commits, version bumps, or release prep is fine, but the actual publish step requires confirmation.

GitHub Action (`.github/workflows/release.yml`) triggers on **tag push** (`on: push: tags`) and on `workflow_dispatch` (optional `version` input). It does NOT fire on pushes to `main`.
Release flow: bump `manifest.json` + `package.json` → commit → `git tag X.Y.Z` (must equal the manifest version) → `git push origin X.Y.Z`. The workflow runs lint + build, creates the tag if missing, and publishes the release.
BRAT-compatible: release assets are `main.js`, `manifest.json`, `styles.css`, and `mermaid-zoom.zip`.
