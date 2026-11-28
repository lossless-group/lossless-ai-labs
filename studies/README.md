# Studies

A *study* is a curated reference collection — a directory of upstream specs,
prior art, reference implementations, papers, or codebases — gathered
**before** a decision is made or a feature is built. It is not a project (it
ships nothing) and not documentation (it lives, it's checked-out code). It is
a reading list with structure, pinned in git so it never rots out from under
us.

This directory holds those collections. Each subdirectory is one study, named
for its topic.

## Why studies exist

The temptation in AI work is to start coding and let the agent fill the gaps
from training data. That works for routine code. It fails for *convention*:
how we name files, structure folders, shape data, or talk to other systems.
Conventions are choices that have already been made by someone else, and the
"right" answer is usually the one that converges across three or four mature
projects in the same space.

A study is the cheap way to get that convergence in front of you and the
agent before you commit to a design.

## Why frontload them

- **Better decisions.** A choice backed by a small evidence base of real
  implementations beats a gut take, and the conversation with stakeholders is
  shorter when the evidence is one `cd` away.
- **Less reinvention.** Patterns like front-matter schemas, lockfile shapes,
  or skill manifests have already been worked out. Studying them surfaces
  the trade-offs other people already paid for.
- **Reusable across projects.** A study lives outside of any one feature
  branch. Later work in the same domain references the same pinned SHAs.
- **Better context for agents.** Pointing an agent at a study ("look at how
  `open-spec` handles change proposals in `studies/open-specs-and-standards/open-spec/`")
  produces grounded answers. Asking it to recall the same thing from training
  data produces plausible-but-stale ones.

## Why reference them during development

The study is meant to be opened, not just cited. When a question comes up
mid-build — "what should this front-matter field be called?", "how do we
version this schema?" — the answer should come from the study, not be
re-derived. The study is the project's institutional memory for that domain.

## How to set one up properly

1. **Name the question.** A study is for a domain question, not a wishlist.
   Examples: "How do open specs structure agent-facing files?",
   "What conventions exist for AI evaluation harnesses?". Write the question
   into the study's `README.md` first; everything else hangs off of it.

2. **Pick the directory.** Create `studies/<topic-slug>/`. Use a slug that
   reads naturally (`open-specs-and-standards`, not `oss`).

3. **Pin references as submodules.** For each upstream you want to study,
   add it as a git submodule. Submodules pin a SHA, so what you read today
   is what someone reads in a month — even if the upstream rewrites history.

4. **Write the README.** At minimum:
   - The question being investigated.
   - For each reference: link, maintainer, one-paragraph "why this is here".
   - A reading-checklist or list of sub-inquiries to drive a pass through
     the material (what to compare, what to extract).

5. **Add an inquiry log.** Optional but useful: a `context-v/inquiry/` (or
   similar) folder where you keep your in-progress notes, tree dumps, and
   findings as you read. These are *yours*, separate from the upstream
   material.

6. **Promote when it grows.** When a study accumulates more than four or
   five references, or starts to grow its own tooling (parsers, scripts,
   visualizations), promote it to its own GitHub repo and make it a single
   submodule of `ai-labs`. Pattern: `lossless-group/study-<topic-slug>`. The
   in-place subdirectory becomes a submodule pointer; the study's nested
   references stay nested. See `open-specs-and-standards/` for a worked
   example.

## Anti-patterns

- **Writing summaries instead of pinning code.** A paragraph paraphrasing
  what `llms.txt` does isn't a study — it's a hot take that will rot. The
  upstream repo *is* the artifact.
- **Boundless scope.** A study without a question becomes a junk drawer.
  When in doubt, split into two studies.
- **Treating it like docs.** A study isn't trying to teach. It's a place to
  *find evidence* when a decision is on the table.

## Current studies

- [open-specs-and-standards](./open-specs-and-standards) — what conventions
  have converged for human + AI agent cooperation through files
  (`AGENTS.md`, `SKILL.md`, `llms.txt`, `DESIGN.md`, MCP, A2A, etc).
  Promoted to `lossless-group/study-open-specs-and-standards`.
- [memory-layers-for-agents](./memory-layers-for-agents) — how production
  memory systems for AI agents structure recall across vector / graph / KV
  stores, scopes, and serialization (Mem0, Neo, StateBench, …). Promoted to
  `lossless-group/study-memory-layers-for-agents`.
- [data-analytics-specifications-and-standards](./data-analytics-specifications-and-standards)
  — open, machine-validatable specs across the analytics stack: dataset
  descriptors, columnar storage, in-memory formats, and grammars of
  graphics (Data Package, Parquet, Arrow, Vega-Lite, Plot, ggsql).
  Promoted to `lossless-group/study-data-analytics-specifications-and-standards`.
- [vector-databases](./vector-databases) — how open-source vector/context
  databases structure embedding storage, recall ranking, payload schemas,
  filter expressivity, persistence, and ANN-algorithm choice (Chroma,
  LanceDB, Milvus, pgvector, Qdrant, Weaviate). Promoted to
  `lossless-group/study-vector-databases`.
- [markdown-parse-serve-render](./markdown-parse-serve-render) — how mature
  projects parse, serve, and render Markdown across CommonMark/GFM/Pandoc/
  directive dialects; foundation for the `lossless-flavored-markdown` (LFM)
  work and the `astro-knots` family (Markdoc, markdown-rs, Marksman,
  Panache, remark). Promoted to
  `lossless-group/study-markdown-parse-serve-render`.
- [agent-harnesses](./agent-harnesses) — how coding/conversational-agent
  runtimes organize files, persist memory, trace tool calls, scope
  MCP/tools, and load skills (opencode, goose, aider, OpenHands,
  mcp-python-sdk, continue, autogen, cline, codex, pi). Promoted to
  `lossless-group/study-agent-harnesses`.
- [conversational-ui-and-native-shells](./conversational-ui-and-native-shells)
  — how native, especially Tauri-based, chat apps structure state,
  multi-context switching, local persistence, and MCP-client integration
  (Kaas, openagent, Dive, 5ire, anything-llm, routa, open-vibe,
  librechat). Promoted to
  `lossless-group/study-conversational-ui-and-native-shells`.
- [sync-and-content-version-control](./sync-and-content-version-control) —
  for a folder of documents shared bidirectionally between an operator and a
  non-technical client, backed by blob storage, at which layer does history
  live: the transport, the store, the application, or the document? (jj,
  Seafile, Syncthing, restic, Kopia, Automerge). Promoted to
  `lossless-group/study-sync-and-content-version-control`.
- [adhd-and-executive-function-skills](./adhd-and-executive-function-skills)
  — when an agent skill compensates for ADHD or other executive-function
  limits, does it shape the reply, steer the session's task flow, or keep
  state outside the chat? Intel for hope-ai and kay-os (i-have-adhd,
  nd-skills, claude-adhd-skills, adhd-claude-skill, audhd-executive-function,
  adhd-copilot, dsh-adhd-copilot, adhd-skills, adhd-study-coach). Promoted to
  `lossless-group/study-adhd-and-executive-function-skills`.
- [content-authoring-tools](./content-authoring-tools) — which
  content-authoring tools keep Markdown and open formats first-class, so an
  AI agent can read and write the same store the human uses? Second brains
  (Baalda, Logseq, SiYuan, Anytype, AFFiNE, AppFlowy, Joplin, Trilium, …),
  team wikis (Outline, Docmost), Markdown editors (MarkText, Zettlr,
  Milkdown, …), and Markdown/plain-source notebooks (Livebook, Pluto, mystmd,
  Notebook Kit, …). Promoted to
  `lossless-group/study-content-authoring-tools`.
- [agent-workspace-bundles](./agent-workspace-bundles) — what does it take
  to package everything an agent did in a session (files, code, tools,
  environment, secrets) as one folder that can be shared with the secrets
  left behind? Bundle formats (RO-Crate, Letta `.af`, `.mcpb`, Frictionless
  Data Package, Dev Containers) and sandbox runtimes beyond Docker
  (containerd, Podman, Apple `container`, gVisor, Firecracker, E2B,
  Cloudflare Sandbox SDK, Pyodide). Promoted to
  `lossless-group/study-agent-workspace-bundles`.
- [curriculum-design-interoperability-standards](./curriculum-design-interoperability-standards)
  — how do standards, platforms and plain-text projects model curriculum
  (objectives and competencies, prerequisites, learning objects, sessions,
  assessment, credentials, packaging), so we can design curricula-v, an
  open, plain-text, remixable curriculum standard? (CASE, CTDL, Common
  Cartridge, OLX, cmi5, QTI, Open Badges, xAPI, schema.org/LRMI, PathMX,
  freeCodeCamp, OpenStax, Kolibri, LiaScript, PreTeXt, Dataview, LinkML, …).
  Promoted to `lossless-group/study-curriculum-design-interoperability-standards`.
