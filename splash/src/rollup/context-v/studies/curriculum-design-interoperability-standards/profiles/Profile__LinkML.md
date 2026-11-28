---
name: LinkML Profile
title: "LinkML — Profile"
slug: linkml
upstream: https://github.com/linkml/linkml
pinned_sha: eff06809
pinned_date: 2026-11-25
nearest_tag_at_pin: "none"
license: "Apache-2.0"
maintainer: "LinkML project"
study: studies/curriculum-design-interoperability-standards
profile_path: studies/curriculum-design-interoperability-standards/linkml
theme: "H. Relationships without a database"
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
site_uuid: b4f74667-14c5-4cbc-b6a9-595ac7bde269
hex_code: o66xnc
lede: "Data models written once in YAML, then generated into JSON Schema, JSON-LD, SHACL, OWL and code. A way to define curricula-v's types."
tags:
  - Profile
  - Curricula-V
  - LinkML
  - Schema-Language
  - YAML
publish: true
type: Profiles
from: "studies/curriculum-design-interoperability-standards"
from_path: "context-v/profiles/Profile__LinkML.md"
---
# LinkML — Profile

Pinned at `eff06809` (2026-11-25) in `studies/curriculum-design-interoperability-standards/linkml`, from [linkml/linkml](https://github.com/linkml/linkml). Maintained by LinkML project. License: Apache-2.0.

## The bet

Schema language in YAML that generates JSON Schema, SHACL, OWL and Python.

## What it answers for curricula-v

Write a data model once in YAML and generate JSON Schema, JSON-LD contexts, SHACL and code from it. A candidate for how curricula-v defines its own object types once and validates plain files against them.

## Start reading at

- `linkml/SPECIFICATION.md`
- `linkml/examples/`
- `linkml/docs/`

## Notes

- Cloned shallow (`--depth 1`, `shallow = true` in `.gitmodules`) because the full history is large. Only the pinned commit is on disk.

*This is a first-pass orientation profile written at pin time. It points into the upstream code; it does not summarize it.*
