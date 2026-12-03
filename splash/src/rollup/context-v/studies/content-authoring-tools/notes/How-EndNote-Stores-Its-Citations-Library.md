---
title: "How EndNote Stores Its Citations Library"
lede: "EndNote, the citation manager, keeps a library as a small .enl handle beside a .Data folder holding a SQLite reference database, a PDF full-text index and attachment folders."
date_created: 2026-11-28
date_modified: 2026-11-28
date_authored_initial_draft: 2026-11-28
date_authored_current_draft: 2026-11-28
authors:
  - Michael Staton
augmented_with:
  - Claude Code on Claude Opus 5.5
at_semantic_version: 0.0.0.1
status: Draft
site_uuid: a914c740-a8a1-4d7f-9030-d7e4fb0cc484
tags:
  - Note
  - EndNote
  - Citations
  - Storage-Model
publish: true
from: "studies/content-authoring-tools"
from_path: "context-v/notes/How-EndNote-Stores-Its-Citations-Library.md"
---
# How EndNote Stores Its Citations Library

A quick note from a side question during the curricula-v work: how does a long-lived citation manager store its library? EndNote is not pinned in this study. It's closed source, so this note is a reference point next to the open tools.

**Owner.** EndNote belongs to **Clarivate**, which was spun out of Thomson Reuters in 2016. It's not owned by Microsoft. Microsoft's only connection is EndNote's Word plugin, "Cite While You Write".

***

## On disk

A library is a pair of siblings:

| Path | What it holds |
|---|---|
| `<Library>.enl` | The file a user opens. In current versions it's essentially a handle on the library; one observed `.enl` was 4 bytes. |
| `<Library>.Data/sdb/sdb.eni` | The reference database. To our understanding it's a **SQLite** file, with a references table whose numbered columns map to fields (author, year, title and so on). |
| `<Library>.Data/sdb/pdb.eni` | The full-text index of attached PDFs, used for searching inside them. |
| `<Library>.Data/PDF/` | Attachments, in numbered subfolders per reference (present only when a library has attachments). |
| `<Library>.Data/rdb/` | Restore and backup data, on some versions. |

Citation output styles, import filters and term lists live in EndNote's application folders, not in the library.

***

## What we could and couldn't verify

- **Verified:** the `.enl` plus `.Data/sdb/sdb.eni` and `pdb.eni` layout, on a 2020-era library on macOS.
- **Not verified:** that `sdb.eni` is SQLite, and its table layout. The files were iCloud placeholders that hadn't been downloaded (macOS reports "Resource deadlock avoided" when reading them), so they couldn't be opened. The SQLite claim comes from general knowledge of EndNote, not from inspection. To check, download the library (`brctl download <path>`) and open `sdb.eni` with `sqlite3`, read-only.

***

## Why it matters for this study

- **The truth lives in a database, not in files.** EndNote is the classic "local database, app-only UI" design: reachable by any SQLite tool in principle, but with no plain-text representation a person or agent can edit directly. It sits at the opposite end from Markdown-on-disk tools such as Logseq, SilverBullet and Zettlr.
- **Metadata is split from attachments.** Records live in one database, with a separate full-text index over the files. That's the same split the agent-reach question keeps meeting: what gets indexed versus what's the source of truth.
- **The reference to compare against** is Zotero (also SQLite, plus a `storage/` folder of attachments, with a local API and a large plugin ecosystem). Plain-text alternatives such as BibTeX or CSL-JSON files are the other end. None of these are pinned yet.
