# Parser architecture

Working draft, 2026-10-30. This page describes parser shape, not syntax compatibility. The [Carve grammar and corpus](https://github.com/markup-carve/carve) remain the shared contract.

## Current Carve engines

| Engine | Current parser model | Proposed work |
| --- | --- | --- |
| [carve-js](https://github.com/markup-carve/carve-js/blob/main/src/parse.ts) | Line-oriented block lexer and recursive block parser, followed by inline scanning and an owned AST. | [Cursor prototype](https://github.com/markup-carve/carve-js/pull/3536) explores explicit block ownership. It is not the default parser. |
| [carve-rs](https://github.com/markup-carve/carve-rs/blob/main/src/parse.rs) | Line-oriented block and inline parser that builds the public owned AST. | [Event-route draft PR](https://github.com/markup-carve/carve-rs/pull/3490) admits the corpus but still falls back to the established parser in some public paths. |
| [carve-php](https://github.com/markup-carve/carve-php/blob/main/src/Parser/BlockParser.php) | Stateful block parser with nested block parsing, inline parsing, and a document tree. | No equivalent replacement is proposed here. Its extension and position contracts would need their own design. |

The spec repository defines behavior; it is not a runtime parser. The three engines share the grammar and tests, not parser source code.

## Why consider a switch?

A single owner for each line and container boundary could remove repeated source slicing, reparsing, and reconciliation. It may also make nested lists, quotes, definitions, and footnotes easier to reason about. The Rust event route currently takes about 0.54 to 0.62 times the established route's CPU on three authored AST inputs, or roughly 1.6 to 1.9 times the throughput. Those measurements include fallback paths. They demonstrate an opportunity, not a finished replacement: a forced sole-parser trial still fails deep nesting and some public API cases. [Rust draft PR and method](https://github.com/markup-carve/carve-rs/pull/3490).

## Draft single-parser model

1. Normalize input once while retaining offsets into the original source.
2. Scan lines into events carrying source spans and container decisions.
3. Maintain explicit container frames so each input span has one block owner. Use bounded worklists for deep nesting.
4. Parse inline content only after its block owner and span are settled.
5. Emit the public AST through one path; run reference resolution, extensions, diagnostics, and rendering from that result.

A final switch would remove admission gates and fallback to the old parser. Before that, the candidate must match public AST, HTML, positions, diagnostics, options, and extension behavior across the corpus and focused API tests. Deep nesting and parse-cap boundaries are explicit gates. Benchmark the sole parser on the same source and workload as the established route; the current fallback-route numbers cannot prove the final speedup.

## Libraries in the benchmark set

The [published performance snapshot](https://github.com/markup-carve/carve/blob/main/docs/performance.md) compares parse-to-HTML throughput on a shared input. The Rust PR instead measures public AST construction. The figures below are the older 2026-06-22 snapshot, in MB/s, and should not be read as current AST ratios.

| Runtime | Library | Parser model | Snapshot MB/s |
| --- | --- | --- | ---: |
| Rust | carve-rs | Owned AST | 24.3 |
| Rust | [jotdown](https://github.com/hellux/jotdown) | Pull events; AST optional downstream | 55.7 |
| Rust | [comrak](https://github.com/kivikakk/comrak) | Arena-backed AST | 58.7 |
| Rust | [pulldown-cmark](https://github.com/pulldown-cmark/pulldown-cmark) | Pull events; direct HTML rendering available | 181.4 |
| JS | carve-js | Owned AST | 4.5 |
| JS | [djot.js](https://github.com/jgm/djot.js) | Low-level event stream; AST API also available | 9.1 |
| JS | [markdown-it](https://github.com/markdown-it/markdown-it) | Block and inline token stream, then renderer | 19.6 |
| PHP | carve-php | Document tree | 1.08 |
| PHP | [djot-php](https://github.com/php-collective/djot-php) | AST-oriented parser | 1.48 |
| PHP | [league/commonmark](https://commonmark.thephpleague.com/2.x/customization/environment/) | Extensible block/inline parsers and AST | 0.68 |

## Direction after the JS and Rust drafts

Keep explicit block ownership, source spans, and one AST emission path as the design target. The JS cursor draft and Rust event draft both show that removing repeated ownership work can reduce CPU on admitted documents. Neither establishes that a full public parser can be replaced today. The Rust forced-switch trial still has parity failures, and its measured fast route retains fallback behavior. 

The peer models support this direction without prescribing one implementation. Jotdown and pulldown-cmark optimize an event-to-HTML path; Comrak builds an arena-backed AST and remains competitive in the older snapshot. Carve needs its public tree, positions, diagnostics, and extension hooks. A useful next prototype is therefore a pull-style scanner with one owner for blocks and containers. It should build the public tree directly, with no second parser behind an admission gate. An event iterator could be exposed separately for render-only callers once its behavior is defined. Keep the current parser as production until this candidate passes parity and same-workload CPU checks.

Pull events avoid building a tree when the caller only needs HTML. Carve's public AST, source positions, extensions, and diagnostics impose different work. The architectural lesson is to avoid extra passes and ownership handoffs inside Carve, while keeping those public contracts. Peer throughput alone does not justify dropping the AST or claiming semantic equivalence.
