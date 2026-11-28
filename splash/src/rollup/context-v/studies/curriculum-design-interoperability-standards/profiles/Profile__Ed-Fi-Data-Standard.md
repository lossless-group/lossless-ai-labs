---
name: Ed-Fi Data Standard Profile
title: "Ed-Fi Data Standard — Profile"
slug: ed-fi-data-standard
upstream: https://github.com/Ed-Fi-Alliance-OSS/Ed-Fi-Data-Standard
pinned_sha: 0c6977b9
pinned_date: 2026-11-25
nearest_tag_at_pin: "v6.1.0"
license: "Apache-2.0"
maintainer: "Ed-Fi Alliance"
study: studies/curriculum-design-interoperability-standards
profile_path: studies/curriculum-design-interoperability-standards/ed-fi-data-standard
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
site_uuid: 14a9c842-f842-4fb1-bc47-7e61588963be
hex_code: egi4do
lede: "Ed-Fi's K-12 data model as Mermaid entity diagrams: course catalog, sections, bell schedules, standards, graduation plans and paths."
tags:
  - Profile
  - Curricula-V
  - Ed-Fi
  - K12
  - Data-Model
publish: true
type: Profiles
from: "studies/curriculum-design-interoperability-standards"
from_path: "context-v/profiles/Profile__Ed-Fi-Data-Standard.md"
---
# Ed-Fi Data Standard — Profile

Pinned at `0c6977b9` (2026-11-25) in `studies/curriculum-design-interoperability-standards/ed-fi-data-standard`, from [Ed-Fi-Alliance-OSS/Ed-Fi-Data-Standard](https://github.com/Ed-Fi-Alliance-OSS/Ed-Fi-Data-Standard). Maintained by Ed-Fi Alliance. License: Apache-2.0.

## The bet

K-12 operational data model, with entity diagrams per domain and XSD/OpenAPI bindings.

## What it answers for curricula-v

How an institution models course catalogs, sections, bell schedules, learning standards, graduation plans and paths. Useful for where curricula-v's authoring model has to meet a school's operational one (Focus Block vs. class period, Arc vs. section).

## Start reading at

- `ed-fi-data-standard/Models/TeachingAndLearning-CourseCatalog.mmd`
- `ed-fi-data-standard/Models/TeachingAndLearning-SectionsAndPrograms.mmd`
- `ed-fi-data-standard/Models/Path.mmd`
- `ed-fi-data-standard/Models/BellSchedule.mmd`
- `ed-fi-data-standard/Models/Assessment-Standards.mmd`
- `ed-fi-data-standard/Schemas/JSON/`
- `ed-fi-data-standard/Schemas/Bulk/`

*This is a first-pass orientation profile written at pin time. It points into the upstream code; it does not summarize it.*
