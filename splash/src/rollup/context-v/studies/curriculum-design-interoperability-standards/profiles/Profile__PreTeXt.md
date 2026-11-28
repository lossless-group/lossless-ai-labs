---
name: PreTeXt Profile
title: "PreTeXt — Profile"
slug: pretext
upstream: https://github.com/PreTeXtBook/pretext
pinned_sha: 799363b7
pinned_date: 2026-11-26
nearest_tag_at_pin: "none"
license: "Custom (see LICENSE)"
maintainer: "The PreTeXt project"
study: studies/curriculum-design-interoperability-standards
profile_path: studies/curriculum-design-interoperability-standards/pretext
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
site_uuid: 8fb69c15-8cf7-4ed5-b2fe-5c0557fb2070
hex_code: yhk6ro
lede: "Textbooks as semantic XML validated by a RelaxNG schema, published to web, PDF, EPUB and braille. The rigorous end of text-first."
tags:
  - Profile
  - Curricula-V
  - PreTeXt
  - XML
  - Textbooks
  - Schema
publish: true
type: Profiles
from: "studies/curriculum-design-interoperability-standards"
from_path: "context-v/profiles/Profile__PreTeXt.md"
---
# PreTeXt — Profile

Pinned at `799363b7` (2026-11-26) in `studies/curriculum-design-interoperability-standards/pretext`, from [PreTeXtBook/pretext](https://github.com/PreTeXtBook/pretext). Maintained by The PreTeXt project. License: Custom (see LICENSE).

## The bet

Semantic XML for textbooks, published to web, PDF, EPUB and braille.

## What it answers for curricula-v

A RelaxNG-validated schema for textbook structure, exercises and cross-references. The rigorous end of text-first authoring: what a validated schema buys, and what it costs authors.

## Start reading at

- `pretext/schema/pretext.rnc`
- `pretext/examples/sample-book/`
- `pretext/examples/workbook/`
- `pretext/doc/`
- `pretext/xsl/`

## Notes

- Cloned shallow (`--depth 1`, `shallow = true` in `.gitmodules`) because the full history is large. Only the pinned commit is on disk.
- GitHub could not match a standard license. Check the repo's own license or notice files before reusing anything.

*This is a first-pass orientation profile written at pin time. It points into the upstream code; it does not summarize it.*
