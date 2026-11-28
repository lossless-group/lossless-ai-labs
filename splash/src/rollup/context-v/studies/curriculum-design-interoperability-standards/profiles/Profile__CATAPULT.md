---
name: CATAPULT Profile
title: "CATAPULT — Profile"
slug: catapult
upstream: https://github.com/adlnet/CATAPULT
pinned_sha: 806c0baa
pinned_date: 2026-01-20
nearest_tag_at_pin: "v1.0.8"
license: "Apache-2.0"
maintainer: "ADL Initiative"
study: studies/curriculum-design-interoperability-standards
profile_path: studies/curriculum-design-interoperability-standards/catapult
theme: "B. Packaging and interchange"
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
site_uuid: 436eec68-e204-4f14-bcdd-48221c361ad2
hex_code: o28d1c
lede: "ADL's cmi5 player, conformance test suite and example courses: what a valid cmi5 package looks like, and how that gets tested."
tags:
  - Profile
  - Curricula-V
  - cmi5
  - Conformance
  - Test-Suite
publish: true
type: Profiles
from: "studies/curriculum-design-interoperability-standards"
from_path: "context-v/profiles/Profile__CATAPULT.md"
---
# CATAPULT — Profile

Pinned at `806c0baa` (2026-01-20) in `studies/curriculum-design-interoperability-standards/catapult`, from [adlnet/CATAPULT](https://github.com/adlnet/CATAPULT). Maintained by ADL Initiative. License: Apache-2.0.

## The bet

cmi5 test suite, player and course examples.

## What it answers for curricula-v

Real cmi5 course structures (`course_examples/`) and the conformance tests that define what a valid package is. Shows how a structure spec gets a test suite.

## Start reading at

- `catapult/course_examples/`
- `catapult/cts/`
- `catapult/player/`
- `catapult/docs/`

## Notes

- Cloned shallow (`--depth 1`, `shallow = true` in `.gitmodules`) because the full history is large. Only the pinned commit is on disk.

*This is a first-pass orientation profile written at pin time. It points into the upstream code; it does not summarize it.*
