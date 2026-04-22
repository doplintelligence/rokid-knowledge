---
id: OVERVIEW
title: Rokid AR Development — Overview
sdk_version: 1.x
last_verified: 2026-04-22
tags: [overview]
---

# Rokid AR Development — Overview

You are coding for **Rokid AR glasses**. The Rokid SDK exposes camera input,
hand-gesture recognition, spatial anchors, and a UI layer for rendering 3D
content over the user's field of view. This file gives you the high-level
map; for any specific API reach for the corresponding doc via `kb_get`.

> **Note:** this is a scaffold. Real Rokid content is being added incrementally
> as the user pastes it in. Until docs land, do not fabricate API shapes —
> say "the doc isn't in the pack yet, please paste the relevant Rokid docs"
> and stop.

## When to use this pack

- The user mentions Rokid, YodaOS, AR glasses, or spatial computing
- The user is building an app that runs on Rokid hardware
- You need to verify an API call, signature, or capability before writing code
- The user asks "does Rokid support X?"

## Workflow inside this pack

1. **Browse** with `kb_list({ pack: "rokid" })` — returns paths + titles + summaries
2. **Drill** with `kb_get({ pack: "rokid", path: "..." })` — full markdown body
3. **Cite** the file path in code comments (e.g. `// per docs/sdk/camera.md`)
   so the user can verify against the public repo at
   https://github.com/doplintelligence/rokid-knowledge

## Categories (when populated)

- **`docs/sdk/`** — Camera, gestures, spatial anchors, rendering APIs
- **`docs/hardware/`** — Specs, sensors, IO, power
- **`docs/samples/`** — Runnable examples, common patterns

## Anti-patterns

- **Don't guess from training data.** Rokid SDK details may have changed
  since the model's cutoff. Always verify via `kb_get` first.
- **Don't substitute generic AR knowledge** (Hololens, Quest, Vision Pro) when
  the user is specifically targeting Rokid — the APIs differ in non-obvious
  ways (gesture taxonomy, anchor lifetime, camera intrinsics).
- **Don't render image refs as URLs to the user.** All visual information
  in this pack is converted to text/Mermaid/code blocks for agent consumption.
