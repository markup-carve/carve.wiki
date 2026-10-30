# Parser architecture

Snapshot reviewed 2026-10-30. Parser shape is separate from syntax compatibility. The [Carve grammar and corpus](https://github.com/markup-carve/carve) define the shared behavior.

## Current Carve engines

| Engine | Production parser model | Current experiment |
| --- | --- | --- |
| [carve-js](https://github.com/markup-carve/carve-js/tree/main/src/parse) | Line-oriented block lexer and recursive block parser, then inline scanning and an owned AST. | [PR #3536](https://github.com/markup-carve/carve-js/pull/3536) adds an opt-in cursor prototype. Production `parse()` still uses the established parser. |
| [carve-rs](https://github.com/markup-carve/carve-rs/blob/main/src/parse.rs) | The default build tries an event route first and uses the established line reader when that route declines. Both produce the public owned AST. | [PR #3490](https://github.com/markup-carve/carve-rs/pull/3490) extends event-route coverage. It does not remove the fallback. |
| [carve-php](https://github.com/markup-carve/carve-php/blob/main/src/Parser/BlockParser.php) | Stateful block parser with nested block parsing, inline parsing, and a document tree. | No equivalent replacement is proposed here. Extension and position contracts need their own design. |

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

Pull events avoid a tree when the caller only needs HTML. Comrak's result shows that an AST can also be competitive. The direction for Carve is one owner for block structure and fewer internal passes while preserving the public tree. Peer throughput alone does not justify dropping that tree or claiming semantic equivalence.
