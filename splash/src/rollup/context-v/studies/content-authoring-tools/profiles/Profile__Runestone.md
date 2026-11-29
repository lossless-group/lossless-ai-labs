---
name: Runestone Profile
title: Runestone — Profile
slug: runestone
upstream: https://github.com/simonbs/runestone
pinned_sha: d8d4a271
pinned_date: 2026-11-17
version_at_pin: "0.5.2-54-gd8d4a271"
license: MIT
maintainer: Simon B. Støvring
study: studies/content-authoring-tools
profile_path: studies/content-authoring-tools/runestone
profile_kind: Plain-text editor framework for iOS — a UIKit TextView (Swift) over a red-black-tree line index and Tree-sitter incremental parsing, with grammars, queries and themes supplied by the host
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
site_uuid: 3555647e-4834-45b1-88d0-b1a203d83572
hex_code: e1a64a
lede: >-
  The study's only native mobile editing surface, and the opposite bet to
  Milkdown: the text is the document, Tree-sitter grammars and .scm queries
  only paint it, and a theme is a function from highlight name to style, so a
  new format costs a grammar and a query file, not a schema.
summary: >-
  Profile of Runestone as pinned in the content-authoring-tools study. Runestone
  is a Swift framework, not an app: it stores nothing and reads no files, and
  its document is an NSMutableString indexed by a red-black tree of lines.
  Covers the TreeSitterLanguage contract (a parser pointer plus highlights,
  injections and folds queries), language layers and injections resolved
  through a host-supplied TreeSitterLanguageProvider, incremental re-parsing on
  every edit, the Theme protocol keyed by dotted highlight names, Markdown
  section folding, the edit and undo paths an embedding app (or agent) would
  use, the Writing Tools exclusion ranges, and what it teaches for flave and
  for the Notebooks for Every Plain-Text Format spec. Not to be confused with
  RunestoneInteractive/rs, pinned elsewhere as runestone-rs.
tags:
  - Profile
  - Runestone
  - Tree-sitter
  - iOS
  - Swift
  - Editor-Framework
  - Syntax-Highlighting
  - Theming
publish: true
type: Profiles
from: "studies/content-authoring-tools"
from_path: "context-v/profiles/Profile__Runestone.md"
---
# Runestone — Profile

A profile of Runestone as it lives in this study (`studies/content-authoring-tools/runestone`, pinned at `d8d4a271`, 2026-11-17, `git describe` → `0.5.2-54`). MIT, copyright Simon Støvring (`LICENSE`). Simon Støvring wrote nearly all of it (about 1,180 of 1,200 commits).

**Name clash.** This is `simonbs/runestone`, an iOS text-editor framework. It is unrelated to `RunestoneInteractive/rs`, the interactive-textbook platform pinned in the curriculum study as `runestone-rs`. Search both studies by path, not by the word "runestone".

This is the study's **plain-text editor engine** entry, and its only native mobile one. [[Profile__Milkdown]] is the rich-tree framework: the ProseMirror tree is the truth and Markdown is serialized from it. Runestone is the reverse. The string is the truth, and the syntax tree is a read-only overlay used to paint it.

## TL;DR

**Verdict: no answer to "where is the file" (it has none), but the best reference in the study for a source pane that understands many formats.** Each language is a Tree-sitter grammar plus query files. Highlighting, injected languages and folding are all queries over that tree. A theme maps dotted highlight names to styles. The host app owns persistence and any agent access. For flave and the Notebooks spec it is a model for *how to support many formats cheaply in the source view*, not for the rendered or form views.

## How it works

- **Package shape.** `Package.swift` declares two products, `Runestone` and `TreeSitter`. The Tree-sitter C runtime is compiled from `tree-sitter/lib/src/lib.c`, and `tree-sitter/` is itself a submodule (gitlink `10eb5ac1`; left uninitialized in this study, since we never recurse). iOS 14+ only (`platforms: [.iOS(.v14)]`). Catalyst "should mostly work" but is untested (`README.md`, "Catalyst").
- **Text storage.** `StringView` wraps one `NSMutableString` (`Sources/Runestone/TextView/Core/StringView.swift:14-45`). `LineManager` indexes lines in a `RedBlackTree` keyed by length, with byte counts kept per node (`LineManager/LineManager.swift:20`, `:232-236`; `RedBlackTree/RedBlackTree.swift`). The README credits AvalonEdit's `DocumentLineTree` for this design (`README.md`, "Performance").
- **Byte math is UTF-16.** `ByteCount(utf16Length:)` is `utf16Length * 2` (`Library/ByteCount.swift:17-19`), and the parser feeds Tree-sitter UTF-16 in the platform's byte order (`TreeSitter/TreeSitterParser.swift:81-93`). Tree-sitter offsets and `NSRange` therefore line up without transcoding.
- **Incremental parse on every edit.** Each replacement builds a `TreeSitterInputEdit` and calls `rootLanguageLayer.apply(edit)` (`TextView/SyntaxHighlighting/Internal/TreeSitter/TreeSitterInternalLanguageMode.swift:94-112`). The layer applies the edit to the old tree, re-parses, then updates child layers for injected languages (`TreeSitterLanguageLayer.swift:73-96`, `:192-223`). Since 2026-11-09, injected trees outside the edited range are shifted rather than re-parsed (`:225-249`, commit "Reuse injected syntax trees outside the edited range").
- **Highlighting is per line and cancellable.** The highlighter asks for captures in a line's byte range (`TreeSitterSyntaxHighlighter.swift:42-58`). The async path works on a `TreeSitterHighlightSnapshot`, which owns copies of the trees and checks `isCancelled` between layers (`TreeSitterHighlightSnapshot.swift:1-40`).

## The language contract (the important part)

A language is one object:

```swift
public init(_ language: OpaquePointer,
            highlightsQuery: TreeSitterLanguage.Query? = nil,
            injectionsQuery: TreeSitterLanguage.Query? = nil,
            indentationScopes: TreeSitterIndentationScopes? = nil,
            foldsQuery: TreeSitterLanguage.Query? = nil)
```

(`TextView/SyntaxHighlighting/TreeSitter/TreeSitterLanguage.swift:42-52`). The pointer is a generated `tree_sitter_<lang>()` parser. The queries are plain `.scm` text, loaded with `Query(contentsOf:)` or `Query(string:)` (`:70-88`). Runestone ships no grammars. Hosts get them from `simonbs/TreeSitterLanguages`, which splits each language into three packages: the parser C code, its queries, and a thin Runestone binding (`Documentation.docc/AddingATreeSitterLanguage.md`, "Using the TreeSitterLanguages Swift Package"). The runtime is Tree-sitter 0.27.1 and accepts grammar ABI 13–15 (same doc).

**Injections need a provider.** When an injections query captures a region, `TreeSitterInjectedLanguageMapper` names its language. The name comes from an `@injection.language` capture's text, an `injection.language` property, or the capture name (`TreeSitterInjectedLanguageMapper.swift:27-45`). The host then resolves that name through `TreeSitterLanguageProvider.treeSitterLanguage(named:)`, and `nil` means "leave it plain" (`TreeSitterLanguageProvider.swift:7-16`). The example app's provider maps `javascript`/`js`/`jsx` and `markdown_inline` (`Example/Example/Library/CodeSample.swift:118-129`). This is how Markdown works at all: the block grammar injects `markdown_inline`, and fenced code injects whatever its info string names.

**Folding is a query too.** `@fold` captures collapse a node's lines after the first. For Markdown, `@fold.heading` on `atx_heading`/`setext_heading` lets Runestone build sections from heading levels (`Documentation.docc/CodeFolding.md`, "Folding Markdown Sections"). The code reads the level from the `atx_hN_marker` or `setext_hN_underline` child and groups headings by container, so a heading inside a list item or block quote does not end a section outside it (`TreeSitterFoldingSnapshot.swift:87-107`, `:172-200`). Folding never changes the document or the undo stack (`CodeFolding.md`).

## The theme contract

`Theme` is a protocol with about fifteen chrome properties: font, text color, gutter, line numbers, selected line, invisible characters, page guide and marked text. It adds per-highlight callbacks `textColor(for:)`, `font(for:)`, `fontTraits(for:)`, `shadow(for:)`, and since late 2026, `highlightStyle(for:) -> HighlightStyle?` (`TextView/Appearance/Theme.swift:4-73`). Defaults are filled in by a protocol extension (`:77-100`).

- **Highlight names are open strings.** They come from whatever the grammar's `highlights.scm` captures. Runestone defines no fixed list. Themes should fall back from `function.builtin` to `function` by stripping dotted components (`Documentation.docc/CreatingATheme.md`). The example themes do exactly that in `HighlightName.init?` (`Example/Themes/Sources/RunestoneThemeCommon/HighlightName.swift:17-35`). In debug builds it logs each unrecognized name once, which is a cheap way to find what a new grammar emits.
- **Layering by specificity.** Captures sort by start, then longest first, then fewer name components first, so `variable.builtin` paints over `variable` (`TreeSitterLanguageLayer.swift:313-331`). `HighlightStyle` lets an inner capture *replace* the outer style, for example to clear a background, instead of adding to it (`TextView/Appearance/HighlightStyle.swift:3-20`).
- **Light/dark is in the asset catalog, not the code.** `DefaultTheme` reads named colors from `Theme.xcassets` (`TextView/Appearance/DefaultTheme.swift:4-25`). Each colorset carries an sRGB "any" value and a Display-P3 dark variant (for example `Theme.xcassets/theme_keyword.colorset/Contents.json`). The example ships four themes as separate Swift packages (`Example/Themes/Sources/`).

## What's on disk

Nothing. A grep for `FileManager`, `UIDocument` and `NSFilePresenter` across `Sources/Runestone` finds no file I/O. The only file read is `TreeSitterLanguage.Query(contentsOf:)` loading a query (`TreeSitterLanguage.swift:78-80`). The host decides what a document is. The example app reads a UTF-8 file from Documents or from `UserDefaults` and picks Markdown by `.md`/`.markdown` extension (`Example/Example/Main/MainViewController.swift:85-111`). It saves the whole string back on every `textViewDidChange` (`:204-210`). `TextViewState` can be built on a background queue from a string, a theme and a language, and it detects indentation and line endings on the way in (`TextView/Core/TextViewState.swift:27-70`).

## Agent reach

A framework's agent reach is whatever the host exposes. The relevant entry points are:

- **Whole-text replace.** `textView.text = …` (`TextView/Core/TextView.swift:29-40`) and `setState(_:addUndoAction:)` (`:910-916`). Both go through the `string` setter, which re-parses everything, rebuilds the line tree and resets folding (`TextView/Core/TextInputView.swift:763-788`).
- **Ranged replace.** `replace(_ range: NSRange, withText:)` (`TextView.swift:976-982`) reaches the private `replaceText(in:with:…)` (`TextInputView.swift:1732-1787`). That path asks the delegate `shouldChangeTextIn`, registers an undo step, applies an incremental Tree-sitter edit (`:1761`) and redisplays only the edited lines.
- **Batch replace.** `replaceText(in: BatchReplaceSet)` (`TextView.swift:986-988`) is built for find-and-replace, but it computes a new full string and calls `setStringWithUndoAction` (`TextInputView.swift:1573-1590`, `:1610-1640`). It gets one undo step and a full re-parse.
- **Undo grouping is timed.** `TimedUndoManager` closes a group after one second (`TextView/Core/TimedUndoManager.swift:5`, `:51-52`), so a burst of programmatic edits within a second undoes as one step unless the host ends the group.
- **Structure queries.** `syntaxNode(at:)` (`TextView.swift:1011`), `textLocation(at:)`/`location(at:)` for row and column (`:922-944`), and regex `search(for:)` (`:1095-1126`).
- **Apple Writing Tools, with protected ranges.** `writingToolsExcludedRangesProvider: (String) -> [NSRange]` marks spans the system AI must not change. A replacement spanning a protected range is rejected unless an unchanged prefix or suffix proves the protected text survives (`TextView.swift:235-246`; logic in `TextView/WritingTools/WritingToolsExclusions.swift`). `isWritingToolsActive` warns that text may be provisional until `textViewWritingToolsDidEnd` (`TextView.swift:254-257`). This is the only AI-facing surface in the framework, and it is Apple's on-device model, not an external agent.

*Inference:* an out-of-process agent reaches a Runestone document only through the host's own file handling. On iOS that means the app reloading a file the agent changed, and Runestone gives the app no file-watching help. For small agent edits, a host should diff and apply ranged `replace` calls rather than setting `text`, to keep undo, folds and incremental parsing intact.

## What's clever or unique

1. **One mechanism for four features.** Highlighting, embedded languages, folding and Markdown sections are each a Tree-sitter query over the same incrementally maintained tree. A format gets better support by adding a `.scm` file, not code.
2. **Language composition by name.** The injection mapper plus the provider means the host decides which languages exist at runtime. A Markdown document can highlight a fenced `yaml` block if, and only if, the host can hand over a YAML grammar.
3. **Themes that degrade gracefully.** Open highlight names with longest-prefix fallback mean a theme written for JavaScript still colors a TOML file's `string` and `comment`. Unknown names fall through to the default text style rather than failing.
4. **Performance is measured and written down.** `Example/LargeFilePerformance.md` records paired timings on a 25 MiB document. Character insertion in wrapped text dropped from about 507 ms to 11.5 ms, and the file names the remaining bottleneck: short-line JSON at about 160 ms, from incremental parsing and changed-range comparison.
5. **Protected ranges for AI rewriting.** Writing Tools exclusions are the closest thing in this study to Milkdown's diff review on the native side. The host declares what the model may not touch, and the editor enforces it at the edit boundary.

## Costs / limits

- **A source view, not a document view.** There is no rendered Markdown, no properties panel and no form. Runestone shows source text in a monospaced-by-default editor, styled by token. A teacher still sees brackets and quotes.
- **No round-trip problem, because no model.** It never re-serializes, so bytes are preserved exactly. That only holds because it never interprets the text beyond painting it.
- **Grammar logistics are on the host.** Each language means vendoring generated C parsers and queries, and `AddingATreeSitterLanguage.md` warns that the `TreeSitterLanguages` repo layout "is likely to change". The example pins it to a commit on a non-main branch (`Example/Languages/Package.swift`; `Example/Languages/README.md`).
- **UIKit only.** It is a `UIScrollView`-based `TextView`. There is no macOS AppKit target, no SwiftUI wrapper in the framework, and nothing that runs in a web view.
- **Single-writer.** No collaboration, CRDT or change feed beyond `textViewDidChange`. Whole-text and batch replacements re-parse everything and reset folds.

## Relevance to flave

- **Mobile is out of scope today, and Runestone shows what "in scope" would cost.** The master spec lists mobile authoring as a non-goal (`ai-labs/flave-ai/context-v/specs/Master-Flave-An-Agent-Native-Document-Format-and-Publisher.md:2963`). The sync exploration calls phone editing "a different product" (`context-v/explorations/Flave-Sync-The-Product-Is-in-the-Sync-Layer.md:196-197`). If that changes, *inference:* a native source pane would be Runestone plus Markdown, YAML, CSS and JSON grammars, the same set flave's Phase 2 plan gives CodeMirror (`context-v/plans/Phase-2-The-Workspace-And-The-Files-Surface.md:121-130`). The rendered view would still need its own native or web renderer, because Runestone has none.
- **Same stance as flave's source pane.** flave keeps source canonical and the rendered pane a projection. Runestone is that stance taken all the way: no rendered pane at all. Its byte-exact edits fit D-28 ("agents write files", `Master-Flave…md:2930`). Nothing in the editor ever rewrites what an agent wrote.
- **Borrow the theme fallback rule.** flave's syntax colors in the source pane could key on dotted names with longest-prefix fallback. A `theme.css` would then declare `--syntax-string` and `--syntax-function` once and cover every language mode. *Inference:* this maps onto CSS custom properties with a fallback chain (`var(--syntax-function-builtin, var(--syntax-function))`).
- **Borrow protected ranges for agent edits.** `writingToolsExcludedRangesProvider` is a small, clear contract: a function from text to ranges an AI may not change, enforced at the edit boundary. It suits LFM directives, frontmatter ids and citation hex codes in flave's chat-driven edits.
- **Tree-sitter vs. Lezer.** CodeMirror 6 uses Lezer grammars, not Tree-sitter. A flave that ever shipped both a web and a native source pane would carry two grammar ecosystems for the same formats. That is worth knowing before committing to a native client.

## Relevance to the Notebooks for Every Plain-Text Format spec

The spec (`content/specs/Notebooks-for-Every-Plain-Text-Format.md` at the anchor root) asks for every plain-text format to be a first-class note, with per-format adapters that **Parse, Locate, Patch, Describe**.

- **Grammar-per-language is the "source view" half of an adapter.** Requirement 2 keeps "a source view … one keystroke away". Runestone shows that one editor plus one grammar and query set per format covers Markdown, YAML, TOML, Lua and JSON. Tree-sitter grammars exist for all of these. *Inference:* recfiles and AsciiDoc would need grammars checked for existence and quality before relying on this, since the example pins only JavaScript and Markdown and the test target vendors HTML, JavaScript, JSON, Python and YAML (`Sources/TestTreeSitterLanguages/`).
- **Tree-sitter's tree is the right shape for Locate, and Runestone shows the edit side.** Every node has exact byte and row/column ranges (`TreeSitter/TreeSitterNode.swift`). A ranged `replace` applies an incremental edit and leaves the rest byte-for-byte unchanged (`TextInputView.swift:1732-1787`). That is the spec's Patch requirement (3) at the editor layer. *Inference:* a YAML or TOML adapter could locate a field's value node with a query, then patch only that span. That keeps comments and key order without a round-tripping YAML library, which goes straight at open question 3.
- **Injections answer part of open question 2.** A Markdown note with an embedded YAML or Lua block, or a recfile field holding Markdown prose, is a language injection. The host resolves it by name, and it is highlighted and folded inside the parent. Runestone does this for display only. Rendering an embedded block as a form is beyond it.
- **The theme model fits the spec's two tiers, with a gap.** "Common styles" map well to a Runestone-style `Theme`: one function from highlight name to style, shared across every format, with longest-prefix fallback. "Brand styles" need more than syntax tokens. Runestone themes style *tokens in source*, not designed views, so the spec's templated "views as an app" (requirement 9) needs a separate renderer that reads the same `DESIGN.md` tokens.
- **Folding as a query generalizes.** `@fold` and `@fold.heading` give collapsible sections per format from a query file. A notebook could give YAML mappings, Lua tables and recfile records foldable outlines the same way.

## Read next

- `Sources/Runestone/TextView/SyntaxHighlighting/TreeSitter/TreeSitterLanguage.swift` and `TreeSitterLanguageProvider.swift`: the whole public language contract
- `Sources/Runestone/TextView/SyntaxHighlighting/Internal/TreeSitter/TreeSitterLanguageLayer.swift`: incremental edits, injections, layer reuse
- `Sources/Runestone/TextView/Appearance/Theme.swift`, `HighlightStyle.swift`, and `Documentation.docc/CreatingATheme.md`
- `Sources/Runestone/TextView/SyntaxHighlighting/Internal/TreeSitter/TreeSitterFoldingSnapshot.swift`: Markdown sections from heading levels
- `Sources/Runestone/TextView/Core/TextInputView.swift:1560-1830`: every edit path and how undo is registered
- `Example/LargeFilePerformance.md`: measured costs

## Related

- [[Profile__Milkdown]]: the opposite framework, where the tree is the truth and the text is serialized from it
- [[Profile__MarkText]], [[Profile__Zettlr]], [[Profile__VNote]]: desktop Markdown editors, for comparison with a mobile source-only engine
- [[Profile__SilverBullet]]: Markdown files on a server, edited in a CodeMirror source view in the browser
- [[Profile__Pluto]] and [[Profile__Livebook]]: notebooks whose file is plain source, the format side of the same "text is the truth" stance
