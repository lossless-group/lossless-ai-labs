---
name: Oppia Profile
title: "Oppia — Profile"
slug: oppia
upstream: https://github.com/oppia/oppia
pinned_sha: 33eb2a2c
pinned_date: 2026-11-28
nearest_tag_at_pin: "none"
license: "Apache-2.0"
maintainer: "Oppia Foundation"
study: studies/curriculum-design-interoperability-standards
profile_path: studies/curriculum-design-interoperability-standards/oppia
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
site_uuid: a64bc402-fb5b-4b14-8e04-dcfbd1788660
hex_code: gusj9r
lede: "Topics, skills and stories whose nodes declare prerequisite and acquired skills: Oppia's domain layer is curriculum structure in code."
tags:
  - Profile
  - Curricula-V
  - Skills
  - Prerequisites
  - Interactive-Lessons
publish: true
type: Profiles
from: "studies/curriculum-design-interoperability-standards"
from_path: "context-v/profiles/Profile__Oppia.md"
---
# Oppia — Profile

Pinned at `33eb2a2c` (2026-11-28) in `studies/curriculum-design-interoperability-standards/oppia`, from [oppia/oppia](https://github.com/oppia/oppia). Maintained by Oppia Foundation. License: Apache-2.0.

## The bet

Topics, skills, stories and explorations, with prerequisite and acquired skills per story node.

## What it answers for curricula-v

A production learning platform whose domain layer encodes skills with prerequisites, stories made of nodes that acquire skills, topics that group them, and a question bank keyed to skills. Directly comparable to Lode, Checkpoint and Objective.

## Start reading at

- `oppia/core/domain/skill_domain.py`
- `oppia/core/domain/story_domain.py`
- `oppia/core/domain/topic_domain.py`
- `oppia/core/domain/question_domain.py`
- `oppia/core/domain/classroom_config_domain.py`
- `oppia/extensions/interactions/`

## Notes

- Cloned shallow (`--depth 1`, `shallow = true` in `.gitmodules`) because the full history is large. Only the pinned commit is on disk.

*This is a first-pass orientation profile written at pin time. It points into the upstream code; it does not summarize it.*
