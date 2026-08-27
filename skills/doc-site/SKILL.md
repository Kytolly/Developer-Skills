---
name: doc-site
description: Keep a documentation website as a tested projection of a single Markdown source of truth, and maintain multilingual doc pairs. Use when publishing, updating, moving, or removing doc-site pages, diagnosing a missing page, fixing projected links, or maintaining translated doc pairs.
---

# Documentation Site & Multilingual Docs

Keep repository Markdown as the only editable content source. Treat the site as a generated projection: a manifest selects public pages, a projector rewrites them into a disposable generated tree, and the site builder builds that tree. Never hand-edit generated output.

## Projection rules

- Edit a published page by changing its canonical Markdown source only.
- Publish a new page by adding its source and one manifest entry.
- Rename, move, or remove atomically: update the source, the manifest entry, and inbound links in one change.
- Never commit generated, cache, or dist directories.
- Normal repo-relative links become site routes for mapped targets and source links for unmapped targets; a missing target fails projection instead of silently breaking.

## Multilingual pairs

- Keep paired docs (for example `foo.md` + `foo.zh.md`) consistent: an edit on either side obligates the counterpart in the same change.
- Preserve code blocks and identifiers byte-identically; translate only descriptive prose.
- Maintain a terminology table and apply it in both directions; never invent a rendering inline.
- For a small update, translate only the changed units; do not re-translate the whole document.

## Validate

Preview locally, then run the site/projection checks, link checks, and `git diff --check` before committing. Report the canonical files changed, manifest entries added or removed, routes affected, and checks run.
