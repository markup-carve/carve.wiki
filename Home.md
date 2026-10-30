# Version Map

Canonical version + release-status table for every taggable repo in the `markup-carve` org.

For parser implementations and the proposed single-parser model, see [Parser Architecture](Parser-Architecture).

For the dependency side - who pins whom, and whether that pin is a release - see [Dependency Map](Dependency-Map), which is generated from the manifests by `node tools/dependency-map.mjs` in the `carve` repo. This page stays hand-written: the narrative, the release gotchas and the why are the part no generator should own.

## Versioning policy

- **Every repo is versioned independently** with [SemVer](https://semver.org/). A bug fix on one repo ships as a patch (`x.y.Z`) on **that repo only** - no org-wide bump required. The 2026-08-10 coordinated release, for example, is spec `0.1.2`, JS `0.1.3`, Rust `0.1.2`, and PHP `0.1.4`.
- **The core four move in lockstep** for *minor/major* only: the spec (`carve`) and the three engines (`carve-js`, `carve-rs`, `carve-php`) share a normative `grammar.ebnf` + corpus snapshot. When that snapshot version changes (e.g. `0.1 -> 0.2`), all four tag the new minor together. Patches within a minor are still per-repo.
- **Satellites** (bindings, editors, integrations) track the core feature set but version on their own cadence - they may patch or add features between core minors.
- **Pre-1.0:** breaking changes may land in a minor (`0.x`) per SemVer's 0.x clause. 1.0 is targeted once the spec is declared stable (see carve#65).

### Git tag naming

**Bare SemVer tags are preferred** (`0.1.4`). Use a `v` prefix only when the release system used by that repository requires it; an existing `v`-tag history alone is not a reason to introduce the prefix in a new repository. Pass the manifest/changelog version as a bare SemVer value (`0.1.4`); when a release system requires a prefixed Git tag, pass that tag separately (`--tag v0.1.4`) to `scripts/pre-tag-check.sh`.

Surveyed 2026-10-23 across the 54 active, non-fork repositories that have tags:

| Convention | Count | Repositories |
|---|---:|---|
| Bare SemVer (`0.1.4`) | **41** | `carve`, `carve-js`, `carve-rs`, `carve-php`, `tree-sitter-carve`, `pandoc-carve`, `intellij-carve`, `homebrew-carve`, `sublime-carve`, `sublime-carve-lsp`, `emacs-carve`, `vim-carve`, `helix-carve`, `obsidian-carve`, `symfony-carve`, `laravel-carve`, `tempest-carve`, `cakephp-carve`, `shopware-carve`, `wp-carve`, `carve-php-media-embed`, `carve-php-chat`, `carve-components`, `carve-mcp`, `carve-css`, `carve-skill`, `carve-latex`, `carve-okf`, `carve-pdf`, `reveal-carve`, `rouge-carve`, `pygments-carve`, `tempest-highlight-carve`, `highlightjs-carve`, `astro-carve`, `docusaurus-carve`, `eleventy-carve`, `mkdocs-carve`, `zensical-carve`, `vite-plugin-carve`, `webpack-loader-carve` |
| v-prefixed SemVer (`v0.1.4`) | **13** | `carve-grammars`, `carve-lsp`, `vscode-carve`, `carve-rb`, `carve-py`, `carve-go`, `carve-wasm`, `carve-press`, `pdf-to-carve`, `zed-carve`, `carve-hexapdf`, `jekyll-carve`, `hugo-carve` |

For a repository with no tags yet, default to bare SemVer and make its tag-trigger workflow, release documentation, and pre-tag check agree. Use the `v` form only if its release tooling requires that form. Preparing a draft release does not authorize creating either tag.

Legend - Published: ✅ live on registry · ◑ partly (git tag + GitHub release done, registry publish pending) · ⬚ unpublished · 🔒 registry-name blocked · n/a no registry (git tag is the artifact).

## Core (lockstep on the normative snapshot)

| Repo | Package / Registry | Lang | Current | Pub | Notes |
|---|---|---|---|---|---|
| `carve` | - (spec + docs; normative grammar+corpus) | EBNF/MD | **`0.1.11`** | n/a | Settles where a continuation `+` attaches and which container owns nested lines, and adds code-block includes of a file or region plus new lint rules. The tag is the artifact. [Release](https://github.com/markup-carve/carve/releases/tag/0.1.11) |
| `carve-js` | npm `@markup-carve/carve` | TS | **`0.1.13`** | ✅ | Code-block includes, include linting and the 0.1.11 continuation, nested-list, quote and description readings. Known issue: Markdown import of quote- and list-heavy documents is slower (carve-js#3428). [Release](https://github.com/markup-carve/carve-js/releases/tag/0.1.13) |
| `carve-rs` | crates.io `carve-lang` (bin stays `carve`) | Rust | **`0.1.11`** | ✅ | BREAKING: `carve --safe` now leaves includes literal. Adds `carve fmt --align-tables`, code-block includes and include-following lint. [Release](https://github.com/markup-carve/carve-rs/releases/tag/0.1.11) |
| `carve-php` | Packagist `markup-carve/carve-php` | PHP | **`0.1.14`** | ✅ | BREAKING: new `carve lint` output format and per-format converter namespaces. Adds aligned tables, code-block includes and include linting, with the 0.1.11 continuation and nesting fixes. [Release](https://github.com/markup-carve/carve-php/releases/tag/0.1.14) |

Spec pin: carve-js, carve-rs and carve-php all pin spec `7f080ef`, two commits behind the `0.1.11` tag.

## Bindings (track core feature set, own cadence)

| Repo | Package / Registry | Lang | Current | Pub | Notes |
|---|---|---|---|---|---|
| `carve-py` | PyPI `carve-lang` | PyO3 | **`v0.1.9`** | ✅ | Moves to carve-lang 0.1.10: CSV/TSV table fences, empty link destinations and AST contract 1.2; lone surrogates become U+FFFD. Query PyPI as `carve-lang`, not `carve-py`. [Release](https://github.com/markup-carve/carve-py/releases/tag/v0.1.9) |
| `carve-rb` | RubyGems `carve-lang` | magnus | **`v0.1.11`** | ✅ | Adds `Carve.lint`, which can follow includes under a `root:`. [Release](https://github.com/markup-carve/carve-rb/releases/tag/v0.1.11) |
| `carve-go` | `pkg.go.dev/github.com/markup-carve/carve-go` | Go | **`v0.1.7`** | ✅ | Moves to carve-rs 0.1.10: CSV/TSV table fences, angle autolinks, empty destinations and AST contract 1.2. [Release](https://github.com/markup-carve/carve-go/releases/tag/v0.1.7) |
| `carve-wasm` | npm `@markup-carve/carve-wasm` | Rust→wasm | **`v0.1.8`** | ✅ | Moves to carve-rs 0.1.10. BREAKING: AST contract 1.2 and empty destinations render as links and images. [Release](https://github.com/markup-carve/carve-wasm/releases/tag/v0.1.8) |

## Libraries

| Repo | Package / Registry | Lang | Current | Pub | Notes |
|---|---|---|---|---|---|
| `carve-grammars` | npm `@markup-carve/carve-grammars` | Prism/hljs/TextMate/Tiptap | **`v0.1.17`** | ✅ | Moves to Carve 0.1.10 and carve-js 0.1.12, fixes fence highlighting in nested containers. BREAKING: Tiptap export rejects content Carve cannot write. [Release](https://github.com/markup-carve/carve-grammars/releases/tag/v0.1.17) |
| `carve-components` | npm `@markup-carve/carve-components` | React/Vue | **`0.1.3`** | ✅ | Bundles carve-js 0.1.13; re-check rendered-output snapshots. [Release](https://github.com/markup-carve/carve-components/releases/tag/0.1.3) |
| `carve-lsp` | npm `@markup-carve/carve-lsp` | TS | **`v0.1.14`** | ✅ | Moves to carve-js 0.1.13: lint findings from included files, region includes, CSV/TSV table conversion and quick fixes for the new lint rules. [Release](https://github.com/markup-carve/carve-lsp/releases/tag/v0.1.14) |
| `carve-mcp` | npm `@markup-carve/carve-mcp` | TS/Rust | **`0.1.10`** | ✅ | Both servers run carve-js 0.1.13 and carve-lang 0.1.11; `carve_format` aligns tables and `carve_lint` lints included content. [Release](https://github.com/markup-carve/carve-mcp/releases/tag/0.1.10) |
| `carve-php-media-embed` | Packagist `markup-carve/carve-php-media-embed` | PHP | **`0.1.6`** | ✅ | Adds `MediaEmbedLinter` for media directives that render no embed; requires carve-php `^0.1.14`. [Release](https://github.com/markup-carve/carve-php-media-embed/releases/tag/0.1.6) |
| `carve-hexapdf` | RubyGems `carve-hexapdf` | Ruby | **`v0.1.4`** | ✅ | Table continuation rows join with one space, and substitutions render on older carve-lang releases. [Release](https://github.com/markup-carve/carve-hexapdf/releases/tag/v0.1.4) |
| `rouge-carve` | RubyGems `rouge-carve` | Ruby | **`0.1.4`** | ✅ | Continuation markers, quote markers and definition lists highlight as the engine reads them; CSV/TSV fences are colored. [Release](https://github.com/markup-carve/rouge-carve/releases/tag/0.1.4) |
| `pygments-carve` | PyPI `pygments-carve` | Python | **`0.1.2`** | ✅ | Follows the spec 0.1.11 continuation-marker and definition-list rulings; CSV/TSV fences are colored. [Release](https://github.com/markup-carve/pygments-carve/releases/tag/0.1.2) |
| `tempest-highlight-carve` | Packagist `markup-carve/tempest-highlight-carve` | PHP | **`0.1.2`** | ✅ | Carve language for tempest/highlight. Continuation and stacked quote markers follow the engine, fence bodies stay code, and CSV/TSV fences are colored. [Release](https://github.com/markup-carve/tempest-highlight-carve/releases/tag/0.1.2) |
| `highlightjs-carve` | npm `highlightjs-carve` | JS | **`0.1.3`** | ✅ | Unclosed delimiters highlight in linear time (0.1.2 could hang a page), and the definition comes from carve-grammars 0.1.16. [Release](https://github.com/markup-carve/highlightjs-carve/releases/tag/0.1.3) |
| `carve-css` | npm `@markup-carve/carve-css` | CSS | **`0.1.8`** | ✅ | Adds the opt-in `{.scroll}` recipe that caps long code blocks at 25 lines. [Release](https://github.com/markup-carve/carve-css/releases/tag/0.1.8) |
| `reveal-carve` | npm `@markup-carve/reveal-carve` | CSS/JS | **`0.1.2`** | ✅ | Adds `reveal-carve import` for reveal.js Markdown decks and include regions; requires carve-js 0.1.13. [Release](https://github.com/markup-carve/reveal-carve/releases/tag/0.1.2) |
| `carve-latex` | npm `@markup-carve/carve-latex` | TS | **`0.1.3`** | ✅ | CSV/TSV fences print highlighted and table heads get one rule. BREAKING: custom templates must define `carvevalue` and `carveseparator`. [Release](https://github.com/markup-carve/carve-latex/releases/tag/0.1.3) |
| `carve-pdf` | Homebrew `crv2pdf` (tap `markup-carve/carve`) | Shell | **`0.1.4`** | ✅ | Closes three security gaps in printing (image root, Chrome sandbox, path leaks). BREAKING: remote images need `--allow-remote` and unknown options are refused. [Release](https://github.com/markup-carve/carve-pdf/releases/tag/0.1.4) |
| `pandoc-carve` | npm `@markup-carve/pandoc-carve` | TS | **`0.1.10`** | ✅ | Runs on carve-js 0.1.13, keeps empty-destination links, and adds `wrapperMarker` for Pandoc's `wrapper="1"` Divs. [Release](https://github.com/markup-carve/pandoc-carve/releases/tag/0.1.10) |
| `pdf-to-carve` | PyPI `pdf-to-carve` | Python | **`v0.1.6`** | ✅ | Maintenance release with no change to conversion behavior. [Release](https://github.com/markup-carve/pdf-to-carve/releases/tag/v0.1.6) |
| `carve-okf` | npm `@markup-carve/carve-okf` | TS | **`0.1.0`** | ✅ | First release: exports a directory of Carve documents to an Open Knowledge Format bundle, imports one back, and validates it. Needs Node.js 20+. [Release](https://github.com/markup-carve/carve-okf/releases/tag/0.1.0) |
| `carve-skill` | (Claude Code skill; install from repo) | Markdown | **`0.1.6`** | n/a | Teaches Carve 0.1.11 as carve-js 0.1.13 renders it: code includes, the continuation-marker rule and the new lint rules. The tag is the artifact. [Release](https://github.com/markup-carve/carve-skill/releases/tag/0.1.6) |

## Editors

| Repo | Marketplace | Current | Pub | Notes |
|---|---|---|---|---|
| `intellij-carve` | JetBrains | **`0.1.13`** | ◑ | Bundles carve-lsp 0.1.12 and carve-grammars 0.1.16. The Marketplace API (plugin id 32204) still lists 0.1.11 as newest, so 0.1.12 and 0.1.13 are not visible there. [Release](https://github.com/markup-carve/intellij-carve/releases/tag/0.1.13) |
| `vscode-carve` | VS Code Marketplace + Open VSX | **`v0.1.12`** | ✅ | Previews refresh when an included file changes; bundles carve-js 0.1.12, carve-lsp 0.1.13 and carve-grammars 0.1.17. Both listings serve 0.1.12. [Release](https://github.com/markup-carve/vscode-carve/releases/tag/v0.1.12) |
| `tree-sitter-carve` | npm + crates.io + PyPI | **`0.1.10`** | ✅ | Follows the Carve 0.1.10 corpus: empty destinations, CSV/TSV fences as `table` nodes, and lone-CR recovery. Live on all three registries. [Release](https://github.com/markup-carve/tree-sitter-carve/releases/tag/0.1.10) |
| `zed-carve` | Zed extensions | **`v0.1.6`** | ◑ | Follows tree-sitter-carve 0.1.10 with CSV/TSV highlighting. The Zed registry still lists 0.1.3 and no update PR is open on `zed-industries/extensions`. [Release](https://github.com/markup-carve/zed-carve/releases/tag/v0.1.6) |
| `helix-carve` | (config repo) | **`0.1.7`** | n/a | Follows tree-sitter-carve 0.1.10 with reserved-attribute colors and CSV/TSV injection. The tag is the artifact. [Release](https://github.com/markup-carve/helix-carve/releases/tag/0.1.7) |
| `vim-carve` | (git plugin) | **`0.1.7`** | n/a | Highlighting follows the engine's blocks, emphasis and quotes; Neovim builds tree-sitter-carve 0.1.9. Installable by tag. [Release](https://github.com/markup-carve/vim-carve/releases/tag/0.1.7) |
| `emacs-carve` | MELPA | **`0.1.8`** | ◑ | Continuation and quote markers are painted where the engine reads them; CSV/TSV fences are colored. Not in MELPA yet. [Release](https://github.com/markup-carve/emacs-carve/releases/tag/0.1.8) |
| `sublime-carve-lsp` | Package Control `LSP-carve` | **`0.1.4`** | ✅ | Bundles carve-lsp 0.1.12; the server survives a refused capability registration. Package Control serves 0.1.4. [Release](https://github.com/markup-carve/sublime-carve-lsp/releases/tag/0.1.4) |
| `sublime-carve` | Package Control `Carve` | **`0.1.11`** | ✅ | Follows the 0.1.11 continuation-marker rule and colors CSV/TSV fences. BREAKING: needs Sublime Text 4 (build 4050+). Package Control serves 0.1.11. [Release](https://github.com/markup-carve/sublime-carve/releases/tag/0.1.11) |
| `obsidian-carve` | Obsidian community plugins | **`0.1.3`** | ◑ | List editing follows carve-lsp, the source editor uses carve-grammars 0.1.15, and the engine moves to carve 0.1.11. Not in the community plugin list yet. [Release](https://github.com/markup-carve/obsidian-carve/releases/tag/0.1.3) |

## Integrations

| Repo | Package / Registry | Current | Pub | Notes |
|---|---|---|---|---|
| `wp-carve` | WP.org slug `carve-markup` | **`0.1.9`** | ✅ | List editing in every editor (Enter continues, Tab nests); renders with carve 0.1.11 and carve-php 0.1.12. WordPress.org serves 0.1.9. [Release](https://github.com/markup-carve/wp-carve/releases/tag/0.1.9) |
| `shopware-carve` | GH release ZIP (also Packagist) | **`0.1.8`** | ✅ | Uses carve-php 0.1.12. BREAKING: some Markdown abbreviation and line-block imports and escaped alt text change; review in the editor preview. [Release](https://github.com/markup-carve/shopware-carve/releases/tag/0.1.8) |
| `laravel-carve` | Packagist `markup-carve/laravel-carve` | **`0.1.9`** | ✅ | Lint reports every carve-php 0.1.14 rule and can follow includes; adds `Carve::format()` and `carve:fmt`. [Release](https://github.com/markup-carve/laravel-carve/releases/tag/0.1.9) |
| `symfony-carve` | Packagist `markup-carve/symfony-carve` | **`0.1.6`** | ✅ | Every render option configurable, render caching, a `CarveTools` service, Twig helpers, console commands and a `ValidCarve` constraint; requires carve-php `^0.1.14`. [Release](https://github.com/markup-carve/symfony-carve/releases/tag/0.1.6) |
| `tempest-carve` | Packagist `markup-carve/tempest-carve` | **`0.1.2`** | ✅ | Adds lint, format and import, console commands, a `ValidCarve` rule and a `CarveContent` property type; requires carve-php `^0.1.14`. [Release](https://github.com/markup-carve/tempest-carve/releases/tag/0.1.2) |
| `cakephp-carve` | Packagist `markup-carve/cakephp-carve` | **`0.1.0`** | ✅ | First release: CakePHP 5.2+ plugin with renderer, helper, view, behavior, validation provider and `bin/cake carve` commands; requires carve-php `^0.1.14`. [Release](https://github.com/markup-carve/cakephp-carve/releases/tag/0.1.0) |
| `vite-plugin-carve` | npm `@markup-carve/vite-plugin-carve` | **`0.1.3`** | ✅ | Opt-in `lint: true` warnings and include regions; requires carve-js 0.1.13. [Release](https://github.com/markup-carve/vite-plugin-carve/releases/tag/0.1.3) |
| `astro-carve` | npm `@markup-carve/astro-carve` | **`0.1.2`** | ✅ | `.crv` page routes and a content loader, with render losses reported as warnings. BREAKING: Astro 5+ required. [Release](https://github.com/markup-carve/astro-carve/releases/tag/0.1.2) |
| `eleventy-carve` | npm `@markup-carve/eleventy-carve` | **`0.1.2`** | ✅ | Render losses go out through `onWarning` and are logged by default. [Release](https://github.com/markup-carve/eleventy-carve/releases/tag/0.1.2) |
| `docusaurus-carve` | npm `@markup-carve/docusaurus-carve` | **`0.1.3`** | ✅ | Reports Markdown conversion losses, opt-in lint and `htmlBlocks`, Prism highlighting for Carve samples; requires carve-js 0.1.13. [Release](https://github.com/markup-carve/docusaurus-carve/releases/tag/0.1.3) |
| `webpack-loader-carve` | npm `@markup-carve/webpack-loader` | **`0.1.3`** | ✅ | Opt-in `lint: true` warnings and include regions; requires carve-js 0.1.13. The package name is `@markup-carve/webpack-loader`, not the repo name. [Release](https://github.com/markup-carve/webpack-loader-carve/releases/tag/0.1.3) |
| `carve-wysiwyg` | npm `@markup-carve/carve-wysiwyg` (private) | `0.1.0` | ⬚ | Tiptap editor built on `@markup-carve/carve-grammars`. No tag. |
| `carve-press` | npm `@markup-carve/carve-press` | **`v0.1.5`** | ✅ | Renders sites with Carve 0.1.11. [Release](https://github.com/markup-carve/carve-press/releases/tag/v0.1.5) |
| `carve-php-chat` | Packagist `markup-carve/carve-php-chat` | **`0.1.4`** | ✅ | Follows carve-php 0.1.14: empty-destination links and images, CSV/TSV tables degrade like pipe tables. [Release](https://github.com/markup-carve/carve-php-chat/releases/tag/0.1.4) |
| `hugo-carve` | `pkg.go.dev` | **`v0.1.4`** | ✅ | Requires carve-go v0.1.7, so `[x]()` now renders a link; adds `--lint` and `--lint-strict`. The Go proxy serves v0.1.4. [Release](https://github.com/markup-carve/hugo-carve/releases/tag/v0.1.4) |
| `mkdocs-carve` | PyPI `mkdocs-carve` | **`0.1.3`** | ✅ | Opt-in `lint` that fails `mkdocs build --strict`, and extension options. [Release](https://github.com/markup-carve/mkdocs-carve/releases/tag/0.1.3) |
| `zensical-carve` | PyPI `zensical-carve` | **`0.1.3`** | ✅ | New `zensical-carve lint` command and extension options. [Release](https://github.com/markup-carve/zensical-carve/releases/tag/0.1.3) |
| `jekyll-carve` | RubyGems `jekyll-carve` | **`v0.1.4`** | ✅ | `carve.lint` reports lint findings as build warnings or fails the build. BREAKING: requires carve-lang 0.1.11. [Release](https://github.com/markup-carve/jekyll-carve/releases/tag/v0.1.4) |

## Distribution

| Repo | Channel | Current | Pub | Notes |
|---|---|---|---|---|
| `homebrew-carve` | Homebrew tap `markup-carve/carve` | **`0.1.4`** | ✅ | Serves carve-rs 0.1.11 as `carve` and carve-pdf 0.1.4 as `crv2pdf` on carve-js 0.1.13; `brew upgrade crv2pdf` now picks up a new engine. [Release](https://github.com/markup-carve/homebrew-carve/releases/tag/0.1.4) |

## Not tagged / released

- `carve-wysiwyg` (private Tiptap editor) has no tag and no release path.
- `carve-bench` (internal benchmarks), `carve-compat`, `carve-conformance`, `carve-proofs`, `carve-sile`, `docling-carve`, `echo-carve`, `pandoc-format-fidelity`, `awesome-carve` (curated link list), `symfony-carve-demo`, `laravel-carve-demo`, `tempest-carve-demo`, `zensical-carve-demo` (demo apps) and `.github` (org meta) have no release.

## Registry name collisions

The bare name `carve` is taken on **three** registries. The *distribution* name differs from the *import/require/binary* name, which stays `carve` everywhere.

| Registry | `carve` | Our dist name | Import / binary name |
|---|---|---|---|
| npm | (scope avoids it) | `@markup-carve/carve` | `carve` |
| crates.io | ❌ taken (unrelated `carve` 0.0.1) | `carve-lang` | bin `carve` |
| PyPI | ❌ taken (unrelated nested-data package) | `carve-lang` | `import carve` |
| RubyGems | ❌ taken (unrelated gem) | `carve-lang` | `require "carve"` |

Alternatives checked and free on PyPI+RubyGems (2026-06-27): `markup-carve`, `carve-markup`, `carvelang`. `carve-lang` was chosen for cross-registry consistency.

## Special cases (release gotchas)

Hard-won during the first publishes. Read before tagging anything.

### npm scoping and naming

- **Everything JS publishes under `@markup-carve/*`.** The one historical exception, unscoped `carve-grammars`, was renamed to `@markup-carve/carve-grammars` in 0.1.2 (2026-07-14). `tree-sitter-carve` stays unscoped on purpose - that is the tree-sitter convention.
- **Renaming a published package is a three-repo move:** rename + `publishConfig.access: public` in the package, then fix every consumer that pins it (dep key *and* import specifiers - a `github:`/`file:` dep key must match the package's own `name`), then tag. Consumers pinned by `github:` break the moment the rename hits the package's `main`, so merge in that order.
- **OIDC Trusted Publishing cannot bootstrap a brand-new scoped package.** The first `npm publish` of a name that does not yet exist fails with `404 PUT .../@markup-carve/<pkg>` under OIDC. **Use a classic `NPM_TOKEN` for the first publish** (granular token, read+write on the `@markup-carve` scope, repo secret, `NODE_AUTH_TOKEN`). A granular token can only be scoped to the **scope**, not to a not-yet-existing package name.
- **npm write ops mask auth failures as 404.** `npm deprecate` without a session returns `404 Not Found - PUT ...` even though the package exists; logged in but without 2FA it returns the accurate `403 ... Two-factor authentication or granular access token with bypass 2fa enabled is required`. Pass `--otp=<code>` (or use a bypass-2FA granular token).
- **The old unscoped `carve-grammars` is deprecated on npm** (verified 2026-10-23), pointing users at `@markup-carve/carve-grammars`.

### crates.io

- **Trusted Publishing cannot bootstrap a brand-new crate** (same wall as npm) - the trusted publisher is configured on the crate's crates.io Settings, which does not exist until the crate does. **First publish uses a `CARGO_REGISTRY_TOKEN`** (or a manual local `cargo publish`); afterward configure Trusted Publishing so future tags publish tokenlessly. `carve-rs release.yml` uses the token when the secret is set and falls back to OIDC otherwise.
- **A manual local `cargo publish` does NOT run the release workflow** (which triggers on a tag), so it leaves the GitHub release a draft and creates no tag - both must then be done by hand. Prefer the tag path so crates.io + the GitHub release happen together.
- **The `tests/spec` submodule is not needed to publish.** `Cargo.toml` `include` whitelists only `src` + meta and there is no `build.rs`, so the corpus never ships and `cargo publish` builds without it; it is only for `cargo test`.

### GitHub releases

- **A `--draft` release stays invisible until someone publishes it - even when the tag and the registry publish already happened.** `carve-js` 0.1.0 was tagged, npm-published, and *still* showed no release for hours because the draft was never flipped; `carve-rs` 0.1.0 sat the same way (draft + no tag) after its manual `cargo publish` until the draft was flipped. Check `gh release list` for `Draft` after any release round.
- **Publishing an old draft may not promote it to GitHub `Latest`.** On 2026-08-10, JS `0.1.3` and Rust `0.1.2` published and reached their registries while GitHub still labelled the preceding releases Latest. Verify `gh api repos/markup-carve/REPO/releases/latest --jq .tag_name`; if needed, PATCH the new release with `make_latest: "true"`.
- **PUBLISH THE DRAFT; do not push the tag yourself.** Publishing a draft creates
  its tag from `target_commitish`, and that tag creation fires the `on: push: tags:`
  workflow, so ONE action does the whole release. Measured on `carve-grammars`
  across four releases - the workflow starts 1 to 6 seconds after the release's
  `published_at`, never before it:

  | tag | published | workflow started |
  | --- | --- | --- |
  | `v0.1.6` | 23:42:26Z | 23:42:32Z |
  | `v0.1.5` | 01:23:49Z | 01:23:50Z |
  | `v0.1.4` | 16:38:45Z | 16:38:47Z |
  | `v0.1.3` | 15:21:02Z | 15:21:04Z |

  The tag-first path is two actions that must BOTH happen, and the second one is
  the one people forget - which is exactly the "draft stays invisible" bullet
  above, hit twice on `carve-js` 0.1.0 and `carve-rs` 0.1.0. Publishing the draft
  cannot leave a draft behind, because the draft IS the trigger. Prefer it
  wherever a repo's release workflow is tag-triggered.
- **Do not read a green release run as "the registry has it".** Verify the
  registry's own metadata, which is what an install resolves: for npm,
  `curl -s https://registry.npmjs.org/@scope%2Fname | jq '.["dist-tags"].latest'`
  rather than the GitHub UI or the run's exit status.
- **The tag drives the deploy, so the notes must exist before/at tag time.**
- **Never `gh release delete` mid-flow.** Fix and re-run (`gh run rerun <id>`). A re-run replays the workflow **as of the tagged commit** - if the fix landed after the tag, move the tag (`git push origin :refs/tags/X.Y.Z`, re-tag on updated `main`, push).
- **Tag prefix is per-repo - ALWAYS read the target repo's `release.yml` `on.push.tags` glob before tagging.** The org is inconsistent: `carve-js` matches **bare** `[0-9]+.[0-9]+.[0-9]+` (tag `0.1.1`, no `v`), while `carve-lsp` matches `v[0-9]+.[0-9]+.[0-9]+` and `vscode-carve` matches `v*` (tag `v0.1.0`). Push the wrong prefix and the tag lands but the release workflow **never fires** - a silent no-op (hit 2026-07-15: pushed `v0.1.1` to carve-js, no publish; retagged bare `0.1.1`).
- **A first-ever publish needs its registry token present as a repo/org secret.** carve-lsp's first npm publish died `ENEEDAUTH` with an empty `NODE_AUTH_TOKEN` because `NPM_TOKEN` was never added to that repo (set it org-wide, then `gh run rerun`). Marketplace publishes likewise need `VSCE_PAT`/`OVSX_PAT`. Guard publish steps on `env.<TOKEN> != ''` so a tag stays green before the secret exists.

### Editor marketplaces (each is different)

- **VS Code Marketplace**: `vsce publish` (needs `VSCE_PAT`, a Marketplace-scoped Azure DevOps PAT) or drag-drop upload at `marketplace.visualstudio.com/manage`. The vsix `publisher` field MUST equal an existing publisher you own, or the upload is rejected. Package WITH deps unless the extension is bundled (`--no-dependencies` drops `node_modules`). The web uploader is flaky (`Value cannot be null. Parameter name: v1` on a fresh publisher - retry or use the CLI).
- **Open VSX** (VSCodium/Cursor/Zed-for-vscode-exts): no web upload - `ovsx create-namespace <ns>` then `ovsx publish file.vsix -p <OVSX_PAT>`.
- **Zed**: NOT a tag or marketplace upload. Open a PR to **`zed-industries/extensions`**: fork it, `git submodule add <ext-repo> extensions/<id>` pinned to the release commit, add a `[<id>]` entry to `extensions.toml` (`submodule` + `version`), then `pnpm install` (the sort script needs `@iarna/toml`) and `node src/sort-extensions.js` to normalize `extensions.toml` + `.gitmodules`. The Zed team reviews/merges to publish. Updates = bump the submodule ref + version via another PR.
- **JetBrains** (intellij-carve): Gradle `publishPlugin` / manual upload to the JetBrains Marketplace.

### Release ordering (dependency chain)

- **Consumers that bundle carve-js at build time need `@markup-carve/carve` on npm first.** `shopware-carve` (admin live preview), `eleventy-carve`, `carve-wysiwyg` etc. run `npm install` during their build/package step; if carve-js is not on npm, that step 404s.
- **The rs-backed bindings (`carve-wasm`, `carve-go`, `carve-py`, `carve-rb`) must be rebuilt after any carve-rs engine change**, since they vendor or embed the engine. A carve-rs merge is not visible downstream until they are.

### Shopware-specific

- `shopware-cli extension validate` requires `composer.json` `extra.description` (en-GB **and** de-DE) to be **150-185 characters**.
- Store upload needs `CHANGELOG_en-GB.md` in store format (`# X.Y.Z` headings) inside the ZIP.
- The ZIP is built by `shopware-cli extension zip`; its contents are controlled by **`.sw-zip-blacklist`**, NOT by `.gitattributes export-ignore` (that only affects the Composer/Packagist tarball).
- The `version` field in `composer.json` is the plugin version Shopware reads (unlike plain Composer libs where the git tag drives it).

### Release gotchas learned 2026-08-18

- **A release gate aimed at spec `main` cannot pass.** `carve-rb`, `carve-py` and `carve-wasm` each checked out spec `main` in `release.yml` with no `ref:`, so their blocking corpus job held the artifact to a corpus NEWER than the release it was gating. The moment the spec moved after an engine was tagged - which is always - the gate became unpassable. **It half-released carve-py**: tag and GitHub release live, `Publish to PyPI` skipped, PyPI still serving the vulnerable 0.1.0. Fixed by resolving the spec commit from the engine the artifact contains, with spec-`main` drift reported in a **separate non-blocking job** - the shape `carve-go` already had, which is why carve-go was green while the other three were red.
- **Recovering a half-released tag**: re-running does NOT work, it re-queues at the tag's own commit and hits the old gate again. Inventing a `.2` leaves the live release page permanently lying. What worked was force-updating the tag onto the fixed commit, after confirming the delta was confined to paths the package excludes (`[tool.maturin] exclude`), so the published content still matched what the tag described.
- **A gate that passes on a clean tree cannot be validated by that tree.** Every mutant of the citation matcher left `normativity.test.mjs` 13/13 green, because on a clean tree "no defects" and "no matches" are the same output. Drive such a gate over synthetic prose instead - twelve real dangling citations were hiding in the wrapped shape on `main`.


- **Editing a DRAFT release via the API silently unnames it.** Any `PATCH` to a draft that omits `tag_name` replaces the tag with a generated `untagged-<sha>` placeholder, and publishing then creates a tag with that name. Measured: `-f body="x"` with no `tag_name` clears it; `-F body=@file` WITH `-f tag_name=X.Y.Z` preserves it. It is the absence of the field, not the file or the flag. Only bites DRAFTS - a published release's tag is a real git ref. Always send `tag_name`, address drafts by **id** rather than by tag, and read `tag_name` back afterwards.
- **`gh release edit <tag>` can no-op silently on a draft.** It addresses a release BY TAG, and a draft's tag is not a ref, so it matched nothing, changed nothing and **exited 0**.
- **`[Unreleased]` sections stop short without saying so.** All four repos' sections had silently stopped at an older PR, leaving a full day of merged work undescribed - including the security fix in three of them. Reconcile against the last RELEASED tag (`gh api repos/O/R/compare/<tag>...main`), never against the last entry.
- **crates.io's API returns nothing without a `User-Agent` header**, which reads identically to "not published".
- **`npm publish --dry-run --provenance` silently ignores the flag.** Measured on tree-sitter-carve run 32170740059: the word "provenance" appears in the job's 364 log lines only where the script echoes its own command. No OIDC token is minted and Sigstore is never contacted, so **the provenance path cannot be rehearsed at all** - a tag is the first thing that exercises it. Two rehearsals went fully green and the tag still failed there.
- **npm rejects a provenance publish whose `package.json` has no `repository`.** `422 ... "repository.url" is "", expected to match "https://github.com/<owner>/<repo>" from provenance`. The attestation signs a repository claim that the registry then verifies against the manifest. Compare the two strings in the guard; it is the only pre-publish form the check can take.
- **`--provenance` needs `id-token: write`, and it is never granted implicitly** - not even when the repo default is read-write. Omitting the block does not weaken provenance, it makes the publish fail at the last step of the last job.
- **crates.io answers 401 for a bad token and 403 for "this action requires authentication".** A token scoped to `publish-new`/`publish-update` gets **403** from `/api/v1/me`, because that scope does not grant the user endpoint. A "validate the token" check built on that endpoint therefore fails exactly the least-privilege token it should encourage - it blocked a good release. No crates.io endpoint validates a publish-scoped token without publishing; leave that leg unchecked rather than checked wrongly.
- **Serialize the publish jobs behind the riskiest one.** tree-sitter-carve's three publishes ran in parallel; wiring crates.io and PyPI behind npm via `needs:` meant two npm failures left **every registry untouched** instead of half-shipping. No registry lets a version be reused, so a partial release forces a re-cut of the legs that did work. Cost: about two minutes.
- **A version can be re-attempted by force-moving its tag** onto the fixed commit, as long as nothing was published. tree-sitter-carve 0.1.3 took three attempts on the same tag and the same version number; the registries were verified empty before each retry.

### Release gotchas learned 2026-09-22

- **A release workflow that does not publish its own draft strands every release it runs.** The org's pattern was: a human writes the draft, the tag push runs a workflow that *verifies* the draft exists and has notes, publishes to the registry, and then leaves the release a draft forever. Nothing in the workflow ever flipped it. That stranded four releases in one night (`tree-sitter-carve` 0.1.6, `carve` 0.1.6, `vscode-carve` v0.1.7, `intellij-carve` 0.1.9) and is the same failure the 2026-08-18 "draft stays invisible" bullet describes, except structural rather than forgetful. A `Publish the release notes` step was added to **22** release workflows to close it. Three repos correctly do not need it: `carve-rs` and `carve-mcp` trigger `on: release: [published]`, so publishing by hand is what *starts* the run and the bug cannot exist; `shopware-carve` uses `softprops/action-gh-release`, which finalizes the draft itself.
- **The step looks the draft up by tag rather than assuming the workflow authored it**, because almost no repo here creates its own draft, and it exits 0 when no draft is found, so it is harmless on a release cut non-draft.
- **Put the flip behind every publish job, not on one of them.** `tree-sitter-carve` publishes to npm, crates.io and PyPI with crates and PyPI hanging off npm in parallel, so no single job is last. Flipping from either one would publish the notes while the other registry had failed. It became its own job with `needs: [publish-npm, publish-crates, publish-pypi]`.
- **The `release` environment approval gate parks a run silently and forever.** A gated run sits in `status: waiting` with no notification, no failure and nothing on the release page to suggest it. It fired on every npm repo in the 2026-09-22 round, and it is what left `carve-press` v0.1.3 looking completely released for two days while npm served 0.1.2. It is applied **inconsistently** - the PyPI repos (`zensical-carve`, `mkdocs-carve`) are not gated at all, so you cannot predict which releases need babysitting. After any tag push, check `gh api repos/O/R/actions/runs/<id> --jq .status` and approve:

- **A release workflow can fail BEFORE it publishes, and the release page will not say so.** carve-css 0.1.2 was tagged, its GitHub release published, and `npm publish` **skipped** - the job died earlier at `npm test` with `FAIL: no spec corpus to drive`. The coverage gate drives the spec corpus and refuses to fall back to its two local fixtures, which is correct; `ci.yml` checked the corpus out and `release.yml` never had that step, so no release could ever reach its publish step. The result is the worst shape of half-release: a public release page for a version nobody can install, with every gate in the workflow reporting success. After any tag push, read the run **per step** and confirm the publish step itself ran - `gh api repos/O/R/actions/runs/<id>/jobs --jq '.jobs[]|(.steps[]|"\(.conclusion // .status)\t\(.name)")'`. A skipped publish step is not a failure anywhere in the UI.

- **An install check run straight after publishing lies, in two different ways.** For carve-css 0.1.2, `npm i pkg@0.1.2` returned `notarget` 14 seconds after a successful publish because the tarball had not propagated, and **still** returned `notarget` at 37 seconds - by then from npm's own cached packument, while a plain `curl` of the registry already listed 0.1.2. npm's closing line says it plainly: "Your package is being processed and may take a few minutes to become available." Verify with the tarball's HTTP status (`curl -o /dev/null -w '%{http_code}'` on the `dist.tarball` URL) and `npm view --prefer-online`, then install with `--prefer-online`. A failed install immediately after publishing is evidence of nothing.

  ```
  echo '{"environment_ids":[<int>],"state":"approved"}' | gh api repos/O/R/actions/runs/<id>/pending_deployments -X POST --input -
  ```

  The `--input -` form is load-bearing: `environment_ids` must be a JSON array of integers, and passing it through `-f` sends a string and fails `422 ... not an integer`.
- **Registry read-back lies in four different ways, each its own endpoint.** `pip index versions` caches and reports stale versions; use PyPI's JSON API (`https://pypi.org/pypi/<pkg>/json`). RubyGems' summary endpoint `api/v1/gems/<name>.json` lags after a fresh push while `api/v1/versions/<name>.json` is immediate. npm's `dist-tags.latest` can trail a successful publish by minutes, so confirm against the job log's `+ <pkg>@<version>` line before calling it a failure. And `carve-rb` / `carve-py` publish under the renamed `carve-lang` identifier, so querying the repo name answers about an unrelated package.
- **A draft's `html_url` contains `untagged-<sha>` even when its `tag_name` is correct.** That is normal for a draft and is NOT the tag-loss bug from 2026-08-18; the permalink only resolves once the release is published. Read `tag_name`, not the URL, to tell the two apart.
- **Verify the git remote before any tag surgery.** A `git push origin :refs/tags/X` run from the wrong working directory deleted the tag from a different repo entirely, and the wrong repo's published release silently reverted to a draft with an `untagged-*` permalink as a result. Prefer creating tags through the API, where the repo is named explicitly and there is no ambient `origin`:

  ```
  echo '{"ref":"refs/tags/<TAG>","sha":"<SHA>"}' | gh api repos/O/R/git/refs -X POST --input -
  ```

### Release gotchas learned 2026-10-23

- **An auto-merge squash can drop a commit pushed after CI went green.** With auto-merge armed, a late push to the PR branch is not guaranteed to be in the squash. Before tagging, confirm the last commit's change is actually on `main`.
- **wp-carve ships as a zip with its engines bundled**, so its release notes never carry Composer instructions. WordPress.org and the release ZIP are the install paths.
- **The `release` environment must be restricted to `main`**, so a run from any other branch cannot reach the publish credentials.
- **carve-hexapdf and jekyll-carve pin the released carve-lang gem.** An engine fix reaches them only after carve-rb publishes a new carve-lang and their floor moves, so release carve-rb first.
- **`release.yml` dispatch takes the bare version, even for v-prefixed tags.** Pass `0.1.4`, not `v0.1.4`, as the dispatch input.

## Open release work

Current as of 2026-10-23.

1. **carve-grammars `v0.1.18`** and **tree-sitter-carve `0.1.11`** are being finished; both have drafts.
2. **Waiting on those two** (drafts prepared): carve-press `v0.1.6`, wp-carve `0.1.10`, highlightjs-carve `0.1.4`, astro-carve `0.1.3`, eleventy-carve `0.1.3`, obsidian-carve `0.1.4`, vscode-carve `v0.1.13`, intellij-carve `0.1.14`, zed-carve `v0.1.7`, helix-carve `0.1.8`, vim-carve `0.1.8`.
3. **Queued patch releases:** carve-rs `0.1.12`, carve-php `0.1.15`, carve-js `0.1.14`.
4. **Marketplace propagation:** the JetBrains Marketplace API still lists intellij-carve 0.1.11; the Zed registry lists 0.1.3 with no update PR open; emacs-carve is not in MELPA and obsidian-carve is not in the Obsidian community plugin list.
5. **PyPI attestations:** `mkdocs-carve` 0.1.3 and `zensical-carve` 0.1.3 still publish without attestations (the PyPI integrity endpoint returns 404). Wiring Trusted Publishing in place of the API token would fix both.

---
*Updated 2026-08-12 (later): `pdf-to-carve 0.1.0` and `carve-lang 0.1.0` are both live on PyPI, each verified by installing from the registry rather than from a green workflow. carve-py's first tag published nothing - the macOS wheel job failed on `mapfile`, a bash 4 builtin absent from macOS's bash 3.2, and `publish` needs all three wheel jobs; the guard now runs on macOS in CI and the tag was moved onto the fix. carve-rs gained an extension registry and carve-py reads it, so Python reaches 31 extensions instead of 19. mkdocs-carve now depends on the published engine and is ready to tag.*

*Updated 2026-08-17: `pandoc-carve` released 0.1.0 to npm (tag `e0993527`, `gitHead` verified against the registry). It had no release path at all - publishing the draft would have cut a tag and left npm empty - so the release added the guarded workflow, `publishConfig.access`, and a cut changelog. Tag glob is the bare `[0-9]+.[0-9]+.[0-9]+`, matching carve-js/carve-rs/carve-php rather than the `v`-prefixed satellites.*

*Updated 2026-08-12: added `pdf-to-carve` (PDF/image → Carve), whose PyPI release workflow landed the same day. It is the first repo in the org whose intended PyPI name is not blocked, and its tag glob is `v*` (tag `v0.1.0`).*

*Updated 2026-08-11: published the eight editor GitHub releases (VS Code 0.1.1, IntelliJ 0.1.4, Zed 0.1.1, Helix 0.1.1, Vim 0.1.1, Emacs 0.1.1, Sublime 0.1.3, and Sublime LSP 0.1.1); recorded marketplace/indexing state and Zed update PR #7177. Vim and Helix are tag-complete; the other registries still need propagation or submission as noted above.*

*Last full audit 2026-07-14: every row re-verified against the actual tag/release and a live registry query (npm, crates.io, PyPI, RubyGems, Packagist, WP.org). Corrections made in this pass: `carve` is released (was listed `0.0.0`/unpublished); `carve-grammars` is now `@markup-carve/carve-grammars` 0.1.2 (was "leave it unscoped"); the `carve` crate name is NOT free (was "appears free"); `wp-carve` IS live on WP.org 0.1.2 (was "unverified"); `carve-rs` release is a draft with no tag (was implied ready).*

*Updated 2026-08-18: the 0.1.x core round - spec `0.1.3`, carve-js `0.1.4`, carve-rs `0.1.3`, carve-php `0.1.5`, all tagged at their release-time `main` and verified live on npm, crates.io and Packagist by direct query. A security release (§25 list-valued URL attribute probe). Known and NOT fixed in it: `markup-carve/carve-php#1456`, a long alternating quote-and-bullet prefix segfaults rather than refusing - pre-existing in 0.1.4, adversarial input only, fix queued.*

*Updated 2026-08-19: `jekyll-carve` `v0.1.0` is live on RubyGems - the release held since spring over a vulnerable engine floor, now shipping with `carve-lang >= 0.1.1` and a gate that renders the §25 probe through the resolved engine before publishing. `carve-hexapdf` is tagged, gated and blocked only on RubyGems MFA (see 7). `carve-press` shipped earlier the same day.*

*Updated 2026-08-18 (downstream round): carve-py `v0.1.1` live on PyPI with the §25 fix; carve-rb `v0.1.1` live on RubyGems, which unblocked `jekyll-carve`; laravel `0.1.5` and symfony `0.1.4` live on Packagist. Prepared but unpublished: carve-go `v0.1.1`, carve-wasm `v0.1.0` (blocked on `carve-wasm#44`), and drafts across the static-site and npm satellites. `jekyll-carve` and `mkdocs-carve` were blocked on vulnerable published engines; Both PyPI and RubyGems are now clear.*

*Updated 2026-08-18 (LSP + WordPress): carve-lsp `v0.1.3` is live on npm with registry `gitHead` matching `f3ed9b00`; its formatter render-equivalence defect (#105) is fixed on `main` and corpus-gated. wp-carve `0.1.3` is live on GitHub and WordPress.org at `caccdf5d`; its release ZIP, SVN tag, plugin header, stable tag, and public API version were verified after the complete deployment workflow passed.*

*Updated 2026-09-09 (release wave): the `Current` column is bumped to the live tag/registry versions of this wave. Core: carve `0.1.5`, carve-js `0.1.6`, carve-php `0.1.7`, carve-rs `0.1.5`. Bindings: carve-rb `v0.1.3`, carve-py `v0.1.3`, carve-wasm `v0.1.3`. Grammars/tree-sitter: carve-grammars `0.1.7`, tree-sitter-carve `0.1.5`. Editors: emacs-carve `0.1.3`, helix-carve `0.1.3`, vim-carve `0.1.3`, sublime-carve `0.1.5`, vscode-carve `0.1.5`, intellij-carve `0.1.7`. Tooling: carve-lsp `0.1.6`, carve-press `0.1.2`, carve-mcp `0.1.4`, carve-skill `0.1.1`, carve-hexapdf `v0.1.1`, pdf-to-carve `v0.1.4`, wp-carve `0.1.5`, carve-php-media-embed `0.1.3`, pandoc-carve `0.1.4`. First releases: carve-php-chat `0.1.0`, hugo-carve `0.1.0`. laravel-carve stays at `0.1.5` (its 0.1.6 was dropped). carve-mcp has no row on this page; its version is tracked only in the generated Dependency Map. The per-row Notes prose above still describes each repo's previous release and predates this wave.*

*Updated 2026-09-15: `intellij-carve 0.1.8` released, carrying the PhpStorm 2026.2 preview fix (JCEF moved behind its own class loader there). The build was driven in a sandbox PhpStorm 2026.2.2 before tagging: the preview, the preview tool window, the `diff` fence, include highlighting and Export Bundle all work, and the 0.1.7 build reproduces the crash on the same IDE.*

*Updated 2026-09-23 (grammar wave): tree-sitter-carve `0.1.6` is live on npm, crates.io and PyPI. The three grammar consumers moved their pin to the 0.1.6 tag commit and released: zed-carve `v0.1.3`, helix-carve `0.1.4`, vim-carve `0.1.4`. The Zed registry entry is still 0.1.1 until zed-industries/extensions#7709 merges.*

*Updated 2026-09-23 (0.1.6 cycle + release round): the whole page was reconciled against live tags and live registry queries, because it had drifted three to four releases behind in the core. Core is now spec `0.1.6`, carve-js `0.1.7`, carve-rs `0.1.6`, carve-php `0.1.9`, with all four engines pinning spec `1cbd2c3`. Sixteen downstream repos released the same night, every one of them shipping spec 0.1.6's include feature or a bumped engine: astro-carve, docusaurus-carve, eleventy-carve, vite-plugin-carve, webpack-loader-carve, carve-components, zensical-carve, mkdocs-carve `0.1.1`, jekyll-carve `v0.1.2`, hugo-carve `v0.1.1`, rouge-carve `0.1.1`, carve-rb `v0.1.5`, carve-py `v0.1.5`, emacs-carve `0.1.4`, sublime-carve `0.1.6`, sublime-carve-lsp `0.1.2`. carve-press v0.1.3 was found half-released and finished. Rows that were factually wrong, not merely stale: carve-wasm, carve-hexapdf, pdf-to-carve, mkdocs-carve, zensical-carve and jekyll-carve were each described as prepared-but-not-tagged and had all shipped; carve-components and the npm static-site satellites were listed unpublished and are live; carve-press was listed as absent from npm; carve-php-chat was listed as having no tag and no package. The structural cause of the recurring "draft left behind" problem was found and fixed in 22 workflows - see the 2026-09-22 gotchas.*

*Updated 2026-10-01 (stylesheet round): carve-css `0.1.2` and wp-carve `0.1.7` are live on npm and WordPress.org. Both came out of a cross-repo audit of every Carve stylesheet in the org, which measured fourteen of them across eleven repos, 8396 lines, and found the panel bug in exactly one place: the published carve-css package. Zero of the thirteen host stylesheets carried it, and five had already solved the same problem independently - reveal-carve before carve-css did - so the duplication had not spread the defect the inventory was built to find. The audit's other headline, a 1.25:1 highlight in reveal-carve, did not reproduce either: it measured 16.86:1, because a user agent gives `mark` a `color` that beats inheritance. wp-carve's 1.01:1 was real for the inverse reason, declaring `color: inherit` explicitly. Six bugs fixed across carve-css, wp-carve, reveal-carve, carve-press, intellij-carve and the carve docs site; carve-pdf's vendored fork resynced to a zero delta. Rows that were factually wrong rather than stale: intellij-carve was listed 0.1.9 and is 0.1.10 on the Marketplace, and carve-latex and reveal-carve were both live on npm with no row at all, carve-latex still listed as awaiting a release decision.*

*Updated 2026-10-23 (0.1.11 wave): every row re-measured against its newest published GitHub release and a live registry query. Core is spec `0.1.11`, carve-js `0.1.13`, carve-php `0.1.14`, carve-rs `0.1.11`, with the engines pinning spec `7f080ef`. 29 downstream repos released on 2026-10-23 alone, and every tagged downstream repo has released at least once since the 2026-10-01 update. Added rows: `cakephp-carve` (first release, Packagist 0.1.0), `carve-okf`, `pygments-carve` and `tempest-highlight-carve`; `carve-pdf` is tagged and ships through the Homebrew tap. Row Notes now describe only the current version; earlier detail lives in each repo's releases.*
