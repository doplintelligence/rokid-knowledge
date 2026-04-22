# rokid-knowledge

Public, community-maintained reference docs for Rokid AR glasses development. Auto-synced into [Dopl](https://usedopl.com) so AI coding agents (Claude Code, Cursor, etc.) pull current API docs, examples, and gotchas while coding.

## What this is

A structured corpus of Rokid SDK + hardware reference material, published as nested markdown so:

- **Humans** can browse and PR fixes on GitHub
- **AI agents** connected to Dopl's MCP server can fetch one file at a time via `kb_get` — no fabrication, no stale training data

Every push to `main` triggers a webhook that re-syncs into Dopl within ~30 seconds.

## Layout

```
manifest.json          Pack metadata (id, sdk_version, triggers)
OVERVIEW.md            High-level map — auto-loaded by the dopl-rokid skill
docs/
  sdk/                 Camera, gestures, spatial anchors, rendering APIs
  hardware/            Specs, sensors, IO, power
  samples/             Runnable examples and common patterns
.github/workflows/
  sync-trigger.yml     Posts to Dopl on push to main
```

Every `.md` file under `/docs/` carries YAML frontmatter:

```yaml
---
id: sdk/camera
title: Camera API
sdk_version: 1.x
source_url: https://docs.rokid.com/...
last_verified: 2026-04-22
tags: [camera, video, sensor]
---
```

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md). TL;DR:

1. Fork → branch → edit a `docs/**/*.md` file (or add a new one)
2. Update the frontmatter's `last_verified` date
3. Open a PR — once merged, the change is live in Dopl within ~30s

## Why no images?

Visual information (diagrams, screenshots, UI captures) is converted to **text, Mermaid diagrams, or code blocks** so AI agents can parse it directly. This keeps the pack lightweight, fully searchable, and immune to broken image refs.

## License

[MIT](./LICENSE) — content + code samples both. Rokid is a trademark of its respective owner; this repo is not affiliated with or endorsed by Rokid Inc.
