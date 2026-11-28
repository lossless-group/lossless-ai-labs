---
name: Quarto Profile
title: "Quarto — Profile"
slug: quarto-cli
upstream: https://github.com/quarto-dev/quarto-cli
pinned_sha: 15ca804d
pinned_date: 2026-11-27
nearest_tag_at_pin: "none"
license: "Custom (see LICENSE)"
maintainer: "Posit"
study: studies/curriculum-design-interoperability-standards
profile_path: studies/curriculum-design-interoperability-standards/quarto-cli
theme: "F. Text-first authoring"
shallow: true
date_created: 2026-11-28
date_modified: 2026-11-28
date_authored_initial_draft: 2026-11-28
date_authored_current_draft: 2026-11-28
authors:
  - Michael Staton
augmented_with:
  - Claude Code on Claude Opus 5.5
at_semantic_version: 0.0.0.1
status: Reference
site_uuid: 053c4a68-8585-4d03-a2eb-fecb184d6d5e
hex_code: s3w6e1
lede: "Pandoc-based publishing with projects, includes, embeds and schema-checked YAML: one proven way to build many outputs from shared parts."
tags:
  - Profile
  - Curricula-V
  - Quarto
  - Pandoc
  - Includes
  - Schemas
publish: true
type: Profiles
from: "studies/curriculum-design-interoperability-standards"
from_path: "context-v/profiles/Profile__Quarto.md"
---
# Quarto — Profile

Pinned at `15ca804d` (2026-11-27) in `studies/curriculum-design-interoperability-standards/quarto-cli`, from [quarto-dev/quarto-cli](https://github.com/quarto-dev/quarto-cli). Maintained by Posit. License: Custom (see LICENSE).

## The bet

Pandoc-based publishing with projects, includes, embeds and YAML schemas.

## What it answers for curricula-v

Quarto's project files, `{{< include >}}` and `{{< embed >}}` shortcodes, and YAML schemas for front matter are a proven toolset for building many outputs from shared Markdown parts, which is the remix problem.

## Start reading at

- `quarto-cli/src/resources/schema/`
- `quarto-cli/src/project/`
- `quarto-cli/src/resources/extensions/`

## Notes

- Cloned shallow (`--depth 1`, `shallow = true` in `.gitmodules`) because the full history is large. Only the pinned commit is on disk.
- GitHub could not match a standard license. Check the repo's own license or notice files before reusing anything.

*This is a first-pass orientation profile written at pin time. It points into the upstream code; it does not summarize it.*
