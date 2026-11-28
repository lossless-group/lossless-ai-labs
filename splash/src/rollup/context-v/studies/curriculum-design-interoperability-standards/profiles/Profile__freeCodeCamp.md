---
name: freeCodeCamp Profile
title: "freeCodeCamp — Profile"
slug: freecodecamp
upstream: https://github.com/freeCodeCamp/freeCodeCamp
pinned_sha: 0ecad898
pinned_date: 2026-11-27
nearest_tag_at_pin: "none"
license: "BSD-3-Clause"
maintainer: "freeCodeCamp.org"
study: studies/curriculum-design-interoperability-standards
profile_path: studies/curriculum-design-interoperability-standards/freecodecamp
theme: "A. Curriculum structure"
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
site_uuid: 4aac4b49-9b8d-4245-8eb0-48a5dced3a63
hex_code: cwp8xl
lede: "Superblocks list chapters, modules and blocks by name; blocks list Markdown challenges. Composition by reference, at scale."
tags:
  - Profile
  - Curricula-V
  - Curriculum-Structure
  - JSON
  - Markdown
  - Composition
publish: true
type: Profiles
from: "studies/curriculum-design-interoperability-standards"
from_path: "context-v/profiles/Profile__freeCodeCamp.md"
---
# freeCodeCamp — Profile

Pinned at `0ecad898` (2026-11-27) in `studies/curriculum-design-interoperability-standards/freecodecamp`, from [freeCodeCamp/freeCodeCamp](https://github.com/freeCodeCamp/freeCodeCamp). Maintained by freeCodeCamp.org. License: BSD-3-Clause.

## The bet

Curriculum as superblock, chapter, module and block JSON over Markdown challenges.

## What it answers for curricula-v

Structure files (`curriculum/structure/superblocks/*.json`) reference blocks by name, and blocks reference challenges written in Markdown. Blocks are named once and listed from wherever they are used: a large-scale working example of reference-not-copy composition.

## Start reading at

- `freecodecamp/curriculum/structure/curriculum.json`
- `freecodecamp/curriculum/structure/superblocks/`
- `freecodecamp/curriculum/structure/blocks/`
- `freecodecamp/curriculum/challenges/`
- `freecodecamp/curriculum/schema/`

## Notes

- Cloned shallow (`--depth 1`, `shallow = true` in `.gitmodules`) because the full history is large. Only the pinned commit is on disk.

*This is a first-pass orientation profile written at pin time. It points into the upstream code; it does not summarize it.*
