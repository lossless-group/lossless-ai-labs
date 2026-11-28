---
name: MarkdownDB Profile
title: "MarkdownDB — Profile"
slug: markdowndb
upstream: https://github.com/flowershow/markdowndb
pinned_sha: f53cfef4
pinned_date: 2026-05-21
nearest_tag_at_pin: "v0.9.5"
license: "MIT"
maintainer: "Flowershow (Datopian)"
study: studies/curriculum-design-interoperability-standards
profile_path: studies/curriculum-design-interoperability-standards/markdowndb
theme: "H. Relationships without a database"
shallow: false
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
site_uuid: 134a1d09-3258-4d83-b0f6-4a35ac2105ff
hex_code: 9rjk4c
lede: "Turns a folder of Markdown into a SQLite or JSON index of files, tags and links, while the files stay the source of truth."
tags:
  - Profile
  - Curricula-V
  - Markdown
  - Index
  - SQLite
publish: true
type: Profiles
from: "studies/curriculum-design-interoperability-standards"
from_path: "context-v/profiles/Profile__MarkdownDB.md"
---
# MarkdownDB — Profile

Pinned at `f53cfef4` (2026-05-21) in `studies/curriculum-design-interoperability-standards/markdowndb`, from [flowershow/markdowndb](https://github.com/flowershow/markdowndb). Maintained by Flowershow (Datopian). License: MIT.

## The bet

Indexes Markdown files, front matter, tags and links into SQLite or JSON.

## What it answers for curricula-v

Builds an index from files while the files stay the truth: files, tags and links tables, with schema validation on front matter. A ready pattern for curricula-v's later index without making a database the source.

## Start reading at

- `markdowndb/src/lib/schema.ts`
- `markdowndb/src/lib/parseFile.ts`
- `markdowndb/src/lib/indexFolder.ts`
- `markdowndb/src/lib/validate.ts`
- `markdowndb/DESIGN.md`

*This is a first-pass orientation profile written at pin time. It points into the upstream code; it does not summarize it.*
