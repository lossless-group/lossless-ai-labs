---
name: sandpaper (Carpentries Workbench engine) Profile
title: "sandpaper (Carpentries Workbench engine) — Profile"
slug: carpentries-sandpaper
upstream: https://github.com/carpentries/sandpaper
pinned_sha: 25ca30a7
pinned_date: 2026-11-16
nearest_tag_at_pin: "0.21.2"
license: "Custom (see LICENSE)"
maintainer: "The Carpentries"
study: studies/curriculum-design-interoperability-standards
profile_path: studies/curriculum-design-interoperability-standards/carpentries-sandpaper
theme: "A. Curriculum structure"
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
site_uuid: d5d4dd41-e02a-4239-9fd8-2f839e6e22a8
hex_code: owjfvv
lede: "The engine behind the Carpentries Workbench: how a plain-file lesson gets validated, its fenced divs parsed and its site built."
tags:
  - Profile
  - Curricula-V
  - Carpentries
  - Validation
  - Build-Tooling
publish: true
type: Profiles
from: "studies/curriculum-design-interoperability-standards"
from_path: "context-v/profiles/Profile__sandpaper.md"
---
# sandpaper (Carpentries Workbench engine) — Profile

Pinned at `25ca30a7` (2026-11-16) in `studies/curriculum-design-interoperability-standards/carpentries-sandpaper`, from [carpentries/sandpaper](https://github.com/carpentries/sandpaper). Maintained by The Carpentries. License: Custom (see LICENSE).

## The bet

The R package that validates and builds Workbench lessons.

## What it answers for curricula-v

Shows how a plain-file lesson format is validated and built: what `config.yaml` keys mean, how episode fenced divs (objectives, questions, keypoints, challenge, solution) are parsed. The tooling half of the template above.

## Start reading at

- `carpentries-sandpaper/R/`
- `carpentries-sandpaper/inst/`
- `carpentries-sandpaper/vignettes/`

## Notes

- GitHub could not match a standard license. Check the repo's own license or notice files before reusing anything.

*This is a first-pass orientation profile written at pin time. It points into the upstream code; it does not summarize it.*
