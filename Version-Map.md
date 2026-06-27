# Carve — Version Map

Canonical version + release-status table for every taggable repo in the `markup-carve` org.

## Versioning policy

- **Every repo is versioned independently** with [SemVer](https://semver.org/). A bug fix on one repo ships as a patch (`x.y.Z`) on **that repo only** — no org-wide bump required. Example: `intellij-carve` is already at `0.1.1` while the core engines are still pre-tag.
- **The core four move in lockstep** for *minor/major* only: the spec (`carve`) and the three engines (`carve-js`, `carve-rs`, `carve-php`) share a normative `grammar.ebnf` + corpus snapshot. When that snapshot version changes (e.g. `0.1 → 0.2`), all four tag the new minor together. Patches within a minor are still per-repo.
- **Satellites** (bindings, editors, integrations) track the core feature set but version on their own cadence — they may patch or add features between core minors.
- **Pre-1.0:** breaking changes may land in a minor (`0.x`) per SemVer's 0.x clause. 1.0 is targeted once the spec is declared stable (see carve#65).

Legend — Published: ✅ live on registry · ⬚ unpublished · 🔒 registry-name blocked.

## Core (lockstep on the normative snapshot)

| Repo | Package / Registry | Lang | Current | Target 0.1 | Pub | Notes |
|---|---|---|---|---|---|---|
| `carve` | — (spec + docs; normative grammar+corpus) | EBNF/MD | `0.0.0` | **`0.1.0`** | ⬚ | the `v0.1` tag IS the normative snapshot (carve#65 P0). bump `package.json` off `0.0.0`. |
| `carve-js` | npm `@markup-carve/carve` | TS | `0.1.0` | `0.1.0` | ⬚ | oracle. publishConfig ready; just tag + `npm publish`. |
| `carve-rs` | crates.io `carve` | Rust | `0.1.0` | `0.1.0` | ⬚ | crate name appears free; `cargo publish`. |
| `carve-php` | Packagist `markup-carve/carve-php` | PHP | git-tag | `0.1.0` | ⬚ | composer.json has no `version` (tag-driven). tag `v0.1.0` + register on Packagist. |

## Bindings (track core feature set, own cadence)

| Repo | Package / Registry | Lang | Current | Target 0.1 | Pub | Notes |
|---|---|---|---|---|---|---|
| `carve-py` | PyPI (name TBD) | PyO3 | `0.1.0` | `0.1.0` | 🔒 | `carve` taken on PyPI → rename (e.g. `markup-carve` / `carve-lang`) before publish. |
| `carve-rb` | RubyGems (name TBD) | magnus | `0.1.0` | `0.1.0` | 🔒 | `carve` squatted on RubyGems → rename before publish. |
| `carve-go` | `pkg.go.dev/.../carve-go` | Go | git-tag | `0.1.0` | ⬚ | tag `v0.1.0`; Go proxy auto-indexes. embeds carve-rs wasm. |
| `carve-wasm` | npm `@markup-carve/carve-wasm` | Rust→wasm | `0.1.0` | `0.1.0` | ⬚ | needs a `wasm-pack build` + publish workflow; README is a stub. |

## Libraries

| Repo | Package / Registry | Lang | Current | Target 0.1 | Pub | Notes |
|---|---|---|---|---|---|---|
| `carve-components` | npm `carve-components` | React/Vue | `0.1.0` | `0.1.0` | ⬚ | `file:` dep + LICENSE fix in flight. consider `@markup-carve/` scope. |
| `carve-grammars` | npm `carve-grammars` | Prism/hljs/tiptap | `0.3.0`→`0.1.0` | `0.1.0` | ⬚ | reset 0.3→0.1 in flight (PR #14); never published. |
| `carve-lsp` | npm `@markup-carve/carve-lsp`(?) | TS | `0.1.0` | `0.1.0` | ⬚ | language server. |

## Editors

| Repo | Marketplace | Current | Target 0.1 | Pub | Notes |
|---|---|---|---|---|---|
| `intellij-carve` | JetBrains | **`0.1.1`** | (own cadence) | ✅ | **published 0.1.0 + 0.1.1** — the per-repo-patch precedent. |
| `vscode-carve` | VS Code Marketplace | `0.1.0` | `0.1.0` | ⬚ | manifest 0.1.0; no VSIX published yet. |
| `tree-sitter-carve` | npm/crates | `0.1.0` | `0.1.0` | ⬚ | grammar root for helix/zed/vim-treesitter. |
| `zed-carve` | Zed extensions | `0.1.0` | `0.1.0` | ⬚ | |
| `helix-carve` | (config repo) | git-tag | `0.1.0` | ⬚ | `languages.toml` only. |
| `vim-carve` | (git plugin) | git-tag | `0.1.0` | ⬚ | tag-installed (vim-plug etc.). |
| `emacs-carve` | MELPA(?) | git-tag | `0.1.0` | ⬚ | |
| `sublime-carve` | Package Control | git-tag | `0.1.0` | ⬚ | |

## Integrations

| Repo | Package / Registry | Current | Target 0.1 | Pub | Notes |
|---|---|---|---|---|---|
| `vite-plugin-carve` | npm | `0.1.0` | `0.1.0` | ⬚ | |
| `astro-carve` | npm | `0.1.0` | `0.1.0` | ⬚ | |
| `eleventy-carve` | npm | `0.1.0` | `0.1.0` | ⬚ | vendors carve-js. |
| `carve-wysiwyg` | npm | `0.1.0` | `0.1.0` | ⬚ | Tiptap editor; CI/Pages fix in flight. |
| `hugo-carve` | `pkg.go.dev` | git-tag | `0.1.0` | ⬚ | wraps carve-go. |
| `mkdocs-carve` | PyPI | (pyproject) | `0.1.0` | ⬚ | wraps carve-py (floating `git+main`). |
| `symfony-carve` | Packagist | git-tag | `0.1.0` | ⬚ | wraps carve-php. |
| `shopware-carve` | Packagist | `0.1.0` | `0.1.0` | ⬚ | |
| `wp-carve` | (WP plugin) | header | `0.1.0` | ⬚ | version in plugin header. |
| `jekyll-carve` | RubyGems | gemspec | `0.1.0` | ⬚ | |

## Not tagged / released

`awesome-carve` (curated link list), `symfony-carve-demo` (demo app), `.github` (org meta), `carve-bench` (internal benchmarks).

---
*Generated 2026-06-27. Update the Current column as repos tag/publish; the policy above means a repo's Current can advance (patches) without touching the others.*
