# Contributing to rokid-knowledge

Thanks for helping keep this corpus accurate. The whole pack is consumed by AI coding agents downstream, so quality + structure matter more than length.

## Quick start

1. Fork the repo, branch off `main`
2. Edit (or add) a `.md` file under `/docs/`
3. Make sure the frontmatter is valid (see below)
4. Open a PR — the bot validates frontmatter on every PR

On merge, the GitHub Action posts to Dopl and the change is live in MCP within ~30 seconds.

## File requirements

### Path

Files live under `/docs/{category}/{topic}.md`. The first segment under `/docs/` becomes the **category** that agents filter by. Current categories:

- `docs/sdk/` — SDK APIs (camera, gestures, anchors, rendering)
- `docs/hardware/` — Hardware specs, sensors, IO
- `docs/samples/` — Runnable code samples and patterns

If you're adding a new category, also add it to `manifest.json`'s `categories` array.

### Frontmatter

Every `.md` file under `/docs/` must start with:

```yaml
---
id: sdk/camera                # path-derived id, no leading slash, no .md
title: Camera API              # human-readable, < 60 chars
sdk_version: 1.x               # which Rokid SDK version this applies to
source_url: https://docs.rokid.com/sdk/camera   # the upstream Rokid doc, if any
last_verified: 2026-04-22      # YYYY-MM-DD; bump when you confirm content is current
tags: [camera, video, sensor]  # 2-5 lowercase tags
---
```

`summary:` is optional — if omitted, the agent infers from the first paragraph.

### Body

- **Markdown only.** No HTML embeds, no `<script>`, no inline styles.
- **No image files.** Visual content gets converted to:
  - **Mermaid diagrams** for flowcharts, sequence diagrams, architecture
  - **Tables** for comparisons or matrices
  - **Code blocks** for code captured in screenshots
  - **Prose with bullet points** for everything else
  - Mark text-extracted visuals with: `> **Diagram (text-extracted):** ...`
- **Cite Rokid's official docs** when paraphrasing — link in `source_url` plus inline `[per Rokid docs](url)` where helpful.
- **Code samples must compile.** If you can't verify, mark with `<!-- UNVERIFIED -->`.

## What NOT to PR

- Marketing material, press releases, or product positioning
- Speculation about unreleased features
- Anything under NDA or behind a Rokid login wall — only public docs go here
- Personal opinions on what Rokid "should" do

## Style

- **Lead with the answer.** Agents skim — put the API signature / decision criteria in the first 200 chars.
- **Short paragraphs.** ≤ 4 sentences each.
- **Concrete over abstract.** Show the call before explaining the theory.
- **No emoji in docs.**

## License

By contributing, you agree your changes are released under the [MIT License](./LICENSE).
