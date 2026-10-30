# Parser architecture

Snapshot reviewed 2026-10-30. Parser shape is separate from syntax compatibility. The [Carve grammar and corpus](https://github.com/markup-carve/carve) define the shared behavior.

## Current Carve engines

| Engine | Production parser model | Current experiment |
| --- | --- | --- |
| [carve-js](https://github.com/markup-carve/carve-js/tree/main/src/parse) | Line-oriented block lexer and recursive block parser, then inline scanning and an owned AST. | [PR #3536](https://github.com/markup-carve/carve-js/pull/3536) adds an opt-in cursor prototype. Production `parse()` still uses the established parser. |
| [carve-rs](https://github.com/markup-carve/carve-rs/blob/main/src/parse.rs) | The default build tries an event route first and uses the established line reader when that route declines. Both produce the public owned AST. | [PR #3490](https://github.com/markup-carve/carve-rs/pull/3490) extends event-route coverage. It does not remove the fallback. |
| [carve-php](https://github.com/markup-carve/carve-php/blob/main/src/Parser/BlockParser.php) | Stateful block parser with nested block parsing, inline parsing, and a document tree. | No replacement is proposed for the current major version. See the long-term goal below. |

The spec repository is not a runtime parser. The engines share grammar and tests, not parser source code.

## Why consider a full switch?

Explicit ownership of each line and container boundary may reduce source slicing, repeated parsing, and reconciliation. It can also make nesting rules easier to inspect. The Rust event route takes 0.54 to 0.62 times the CPU of the established reader on three authored public AST inputs. That is an event-enabled versus event-disabled comparison, **not an additional gain available by switching the current default**, which already tries the event route. PR #3490 measured little change against the preceding event binary. A forced sole-parser trial failed one deep list and quote test when last tried; broader fallback removal also failed other tests before a later footnote adjustment. The trial was removed. [Rust measurements and scope](https://github.com/markup-carve/carve-rs/pull/3490).

The [JS cursor draft](https://github.com/markup-carve/carve-js/pull/3536) shows gains on admitted inputs, but 422 corpus files decline and a fixed 60,000-case seed has 128 wrong admissions. Its four measured AST-backed HTML CPU ratios span 0.69 to 0.85; two middle-half ranges cross 1.0. These drafts support more work on ownership, not a default switch today.

## Draft single-parser model

1. Normalize input once and retain offsets into the original source.
2. Use a pull-style line scanner that yields source spans and ownership decisions.
3. Keep explicit container frames so each span has one block owner. Use bounded worklists for deep nesting.
4. Parse inline content after its block span is settled.
5. Build the public AST through one path, then apply reference resolution, extensions, diagnostics, and rendering under the existing contracts.

A pull-style scanner is an internal mechanism here. The Rust draft is not a public pull iterator. Carve still needs its public AST, positions, diagnostics, options, and extension hooks. A render-only event API could be considered separately. The full switch requires parity across the corpus and public API, including deep nesting and parse-cap boundaries, followed by a same-workload CPU comparison of the sole parser against the current default. Until then, retain the fallback.

## Long-term goal: one parsing core per engine

If a future major version does not promise backward-compatible parser APIs, use events as the common parsing boundary. An HTML consumer can render from those events where whole-document state permits; an AST consumer builds a tree when requested. Both share block ownership, inline rules, and source spans. This is one parsing core with two outputs. Carve syntax and documented features remain in scope even if AST shapes, callback timing, or position APIs change. Footnotes, cross-references, and extensions may need buffering, a prepass, or new hook contracts. Those costs must be included in performance measurements.

| Engine | Long-term design | First useful prototype |
| --- | --- | --- |
| Rust | Replace the event-route admission gate and established-reader fallback with one pull core. Unify the existing borrowed HTML layout path and the AST consumer around it. | On admitted authored files, compare exact HTML and CPU for an event consumer against today's layout-first HTML default. Measure where layout still falls back to the AST, then close sole-parser parity gaps. |
| JS | Turn the cursor prototype into one ownership engine and event stream. Offer direct HTML and optional AST consumers after the cursor is correct on the corpus and fixed 60,000-case owner seed. | Add a direct-HTML consumer for admitted files; compare output and CPU with production `renderHtml(parse())`. Wrong admissions and declines remain switch blockers. |
| PHP | Explore the same event and consumer boundary, but measure parse, tree construction, and rendering costs before committing to a rewrite. | Profile the current route, then test direct HTML on a small exact subset. Keep the tree route until a larger gain and feature parity are demonstrated. |

This architecture is a target, not a result of the existing PRs. The Rust draft uses internal events and returns the public AST; it exposes no public pull iterator. A focused direct-HTML trial can test whether unifying the event and layout paths helps on chosen workloads; it cannot prove full feature coverage. Separate AST and HTML benchmarks against each engine's current default should decide whether the larger migration is worthwhile.

## Libraries in the benchmark set

The pinned [2026-10-21 development-main comparison](https://github.com/markup-carve/carve-bench/blob/main/reports/dev-main-core.md) measures parse-to-HTML throughput on equivalent content in each syntax. It uses a different workload from the older June snapshot and predates the current Rust default event route. These figures are **not** public AST ratios or a current-head ranking. Within this snapshot, Rust Carve exceeds jotdown and Comrak, while pulldown-cmark remains faster; JS Carve exceeds both listed JS peers.

| Runtime | Library | Parser model | MB/s |
| --- | --- | --- | ---: |
| Rust | carve-rs | Owned AST | 66.45 |
| Rust | [jotdown](https://github.com/hellux/jotdown) | Pull events; AST optional downstream | 24.27 |
| Rust | [comrak](https://github.com/kivikakk/comrak) | Arena-backed AST | 19.03 |
| Rust | [pulldown-cmark](https://github.com/pulldown-cmark/pulldown-cmark) | Pull events; direct HTML rendering available | 84.63 |
| JS | carve-js | Owned AST | 7.49 |
| JS | [djot.js](https://github.com/jgm/djot.js) | Low-level event stream; AST API also available | 3.34 |
| JS | [markdown-it](https://markdown-it.github.io/markdown-it/documents/Architecture.html) | Block and inline token stream, then renderer | 4.26 |
| PHP | carve-php | Document tree | 12.47 |
| PHP | [djot-php](https://github.com/php-collective/djot-php) | HTML-oriented route with fallback | 15.85 |
| PHP | [league/commonmark (GFM)](https://commonmark.thephpleague.com/2.x/customization/environment/) | Extensible block/inline parsers and AST | 0.99 |

Pull events avoid a tree when the caller only needs HTML. Comrak's result shows that an AST can also be competitive. For the current major version, the direction is one owner for block structure and fewer internal passes while preserving the public tree. The long-term model above allows an optional tree. Peer throughput alone does not justify dropping that tree or claiming semantic equivalence.
