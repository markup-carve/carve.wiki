# Version Map

Canonical version + release-status table for every taggable repo in the `markup-carve` org.

For the dependency side - who pins whom, and whether that pin is a release - see [Dependency Map](Dependency-Map), which is generated from the manifests by `node tools/dependency-map.mjs` in the `carve` repo. This page stays hand-written: the narrative, the release gotchas and the why are the part no generator should own.

## Versioning policy

- **Every repo is versioned independently** with [SemVer](https://semver.org/). A bug fix on one repo ships as a patch (`x.y.Z`) on **that repo only** - no org-wide bump required. The 2026-08-10 coordinated release, for example, is spec `0.1.2`, JS `0.1.3`, Rust `0.1.2`, and PHP `0.1.4`.
- **The core four move in lockstep** for *minor/major* only: the spec (`carve`) and the three engines (`carve-js`, `carve-rs`, `carve-php`) share a normative `grammar.ebnf` + corpus snapshot. When that snapshot version changes (e.g. `0.1 -> 0.2`), all four tag the new minor together. Patches within a minor are still per-repo.
- **Satellites** (bindings, editors, integrations) track the core feature set but version on their own cadence - they may patch or add features between core minors.
- **Pre-1.0:** breaking changes may land in a minor (`0.x`) per SemVer's 0.x clause. 1.0 is targeted once the spec is declared stable (see carve#65).

### Git tag naming

**Bare SemVer tags are preferred** (`0.1.4`). Use a `v` prefix only when the release system used by that repository requires it; an existing `v`-tag history alone is not a reason to introduce the prefix in a new repository. Pass the manifest/changelog version as a bare SemVer value (`0.1.4`); when a release system requires a prefixed Git tag, pass that tag separately (`--tag v0.1.4`) to `scripts/pre-tag-check.sh`.

Surveyed 2026-08-27 across the 30 active, non-fork repositories that have tags:

| Convention | Count | Repositories |
|---|---:|---|
| Bare SemVer (`0.1.4`) | **18** | `carve`, `carve-js`, `carve-rs`, `carve-php`, `tree-sitter-carve`, `pandoc-carve`, `intellij-carve`, `homebrew-carve`, `sublime-carve`, `emacs-carve`, `vim-carve`, `helix-carve`, `symfony-carve`, `sublime-carve-lsp`, `shopware-carve`, `carve-php-media-embed`, `laravel-carve`, `wp-carve` |
| v-prefixed SemVer (`v0.1.4`) | **12** | `carve-grammars`, `carve-lsp`, `vscode-carve`, `carve-rb`, `carve-py`, `carve-go`, `carve-wasm`, `carve-press`, `pdf-to-carve`, `zed-carve`, `carve-hexapdf`, `jekyll-carve` |

For a repository with no tags yet, default to bare SemVer and make its tag-trigger workflow, release documentation, and pre-tag check agree. Use the `v` form only if its release tooling requires that form. Preparing a draft release does not authorize creating either tag.

Legend - Published: ✅ live on registry · ◑ partly (git tag + GitHub release done, registry publish pending) · ⬚ unpublished · 🔒 registry-name blocked · n/a no registry (git tag is the artifact).

## Core (lockstep on the normative snapshot)

| Repo | Package / Registry | Lang | Current | Pub | Notes |
|---|---|---|---|---|---|
| `carve` | - (spec + docs; normative grammar+corpus) | EBNF/MD | **`0.1.3`** | n/a | **Released 2026-08-18 at `35de0f89`.** The 1259-document corpus freeze, the container-boundary family (a block at a container's content column ends the paragraph it sits under), PART 11 §1b's flatten separator, and the §25 rulings that a list-valued URL attribute is probed at every candidate and the token pass is ADDITIVE. `PART 11 §10h` is a new number for the plain-text list-depth rule and the `§10d` slot is retired. Previously 0.1.2, released 2026-08-10 at `8cf2c1a`: This is the normative snapshot for the current AST interchange format, canonical writers, source-layout sidecar, exact span rules, security conformance, heading-index behavior, ragged tables, definition ownership, and the 892-document corpus. No registry: the GitHub tag is the artifact. |
| `carve-js` | npm `@markup-carve/carve` | TS | **`0.1.4`** | ✅ | **Released 2026-08-18 at `020c73e8`; npm `@markup-carve/carve` 0.1.4 is live.** SECURITY: a list-valued URL attribute is now probed at every candidate rather than at its head - `srcset="safe.png 1x, javascript:alert(1) 2x"` passed the probe on its second entry. Also the 1259-document corpus at spec `0.1.3`, the container-boundary family, and PART 11 §1b. BREAKING: a table cell attribute block binds after the kind and alignment markers, `{% … %}` is a delimited inline comment, and every table cell pads its content in canonical form. |
| `carve-rs` | crates.io `carve-lang` (bin stays `carve`) | Rust | **`0.1.3`** | ✅ | **Released 2026-08-18 at `a33c42ad`; crates.io `carve-lang` 0.1.3 is live.** SECURITY: a list-valued URL attribute is now probed at every candidate rather than at its head - `srcset="safe.png 1x, javascript:alert(1) 2x"` passed the probe on its second entry. Also the 1259-document corpus at spec `0.1.3`, the container-boundary family, and PART 11 §1b. BREAKING: a table cell attribute block binds after the kind and alignment markers, `{% … %}` is a delimited inline comment, and every table cell pads its content in canonical form. |
| `carve-php` | Packagist `markup-carve/carve-php` | PHP | **`0.1.5`** | ✅ | **Released 2026-08-18 at `f30ebd1`; Packagist `markup-carve/carve-php` 0.1.5 resolves that commit.** SECURITY: a list-valued URL attribute is now probed at every candidate rather than at its head - `srcset="safe.png 1x, javascript:alert(1) 2x"` passed the probe on its second entry. Also the 1259-document corpus at spec `0.1.3`, the container-boundary family, and PART 11 §1b. BREAKING: a table cell attribute block binds after the kind and alignment markers, `{% … %}` is a delimited inline comment, and every table cell pads its content in canonical form. |

## Bindings (track core feature set, own cadence)

| Repo | Package / Registry | Lang | Current | Pub | Notes |
|---|---|---|---|---|---|
| `carve-py` | PyPI `carve-lang` | PyO3 | **`v0.1.1`** | ✅ | **Released 2026-08-18; PyPI `carve-lang 0.1.1` is live**, carrying the §25 security fix. Verified at the registry, and the published wheels are the bytes the gate certified - the sha256 the corpus gate printed matches PyPI's digest for each file. Installed from PyPI it denies 0 of 7 `srcset` leak shapes; the July 0.1.0 wheel leaks 6 of 7. Engine carve-rs `a33c42ad`. **This one published in two steps and is the reason the gate design changed** - see Special cases. |
| `carve-rb` | RubyGems `carve-lang` | magnus | **`v0.1.1`** | ✅ | **Released 2026-08-18** at `f15f30a2`; RubyGems `carve-lang 0.1.1` is live, carrying the §25 security fix. Engine carve-rs `a33c42ad`, 1259/1259 through the packaged gem, 0 of 7 `srcset` leak shapes (the July 0.1.0 gem leaks 6 of 7). This unblocked `jekyll-carve`. **Note when verifying a fresh push:** RubyGems' `/api/v1/versions/<gem>.json` and `/api/v1/gems/<gem>.json` index at different speeds - the `gems` endpoint still reported 0.1.0 as latest after `versions` already listed 0.1.1, so a single endpoint reading stale looks exactly like a failed push. |
| `carve-go` | `pkg.go.dev/github.com/markup-carve/carve-go` | Go | **`v0.1.1`** (draft) | ⬚ | **Draft prepared 2026-08-18**, embedded wasm rebuilt from carve-rs `a33c42ad`, 1259/1259 measured through the wasm. Not tagged. Its corpus gate holds the artifact to the spec its pinned engine pins and reports spec-`main` drift separately - **the design the other three bindings were changed to copy.** |
| `carve-wasm` | npm `@markup-carve/carve-wasm` | Rust→wasm | **`v0.1.0`** (draft) | ⬚ | **First release prepared 2026-08-18**, never published, no tag. Engine carve-rs `a33c42ad`, 1259/1259 through the packed tarball, 0 of 7 `srcset` leaks. npm auth settled by measurement: `npm token list` succeeds, so it is a **classic automation token**, and package-scoped grants are a granular-token feature - the first-publish risk does not apply. **BLOCKED on an engine defect, not on the gate**: `markup-carve/carve-wasm#44`, `parseJson` blows the stack on corpus `182-openers-past-the-nesting-cap...` while the HTML half renders it fine, so PART 9's nesting cap bounds the render walk and not the AST walk. Only fires on the hosted runner's stack headroom. |

`carve-go` rebuilt its embedded engine from carve-rs `1d788a73` for `v0.1.0` on 2026-08-10 and therefore includes the current symbol work and corpus behavior. The Python, Ruby, and wasm bindings still need their carve-rs payload refreshed; see carve#258.

## Libraries

| Repo | Package / Registry | Lang | Current | Pub | Notes |
|---|---|---|---|---|---|
| `carve-grammars` | npm `@markup-carve/carve-grammars` | Prism/hljs/TextMate/Tiptap | **`0.1.3`** | ✅ | **Released 2026-08-10 at `451b929e`, marked GitHub Latest, and registry-verified: npm `gitHead` matches the tag exactly.** Includes Tiptap 2+3 support, lossless preservation across all 892 corpus documents, 729/892 mounted render equivalence, and the formerly downstream-only footnote parse priorities. The old unscoped package stops at 0.1.1 and still needs deprecation (see Special cases). |
| `carve-components` | npm `@markup-carve/carve-components` | React/Vue | `0.1.0` (manifest) | ⬚ | Manifest already scoped; never published, no tag. |
| `carve-lsp` | npm `@markup-carve/carve-lsp` | TS | **`0.1.3`** | ✅ | **Released 2026-08-18 at `f3ed9b00`; npm `0.1.3` is live and its `gitHead` matches the tag exactly.** Adds the expanded language-intelligence surface: workspace indexing, pull diagnostics, links, highlights, inlay hints, code lenses, selection ranges, range formatting, configuration, and richer completion. Follow-up issue #105 was fixed on `main` by making formatting preserve render-significant blank-line runs, fence-final blank lines, and line-block trailing spaces; a corpus-wide `toHtml(format(x)) == toHtml(x)` gate now protects the invariant. |
| `carve-php-media-embed` | Packagist `markup-carve/carve-php-media-embed` | PHP | **`0.1.2`** | ✅ | **Released 2026-08-10 at `0b813161`; Packagist resolves that exact commit.** Requires carve-php ^0.1.4 and uses the tagged ^0.6 code-sniffer toolchain. |
| `carve-hexapdf` | RubyGems (unpublished) | Ruby | `v0.1.0` | ◑ | Tag `v0.1.0` moved onto `b0b6a60` (CI green), release published, gem still **404**. Every gate passes; the push fails on `rubygems_mfa_required => "true"` in the gemspec - RubyGems then demands an interactive OTP that CI cannot supply. It is the ONLY org gem declaring that flag, which is why carve-lang and jekyll-carve push fine with the same credential. Needs OIDC trusted publishing (`rubygems/release-gem`) rather than an API key. Carve → PDF via HexaPDF. |
| `carve-pdf` | (shell CLI; install from repo) | Shell | untagged | ⬚ | `crv2pdf.sh` - Carve → PDF via headless Chrome (CDP) with a pluggable PHP or JS backend; also emits standalone HTML, Markdown, text (batch + watch modes). No manifest, no tag, no registry - versioning it means tagging the repo. |
| `pandoc-carve` | npm `@markup-carve/pandoc-carve` | TS | **`0.1.0`** | ✅ | **Released 2026-08-17 at `e0993527`; npm `0.1.0` is live and its `gitHead` matches the tag exactly**, verified by installing from the registry into a clean directory and running both the library and the CLI through pandoc. Bidirectional Carve ↔ Pandoc bridge: Carve AST → Pandoc JSON (api `1.23.1`) reaches every pandoc writer (LaTeX, Typst, DOCX, PDF, RST, JATS), and `pandocToCarve` imports anything pandoc reads back to Carve source via `renderCarve`. The release added the guarded publish workflow this repo had been missing entirely - bare tag glob, tag/version and changelog guards, pandoc installed so the release gate is the CI gate. Measured on 65 element probes: 60/65 distinctions survive a round trip through Carve source, 62/65 through the exchange AST, metadata 10/10; pandoc's own markdown scores 45/65 on the same probes. Pandoc is an external dep (3.x, tested 3.10.2, not bundled); `-t json` needs no pandoc. Round-trips are CI-gated on HTML equivalence. |
| `pdf-to-carve` | PyPI `pdf-to-carve` | Python | **`0.1.0`** | ✅ | **New 2026-08-12, and released the same day: PyPI `pdf-to-carve 0.1.0` is live** (wheel + sdist), verified by installing from PyPI and running the CLI. PDF/image → Carve: deterministic extraction for born-digital PDFs, an optional OpenAI-compatible vision path for scans, hybrid mode, and authenticated Codex/Claude CLI providers; extraction fills a versioned JSON document that a deterministic writer serializes, then verifies with `carve fmt`/`carve lint`. Tag glob `v*`. The name was free on PyPI, unlike the `carve` collisions below. |
| `carve-skill` | (Claude Code skill; install from repo) | Markdown | `0.1.0` (manifest) | ⬚ | **New 2026-07-15 (issue #269).** Agent-authoring skill: `SKILL.md` + `references/` (syntax card, Markdown/Djot trap list, `carve lint` loop). Sources content from the `spec` submodule with a drift-guard test + a round-trip lint of `examples/showcase.crv` (CI green). No registry/tag yet (installed from repo). Listed in ecosystem.md + VERSIONING satellites via carve#270. |

## Editors

| Repo | Marketplace | Current | Pub | Notes |
|---|---|---|---|---|
| `intellij-carve` | JetBrains | **`0.1.4`** | ◑ | **GitHub tag/release `0.1.4` published 2026-08-11; the release workflow and its plugin build/publish job succeeded.** Rebuilds the bundled engine and LSP, fixes marker/definition/abbreviation highlighting, and expands corpus/provenance checks. The JetBrains API still exposes `0.1.3` as the newest marketplace update at audit time, so allow for moderation/indexing before marking fully live. |
| `vscode-carve` | VS Code Marketplace + Open VSX | **`0.1.1`** | ◑ | **GitHub tag/release `v0.1.1` published 2026-08-11; release CI successfully built the VSIX and ran both guarded marketplace steps.** Brings the grammar, LSP 0.1.2, and spec corpus current, with the accumulated inline and block correctness fixes. Neither the VS Marketplace API nor Open VSX currently exposes `markup-carve.vscode-carve`; Open VSX returns 404, so registry publication/credentials still need verification. |
| `tree-sitter-carve` | npm + crates.io + PyPI | **`0.1.3`** | ✅ | **Released 2026-08-18 at `27537f7b`; live on all three registries and verified by direct query.** npm `tree-sitter-carve@0.1.3` carries **2 provenance attestations**; crates.io `0.1.3`; PyPI `0.1.3` with 7 wheels plus an sdist that was checked to compile and parse in a clean venv. This closes a repo tagged three times (`0.1.0`, `0.1.1`, `0.1.2`) that had published to **nothing** - the release workflow did not exist until now. Zed, Helix and Vim consumers can move off pinning a raw grammar revision. |
| `zed-carve` | Zed extensions | **`0.1.1`** | ◑ | **GitHub tag/release `v0.1.1` published 2026-08-11.** The original registry submission [zed-industries/extensions#6830](https://github.com/zed-industries/extensions/pull/6830) merged 2026-08-11, so Zed currently lists 0.1.0. Update [zed-industries/extensions#7177](https://github.com/zed-industries/extensions/pull/7177) is open to move the registry submodule/version to 0.1.1. |
| `helix-carve` | (config repo) | **`0.1.1`** | n/a | **Tag/GitHub release `0.1.1` published 2026-08-11.** Pins tree-sitter-carve 0.1.2, adds inline-literal highlighting, and adds query/grammar-drift validation. The tag is the artifact. |
| `vim-carve` | (git plugin) | **`0.1.1`** | n/a | **Tag/GitHub release `0.1.1` published 2026-08-11.** Pins tree-sitter-carve 0.1.2 and carries the current query, marker, comment, heading, and shared-battery fixes. Installable directly by tag. |
| `emacs-carve` | MELPA | **`0.1.1`** | ◑ | **Tag/GitHub release `0.1.1` published 2026-08-11.** Adds inline literal, symbol, bare-dot marker, whitespace, and thematic-break fixes; CI includes the refreshed shared block battery. No `carve-mode` entry was found in MELPA/MELPA Stable during this audit, so repository submission remains. |
| `LSP-carve` | Package Control | **`0.1.1`** | ◑ | **Tag/GitHub release `0.1.1` published 2026-08-11.** Updates managed carve-lsp to 0.1.2 and adds the local `server_path` option. Package Control already lists the package but still reports 0.1.0 at audit time; tag-based indexing should advance it without another channel PR. |
| `sublime-carve` | Package Control | **`0.1.3`** | ◑ | **Tag/GitHub release `0.1.3` published 2026-08-11.** Carries current inline-literal, symbol, marker, comment, thematic-break, task-state, and abbreviation highlighting plus the shared battery. Package Control currently reports 0.1.2; because the channel uses `"tags": true`, normal indexing should pick up 0.1.3. |

## Integrations

| Repo | Package / Registry | Current | Pub | Notes |
|---|---|---|---|---|
| `wp-carve` | WP.org slug `carve-markup` | **`0.1.3`** | ✅ | **Released 2026-08-18 at `caccdf5d`; WordPress.org `carve-markup` 0.1.3 and the GitHub release ZIP are live.** Adds the Carve Workbench (document health, heading navigation, command search, semantic changes), per-block CSL-JSON citations and bibliographies, the carve-php 0.1.5 URL-list security fix, the lossless AST editor bridge, sandboxed SVG image fences, and the accumulated preview/cache/dark-mode/highlighter fixes. The deployed ZIP reports plugin version and stable tag 0.1.3; the release workflow passed build, PHPStan, syntax-downgrade, promised-PHP parsing, SVN deploy, and asset-upload checks. |
| `shopware-carve` | Packagist + GH release ZIP + Shopware Store | **`0.1.1`** | ◑ | **Released 2026-08-10 at `62b559c3`; Packagist resolves that exact commit and the validated `ShopwareCarve-0.1.1.zip` is attached to the GitHub release.** Requires carve-php ^0.1.4, uses stable tagged tooling, and ships the YAML service configuration. Shopware Store upload was skipped because account secrets are not configured. |
| `laravel-carve` | Packagist `markup-carve/laravel-carve` | **`0.1.5`** | ✅ | **Released 2026-08-18**; requires carve-php `^0.1.5`, so consumers pick up the §25 security fix. Suite green. |
| `symfony-carve` | Packagist `markup-carve/symfony-carve` | **`0.1.4`** | ✅ | **Released 2026-08-18**; requires carve-php `^0.1.5`. One expectation moved and was proved against 0.1.4 vs 0.1.5: the Markdown target now escapes `<` only where it opens markup, so `<tag>` writes a backslash escape rather than an entity. |
| `vite-plugin-carve` | npm `@markup-carve/vite-plugin-carve` | `0.1.0` (manifest) | ⬚ | No tag. |
| `astro-carve` | npm `@markup-carve/astro-carve` | `0.1.0` (manifest) | ⬚ | No tag. |
| `eleventy-carve` | npm `@markup-carve/eleventy-carve` | `0.1.0` (manifest) | ⬚ | Vendors carve-js. No tag. |
| `carve-wysiwyg` | npm `@markup-carve/carve-wysiwyg` (private) | `0.1.0` | ⬚ | Tiptap editor. The obsolete vendored grammar is removed; it now consumes exact published `@markup-carve/carve-grammars@0.1.3`. No tag. |
| `carve-press` | npm `@markup-carve/carve-press` | `0.1.0` | ◑ | **GitHub tag/release `v0.1.0` published 2026-08-03.** Static-site generator for Carve with routes, themes, and a TypeScript build. The scoped package is still absent from npm, so the GitHub release is live but registry publication remains. |
| `carve-php-chat` | Packagist `markup-carve/carve-php-chat` | `0.1.0` (draft) | ⬚ | Data-driven Carve renderer for WhatsApp, Slack, Telegram, and Discord. A GitHub 0.1.0 draft has existed since 2026-07-22, but there is no tag/release and Packagist has no package. Its carve-php requirement is still `^0.1.2`. |
| `hugo-carve` | `pkg.go.dev` | untagged | ⬚ | Wraps carve-go (preprocessor - Hugo has no markup-plugin API). |
| `mkdocs-carve` | PyPI `mkdocs-carve` | `0.1.0` (pyproject) | ⬚ | Renders `.crv` pages via carve-py. **Unblocked 2026-08-12**: depends on the released `carve-lang>=0.1.0` instead of a git revision, which PyPI would have refused outright (direct-URL dependency). Release workflow, RELEASING and CHANGELOG are in place and a `v0.1.0` draft release exists; needs the `pypi` environment, a credential, and the tag. |
| `jekyll-carve` | RubyGems | **`v0.1.0`** | ✅ | **Released 2026-08-19**, live on RubyGems at `11be119`, declaring `carve-lang >= 0.1.1`. Held for months on purpose: the floor was `>= 0.1.0`, and 0.1.0 was the only carve-lang published - the pre-§25 engine - so every consumer would have resolved a vulnerable parser while the repo's own suite ran green against a patched git pin. The release gate now installs the built gem into a clean `GEM_HOME`, resolves `carve-lang` through the declared floor and renders the probe: `carve-lang 0.1.1 -> <img src="x.png" alt="a" srcset="">`. A floor is a claim about what resolves; that step checks it. |

## Distribution

| Repo | Channel | Current | Pub | Notes |
|---|---|---|---|---|
| `homebrew-carve` | Homebrew tap `markup-carve/carve` | **`0.1.0`** | ✅ | **Initial tap release published 2026-08-27 at `bc006197`.** Installs the `carve-rs` 0.1.4 binaries for macOS and Linux; the upstream release workflow generates and pushes the formula after publishing its platform assets. The formula passed the tap's eight-job macOS/Linux CI matrix, including the post-merge run. |

## Not tagged / released

`awesome-carve` (curated link list), `symfony-carve-demo` and `laravel-carve-demo` (demo apps), `.github` (org meta), `carve-bench` (internal benchmarks).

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
- **Deprecating the old unscoped `carve-grammars` is still OPEN** (blocked on the 2FA step above): `npm deprecate carve-grammars "Renamed to @markup-carve/carve-grammars" --otp=<code>`.

### crates.io

- **Trusted Publishing cannot bootstrap a brand-new crate** (same wall as npm) - the trusted publisher is configured on the crate's crates.io Settings, which does not exist until the crate does. **First publish uses a `CARGO_REGISTRY_TOKEN`** (or a manual local `cargo publish`); afterward configure Trusted Publishing so future tags publish tokenlessly. `carve-rs release.yml` uses the token when the secret is set and falls back to OIDC otherwise.
- **A manual local `cargo publish` does NOT run the release workflow** (which triggers on a tag), so it leaves the GitHub release a draft and creates no tag - both must then be done by hand. Prefer the tag path so crates.io + the GitHub release happen together.
- **The `tests/spec` submodule is not needed to publish.** `Cargo.toml` `include` whitelists only `src` + meta and there is no `build.rs`, so the corpus never ships and `cargo publish` builds without it; it is only for `cargo test`.

### GitHub releases

- **A `--draft` release stays invisible until someone publishes it - even when the tag and the registry publish already happened.** `carve-js` 0.1.0 was tagged, npm-published, and *still* showed no release for hours because the draft was never flipped; `carve-rs` 0.1.0 sat the same way (draft + no tag) after its manual `cargo publish` until the draft was flipped. Check `gh release list` for `Draft` after any release round.
- **Publishing an old draft may not promote it to GitHub `Latest`.** On 2026-08-10, JS `0.1.3` and Rust `0.1.2` published and reached their registries while GitHub still labelled the preceding releases Latest. Verify `gh api repos/markup-carve/REPO/releases/latest --jq .tag_name`; if needed, PATCH the new release with `make_latest: "true"`.
- **Keep release notes in the repo, not only on the release object.** e.g. `.github/release-notes/<version>.md` fed to `softprops/action-gh-release` via `body_path`. A deleted or rebuilt release then loses nothing. (Pattern documented in `shopware-carve/RELEASING.md`.)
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

## Open release work

1. **Core coordinated release, 0.1.x round** - ✅ DONE 2026-08-18: spec `0.1.3`, JS `0.1.4`, Rust `0.1.3`, PHP `0.1.5`. Tags equal their release-time `main`; npm `0.1.4`, crates.io `carve-lang 0.1.3` and Packagist `0.1.5` all verified live by direct registry query. **This is a SECURITY release** - §25's list-valued URL attribute probe. Downstream consumers on `^0.1.x` pick it up without intervention, which is why the third position moved rather than the second: `^0.1.2` does not resolve `0.2.0`, and eleven repos sit on caret ranges.
2. **Core coordinated release** - ✅ DONE 2026-08-10: spec `0.1.2`, JS `0.1.3`, Rust `0.1.2`, PHP `0.1.4`; tags equal their release-time `main`, all are GitHub Latest, and all three registries are live.
2. **carve-grammars v0.1.3** - ✅ DONE 2026-08-10: tag/release/npm all resolve to `451b929e`; release CI and registry `gitHead` verified; issue #72 closed.
3. **Downstream release waves** - ✅ 2026-08-10: tree-sitter `0.1.2`, LSP `v0.1.2`, Symfony `0.1.3`, and Laravel `0.1.4` published and registry/tag verified. ✅ 2026-08-18: LSP `v0.1.3` is live on npm; wp-carve `0.1.3` is live on GitHub and WordPress.org; **tree-sitter-carve `0.1.3` is live on npm (with provenance), crates.io and PyPI**.
4. **carve-py 0.1.0** - ✅ DONE 2026-08-12: PyPI `carve-lang 0.1.0` is live (abi3 wheels for Linux/macOS-arm64/Windows plus sdist), verified by installing from PyPI. This unblocked `mkdocs-carve`.
5. **carve-go v0.1.0** - ✅ DONE 2026-08-10: tag/release/Go proxy resolve to `95c16d60`; its WASI engine was rebuilt from carve-rs `1d788a73` and all 892 corpus documents pass. `carve-wasm` remains unpublished and needs its first npm publish.
6. **Deprecate unscoped `carve-grammars`** on npm (needs OTP).
7. **`carve-hexapdf` is one MFA setting from shipping.** The workflow now runs on the tag, every gate passes (version/changelog, gem contents, install-and-require), and `gem push` fails with "You have enabled multifactor authentication but no OTP code provided". Its gemspec sets `rubygems_mfa_required => "true"` and it is the only org gem that does, so it is the only one RubyGems demands an OTP for. An API key cannot satisfy that from CI; the fix is OIDC trusted publishing via `rubygems/release-gem`, which also removes the long-lived key. Worth adopting for `carve-lang` and `jekyll-carve` at the same time - neither declares the flag today, and carve-lang is the native engine every Ruby consumer compiles.
8. **Symbol downstream bumps (carve#258)** - carve-go and carve-py are complete (carve-py bumped to `4ddc24a0` on 2026-08-12); carve-rb, carve-wasm, the docs playground's vendored wasm, and the Tiptap serializer check remain.
14. **Binding extension lists drift silently** - carve-rs now HAS a registry (`extensions::registry`, carve-rs#923: `keys()` + `by_key()`, with a test that reads `src/extensions/` off disk and fails on an unregistered module). carve-py reads it (carve-py#36) and went from 19 exposed extensions to 31. **carve-wasm and carve-rb still re-type their lists by hand and are unaudited.**

15. **mkdocs-carve 0.1.0** - unblocked 2026-08-12 (depends on published `carve-lang>=0.1.0`; the git dependency would have been refused by PyPI). Needs the `pypi` environment, a credential, and the `v0.1.0` tag; a draft release is already written.
9. **vscode-carve Marketplace + Open VSX publish** - v0.1.1 tag/release and release workflow are green, but neither registry exposes the extension yet; verify `VSCE_PAT`, `OVSX_PAT`, and both publisher namespaces.
10. **zed-carve 0.1.1 registry update** - initial listing PR #6830 is merged and 0.1.0 is live; [zed-industries/extensions#7177](https://github.com/zed-industries/extensions/pull/7177) is open for 0.1.1.
11. **Editor registry propagation** - JetBrains still exposes IntelliJ 0.1.3, Package Control exposes Carve 0.1.2 and LSP-carve 0.1.0, and MELPA has no carve-mode entry. GitHub releases are IntelliJ 0.1.4, Sublime 0.1.3/LSP 0.1.1, and Emacs 0.1.1 respectively.
12. **Missing registry publishes outside the editor wave** - carve-press v0.1.0 has a GitHub release but no npm package; carve-php-chat 0.1.0 remains a draft with neither a tag nor Packagist package.
13. **pdf-to-carve 0.1.0 first publish** - ✅ DONE 2026-08-12: PyPI `pdf-to-carve 0.1.0` is live, verified by installing from PyPI and running the CLI.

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
