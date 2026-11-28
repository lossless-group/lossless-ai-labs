---
name: Open edX demo course Profile
title: "Open edX demo course — Profile"
slug: openedx-demo-course
upstream: https://github.com/openedx/openedx-demo-course
pinned_sha: 494507ef
pinned_date: 2026-07-27
nearest_tag_at_pin: "none"
license: "AGPL-3.0"
maintainer: "Open edX"
study: studies/curriculum-design-interoperability-standards
profile_path: studies/curriculum-design-interoperability-standards/openedx-demo-course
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
site_uuid: 6da77b82-102a-4e73-9bbd-99e33ea34cab
hex_code: jdr799
lede: "A complete Open edX course in OLX, its course tree kept as XML files on disk, plus a demo content library for reuse."
tags:
  - Profile
  - Curricula-V
  - OLX
  - Open-edX
  - Course-As-Files
publish: true
type: Profiles
from: "studies/curriculum-design-interoperability-standards"
from_path: "context-v/profiles/Profile__Open-edX-demo-course.md"
---
# Open edX demo course — Profile

Pinned at `494507ef` (2026-07-27) in `studies/curriculum-design-interoperability-standards/openedx-demo-course`, from [openedx/openedx-demo-course](https://github.com/openedx/openedx-demo-course). Maintained by Open edX. License: AGPL-3.0.

## The bet

A full course in OLX: the course tree as XML files on disk.

## What it answers for curricula-v

OLX is course-as-files already: chapters, sequentials, verticals and components as XML files, with policy JSON beside them. Compare its folder-per-type layout with curricula-v's file-per-object idea. Also has a content library, Open edX's reuse mechanism.

## Start reading at

- `openedx-demo-course/demo-course/course/`
- `openedx-demo-course/demo-content-library/`
- `openedx-demo-course/README.rst`

## Notes

- Cloned shallow (`--depth 1`, `shallow = true` in `.gitmodules`) because the full history is large. Only the pinned commit is on disk.

*This is a first-pass orientation profile written at pin time. It points into the upstream code; it does not summarize it.*
