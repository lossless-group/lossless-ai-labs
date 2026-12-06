---
title: "SurrealDB 4 is the floor for the W4 index layer"
lede: "corpora-builder has no SurrealDB yet, but W4 plans to index into augment-it's shared instance. That instance is pre-4.0, and 4.0 changes what a new client should assume."
date_created: 2026-11-28
date_modified: 2026-11-28
date_authored_initial_draft: 2026-11-28
date_authored_current_draft: 2026-11-28
authors:
  - Michael Staton
augmented_with:
  - Claude Code on Claude Opus 5.5
semantic_version: 0.0.0.1
status: Open
site_uuid: 1b0ea832-f9e0-47b1-b3c1-960ad99fa93d
hex_code: llfdt2
tags:
  - Issue
  - Corpora-Builder
  - SurrealDB
  - Breaking-Changes
  - Tenancy
publish: true
type: Issues
from: "corpora-builder"
from_path: "context-v/issues/SurrealDB-4-Is-The-Floor-For-The-W4-Index-Layer.md"
---
# SurrealDB 4 Is the Floor for the W4 Index Layer

## What happened

SurrealDB 4.0.0 shipped 2026-11-03 and 4.0.1 on 2026-11-09. corpora-builder doesn't use SurrealDB yet: the MVP plan says "No SurrealDB," and the queryable layer waits for W4 in `Corpora-Builder-System-Design.md`. W4 does, however, assume the shared multi-client instance that `augment-it` runs today, and that instance is on 3.x at an unrecorded version. Its upgrade is tracked in `augment-it/context-v/issues/SurrealDB-4-Readiness-SDK-MCP-Restore-and-Server-Version.md`.

Nothing here is broken. This issue fixes the starting assumptions so W4 isn't built against a version that's on its way out.

## What W4 should assume

From the [3.x to 4.0 guide](https://surrealdb.com/docs/operate/upgrading/3x-to-4x) and the [4.0 release notes](https://surrealdb.com/releases/4.0), read in full on 2026-11-28:

- **Client:** `surrealdb` JS SDK **≥ 2.2.2**. Releases before 2.1 refuse a 4.0 server, and 2.2.x speaks CBOR v2. It also works against 3.x, so it's safe to start on before the server moves.
- **Server target:** 4.0.x. Don't start new work on 3.x behaviour.
- **Order:** never rely on row order or `LIMIT` without `ORDER BY`. 4.0 splits scans across threads.
- **Schema changes:** on a database created by 4.0 (compatibility level 4), a `SCHEMAFULL` table with records refuses a field change unless the statement says `MIGRATE EXISTING ROWS`. That fits files-as-truth: an index can be rebuilt from frontmatter. Treat migrations as named and re-runnable.
- **Tenancy tiers:** 4.0 adds scoped HTTP paths (`/ns/{ns}/db/{db}/…`), `DEFINE API … SECURITY INVOKER` and finer `--allow-mcp` tool controls. These are useful building blocks for the "isolated namespace" tier W4 names.
- **The 4.0 security fixes** include several permission bypasses affecting 3.3.5 and earlier, which matters for a shared multi-client instance. W4 shouldn't index client corpora into a shared instance that's still on 3.x.
- **MCP:** use the built-in `surreal db mcp` / `/mcp` server or Cloud's hosted one. The standalone `surrealmcp` repo is archived.

## What to do

1. When W4's domain-model spec is written, state SDK ≥ 2.2.2 and server 4.0.x as requirements.
2. Don't connect corpora-builder to the shared instance until `augment-it`'s readiness issue closes with the server on 4.0.x.
3. Decide in W4 whether corpora-builder gets its own namespace from day one, which is easier on 4.0 than retrofitting later.

## Related

- `context-v/explorations/Corpora-Builder-System-Design.md` (W4)
- `augment-it/context-v/issues/SurrealDB-4-Readiness-SDK-MCP-Restore-and-Server-Version.md`
