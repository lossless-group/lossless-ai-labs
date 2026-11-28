---
name: OpenSALT Profile
title: "OpenSALT — Profile"
slug: opensalt
upstream: https://github.com/opensalt/opensalt
pinned_sha: f719f240
pinned_date: 2026-11-02
nearest_tag_at_pin: "ky"
license: "MIT"
maintainer: "OpenSALT project (PCG Education)"
study: studies/curriculum-design-interoperability-standards
profile_path: studies/curriculum-design-interoperability-standards/opensalt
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
site_uuid: a7d7d548-236f-4df7-aefc-95e12e96c33e
hex_code: ge2l68
lede: "The fullest open implementation of CASE: standards documents, items, rubrics and crosswalk associations between frameworks."
tags:
  - Profile
  - Curricula-V
  - CASE
  - Standards-Alignment
  - Crosswalks
publish: true
type: Profiles
from: "studies/curriculum-design-interoperability-standards"
from_path: "context-v/profiles/Profile__OpenSALT.md"
---
# OpenSALT — Profile

Pinned at `f719f240` (2026-11-02) in `studies/curriculum-design-interoperability-standards/opensalt`, from [opensalt/opensalt](https://github.com/opensalt/opensalt). Maintained by OpenSALT project (PCG Education). License: MIT.

## The bet

Standards alignment tool built on CASE, with crosswalks between frameworks.

## What it answers for curricula-v

The most complete open implementation of CASE entities (`LsDoc`, `LsItem`, `LsAssociation`, `CfRubric`). Answers how a Standard/Publisher and its Objectives are stored, versioned and crosswalked, and how one framework's items get associated with another's.

## Start reading at

- `opensalt/core/src/Entity/Framework/LsItem.php`
- `opensalt/core/src/Entity/Framework/LsAssociation.php`
- `opensalt/core/src/Entity/Framework/LsDoc.php`
- `opensalt/core/src/Entity/Framework/CfRubric.php`

*This is a first-pass orientation profile written at pin time. It points into the upstream code; it does not summarize it.*
