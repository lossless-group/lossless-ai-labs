---
name: Alexandrie Profile
title: Alexandrie — Profile
slug: alexandrie
upstream: https://github.com/Smaug6739/Alexandrie
pinned_sha: 33e4bb2
pinned_date: 2026-11-08
version_at_pin: "v8.14.4, plus 1 commit"
license: MIT
maintainer: Smaug6739
study: studies/content-authoring-tools
profile_path: studies/content-authoring-tools/alexandrie
profile_kind: Self-hosted wiki — Go (Gin) API over MySQL and S3-style file storage, with a Nuxt 4 + CodeMirror 6 web app
date_created: 2026-12-02
date_modified: 2026-12-02
date_authored_initial_draft: 2026-12-02
date_authored_current_draft: 2026-12-02
authors:
  - Michael Staton
augmented_with:
  - Claude Code on Claude Opus 5.5
at_semantic_version: 0.0.0.1
status: Reference
site_uuid: 65b034f8-3fe5-45d7-a8eb-6a1181be548b
hex_code: yi8498
lede: >-
  The only team wiki here that stores Markdown as Markdown, but in MySQL rows,
  behind a browser login, and with whoever saves last winning.
summary: >-
  Profile of Alexandrie as pinned in the content-authoring-tools study. Covers
  the single nodes table holding Markdown text beside browser-rendered HTML,
  the cookie-only REST API with no token or MCP support, full-document PUT with
  no conflict check, offline edits replayed from IndexedDB, numeric internal
  links, and lossy front matter on import and export.
tags:
  - Profile
  - Alexandrie
  - Team-Wiki
  - Markdown
  - CodeMirror
  - Self-Hosted
publish: true
type: Profiles
from: "studies/content-authoring-tools"
from_path: "context-v/profiles/Profile__Alexandrie.md"
---
# Alexandrie — Profile

A profile of Alexandrie as it lives in this study (`studies/content-authoring-tools/alexandrie`, pinned at `33e4bb2`, 2026-11-08). MIT. A Go API (`backend/`), a Nuxt web app (`frontend/`), and a docs site (`docs/`). Claims come from reading the code; we did not run it. Paths are relative to the pin.

## TL;DR

Alexandrie is a self-hosted wiki for teams. You edit real Markdown in CodeMirror, and the server saves that text unchanged in a MySQL row. Next to it, the server saves HTML that the browser rendered.

That makes it simpler than [[Profile__Outline]] and [[Profile__Docmost]], which convert Markdown to and from a rich-text tree. But an agent gets no files, API keys, or MCP server.

**One sentence:** *the text is agent-friendly, but the way in is not.*

## How it works

- **One table holds everything.** Workspaces, categories, documents and uploads are all rows in `nodes`, told apart by `role` 1 to 4 (`backend/app/migrations/000010_nodes.up.sql:6-31`). `parent_id` makes the tree.
- **Markdown and HTML sit side by side.** `content` holds Markdown and `content_compiled` holds HTML (`:22-23`).
- **The browser renders the HTML.** The editor runs markdown-it and sends the result (`frontend/app/components/MarkdownEditor/MarkdownEditor.vue:194`). The server cleans it before saving (`backend/services/node.service.go:229`).
- **Search** uses MySQL full-text indexes (`backend/app/migrations/000013_fulltext_search.up.sql`).
- **Extra syntax** includes `:::` containers for colored boxes, details and columns (`frontend/app/helpers/markdown/container.ts:7-19`), KaTeX, and Mermaid.
- **Uploads** go to S3-style storage.

## Agent reach

| Want to | Can an agent? | How |
|---|---|---|
| Read or write files on disk | No | Documents are database rows |
| Use the REST API | With work | `/api/nodes` has create, read, update, delete and search (`backend/router/routes/nodes.go:17-36`) |
| Sign in with an API key | No | The auth check reads only an `Authorization` cookie (`backend/middlewares/authentification.go:26`). By default it lasts 30 minutes and needs refreshing (`backend/config.toml:64-65`) |
| Use MCP | No | No mention of MCP in the backend or docs |
| Write Markdown only | Not fully | Pages display the saved HTML, so the agent must render and send that too |
| Edit one section | No | `PUT` replaces the whole row (`backend/repositories/node.repository.go`, `Update`) |

## What's clever

**Editing the text itself.** Saving a document does not translate its Markdown into another format, so there is no round trip to lose detail in.

**Links by ID, shown by name.** An internal link is stored as `#726782907684193440`. The editor shows the document's name until your cursor touches it (`frontend/app/components/MarkdownEditor/modules/internalLinks.ts:6-7`, `:45-52`). Renaming a document can't break a link.

**One table, one permission model.** Every kind of item shares the same tree and access rules.

## Costs / limits

- **Last save wins.** `UpdateNode` never compares timestamps or versions, so one person can silently overwrite another (`backend/services/node.service.go:185-258`). We found no live co-editing library in the dependencies.
- **Offline edits make that worse.** The browser queues whole documents and replays them on reconnect (`frontend/app/services/localDB.ts`). An old offline copy can replace newer work.
- **A failed sync can lose edits.** The queue is cleared before replay (`frontend/app/stores/nodes.store.ts:66-67`). Network failures during create, update and delete are queued again. Other errors, such as a lost permission, are not.
- **Links mean little outside the app.** A bare number is unreadable to other Markdown tools.
- **Front matter is lossy.** Import keeps only `description` and `tags`, and takes the name from the filename (`frontend/app/helpers/node.ts:67-89`; `frontend/app/helpers/backups/Importer.ts:147-158`). Export writes only `title`, `description` and `tags` (`node.ts:58-65`).
- **Importing with front matter turned off creates empty documents.** `content` is set only inside that option's branch (`Importer.ts:146-152`). The option is on by default.
- **Backups are JSON, not Markdown files.** All documents go into one `documents.json` (`backend/services/backup.service.go:238-244`). Single documents can be exported as `.md`.

## Relevance to flave and Lossless

- **Borrow the link display.** Storing a stable ID and showing a name fits flave's CodeMirror editor. Keep a readable form too, such as `[[Name|id]]`, so the file works elsewhere.
- **Don't make clients render.** If HTML is cached, build it on the server from the Markdown, so any client can write plain text.
- **Check versions on every save.** [[Profile__VNote]] has the fix: `If-Match` refuses a save based on an old copy.
- **Smallest change to become agent-friendly:** API keys, server-side rendering, and a version check on `PUT`.

## Read next

- `backend/app/migrations/000010_nodes.up.sql` — the whole data model
- `backend/services/node.service.go` — saving and permissions
- `frontend/app/stores/nodes.store.ts` — offline queue and replay
- `frontend/app/helpers/markdown/` — the Markdown extensions

## Related

- [[Profile__Outline]] — a team wiki with a far better agent write path, but Markdown is converted
- [[Profile__Docmost]] — the same market, with API keys and MCP behind a paid license
- [[Profile__SilverBullet]] — also server-run Markdown, but as real files, with merging
- [[Profile__Zettlr]] — another CodeMirror 6 editor that swaps syntax for rendered text
