# Version Map

Canonical version + release-status table for every taggable repo in the `markup-carve` org.

## Versioning policy

- **Every repo is versioned independently** with [SemVer](https://semver.org/). A bug fix on one repo ships as a patch (`x.y.Z`) on **that repo only** - no org-wide bump required. The 2026-08-10 coordinated release, for example, is spec `0.1.2`, JS `0.1.3`, Rust `0.1.2`, and PHP `0.1.4`.
- **The core four move in lockstep** for *minor/major* only: the spec (`carve`) and the three engines (`carve-js`, `carve-rs`, `carve-php`) share a normative `grammar.ebnf` + corpus snapshot. When that snapshot version changes (e.g. `0.1 -> 0.2`), all four tag the new minor together. Patches within a minor are still per-repo.
- **Satellites** (bindings, editors, integrations) track the core feature set but version on their own cadence - they may patch or add features between core minors.
- **Pre-1.0:** breaking changes may land in a minor (`0.x`) per SemVer's 0.x clause. 1.0 is targeted once the spec is declared stable (see carve#65).

Legend - Published: ✅ live on registry · ◑ partly (git tag + GitHub release done, registry publish pending) · ⬚ unpublished · 🔒 registry-name blocked · n/a no registry (git tag is the artifact).

## Core (lockstep on the normative snapshot)

| Repo | Package / Registry | Lang | Current | Pub | Notes |
|---|---|---|---|---|---|
| `carve` | - (spec + docs; normative grammar+corpus) | EBNF/MD | **`0.1.2`** | n/a | **Released 2026-08-10 at `8cf2c1a` and marked Latest.** This is the normative snapshot for the current AST interchange format, canonical writers, source-layout sidecar, exact span rules, security conformance, heading-index behavior, ragged tables, definition ownership, and the 892-document corpus. No registry: the GitHub tag is the artifact. |
| `carve-js` | npm `@markup-carve/carve` | TS | **`0.1.3`** | ✅ | **Released 2026-08-10 at `cfe34fa5`; npm `0.1.3` is live and its `gitHead` matches.** Includes the current 892-document corpus pin, exact AST extents/source layouts, strict AST ingest, formatter convergence, security hardening, and current heading/index behavior. The bare tag drives the guarded npm workflow. |
| `carve-rs` | crates.io `carve-lang` (bin stays `carve`) | Rust | **`0.1.2`** | ✅ | **Released 2026-08-10 at `ac693f8e`; crates.io `carve-lang 0.1.2` is live.** Includes the current corpus pin, exact AST spans/source layouts, strict ingest and expansion limits, formatter convergence, security fixes, and the Rust 1.75 compatibility floor. The CLI remains `carve`. |
| `carve-php` | Packagist `markup-carve/carve-php` | PHP | **`0.1.4`** | ✅ | **Released 2026-08-10 at `b6e06daa`; Packagist `0.1.4` resolves to that commit.** Includes the current corpus pin, exact AST spans/source layouts, strict ingest and expansion limits, parser/writer convergence, security fixes, and corrected heading image handling. Version remains tag-derived. |

## Bindings (track core feature set, own cadence)

| Repo | Package / Registry | Lang | Current | Pub | Notes |
|---|---|---|---|---|---|
| `carve-py` | PyPI `carve-lang` | PyO3 | `0.1.0` (pyproject) | ⬚ | Dist name `carve-lang`, import stays `carve`. PyPI 404 - never published, no tag. |
| `carve-rb` | RubyGems `carve-lang` | magnus | `v0.1.0` | ✅ | RubyGems `carve-lang` 0.1.0; `require "carve"` unchanged. |
| `carve-go` | `pkg.go.dev/github.com/markup-carve/carve-go` | Go | **`v0.1.0`** | ◑ | **Released 2026-08-10 at `95c16d60`; the Go proxy resolves `v0.1.0` to that exact commit.** pkg.go.dev documentation indexing is still propagating (404 immediately after release). Embeds a carve-rs WASI engine rebuilt from `1d788a73` and is verified against all 892 corpus documents. |
| `carve-wasm` | npm `@markup-carve/carve-wasm` | Rust→wasm | `0.1.0` (manifest) | ⬚ | Not on npm, no tag. Needs a `wasm-pack build` + publish workflow. |

`carve-go` rebuilt its embedded engine from carve-rs `1d788a73` for `v0.1.0` on 2026-08-10 and therefore includes the current symbol work and corpus behavior. The Python, Ruby, and wasm bindings still need their carve-rs payload refreshed; see carve#258.

## Libraries

| Repo | Package / Registry | Lang | Current | Pub | Notes |
|---|---|---|---|---|---|
| `carve-grammars` | npm `@markup-carve/carve-grammars` | Prism/hljs/TextMate/Tiptap | **`0.1.3`** | ✅ | **Released 2026-08-10 at `451b929e`, marked GitHub Latest, and registry-verified: npm `gitHead` matches the tag exactly.** Includes Tiptap 2+3 support, lossless preservation across all 892 corpus documents, 729/892 mounted render equivalence, and the formerly downstream-only footnote parse priorities. The old unscoped package stops at 0.1.1 and still needs deprecation (see Special cases). |
| `carve-components` | npm `@markup-carve/carve-components` | React/Vue | `0.1.0` (manifest) | ⬚ | Manifest already scoped; never published, no tag. |
| `carve-lsp` | npm `@markup-carve/carve-lsp` | TS | **`0.1.2`** | ✅ | **Released 2026-08-10 at `2bbcaf0d`; npm `0.1.2` has the same `gitHead`.** Cross-file include watching, guarded go-to-definition, bounded source/AST caching, and child-attributed symbols subsequently landed on `main` at `3442641c`; issue #45 is closed and the work is a candidate for 0.1.3. |
| `carve-php-media-embed` | Packagist `markup-carve/carve-php-media-embed` | PHP | **`0.1.2`** | ✅ | **Released 2026-08-10 at `0b813161`; Packagist resolves that exact commit.** Requires carve-php ^0.1.4 and uses the tagged ^0.6 code-sniffer toolchain. |
| `carve-hexapdf` | RubyGems (unpublished) | Ruby | `0.1.0` | ⬚ | Tag + GitHub release `v0.1.0`, but **not on RubyGems** (404). Carve → PDF via HexaPDF. |
| `carve-pdf` | (shell CLI; install from repo) | Shell | untagged | ⬚ | `crv2pdf.sh` - Carve → PDF via headless Chrome (CDP) with a pluggable PHP or JS backend; also emits standalone HTML, Markdown, text (batch + watch modes). No manifest, no tag, no registry - versioning it means tagging the repo. |
| `pandoc-carve` | npm `@markup-carve/pandoc-carve` | TS | `0.1.0` (manifest) | ⬚ | **New 2026-07-18.** Bidirectional Carve ↔ Pandoc bridge: Carve AST → Pandoc JSON (api `1.23.1`) reaches every pandoc writer (LaTeX, Typst, DOCX, PDF, RST, JATS), and `pandocToCarve` imports anything pandoc reads back to Carve source via `renderCarve`. Never published, no tag. Pandoc is an external dep (3.x, not bundled); `-t json` needs no pandoc. Round-trips are CI-gated on HTML equivalence. |
| `carve-skill` | (Claude Code skill; install from repo) | Markdown | `0.1.0` (manifest) | ⬚ | **New 2026-07-15 (issue #269).** Agent-authoring skill: `SKILL.md` + `references/` (syntax card, Markdown/Djot trap list, `carve lint` loop). Sources content from the `spec` submodule with a drift-guard test + a round-trip lint of `examples/showcase.crv` (CI green). No registry/tag yet (installed from repo). Listed in ecosystem.md + VERSIONING satellites via carve#270. |

## Editors

| Repo | Marketplace | Current | Pub | Notes |
|---|---|---|---|---|
| `intellij-carve` | JetBrains | `0.1.3` | ✅ | Per-repo-patch precedent (0.1.0 → 0.1.1 → 0.1.2 → 0.1.3). **0.1.3 tag = the rebuilt LSP bundle carrying the `carve lint --from-djot` gate** (carve-lsp 156681d / carve-js e28acbf). Grammar (adapted TextMate) already has deflist-term + alignment. |
| `vscode-carve` | VS Code Marketplace + Open VSX | `0.1.0` | ◑ | **Tag `v0.1.0` + GitHub release 2026-07-15 with the `.vsix` attached** (installable now). Publisher id `markup-carve`. Marketplace + Open VSX publish still PENDING credentials: needs `VSCE_PAT` (Marketplace-scoped Azure DevOps PAT) and `OVSX_PAT` + a claimed `markup-carve` Open VSX namespace. release.yml packages WITH deps (extension is not bundled - preview imports carve, LSP loads from node_modules; `--no-dependencies` shipped a broken vsix) and guards each publish step on its token so tagging is safe without the PATs. Web drag-drop upload hit `Value cannot be null. Parameter name: v1` (flaky uploader / fresh-publisher provisioning - retry, or use `vsce publish` CLI). |
| `tree-sitter-carve` | GitHub source/tag artifact | `0.1.2` | n/a | **Released 2026-08-10 at `d93cbf2d`; the 260-case corpus and Rust bindings are green.** Zed, Helix, and Vim consumers now pin this exact grammar revision. No npm package is published. |
| `zed-carve` | Zed extensions | `0.1.0` | ◑ | **Tag `v0.1.0` + GitHub release 2026-07-15.** Registry submission PR open at [zed-industries/extensions#6830](https://github.com/zed-industries/extensions/pull/6830) (submodule `extensions/carve` pinned to the v0.1.0 commit + `extensions.toml` entry; awaiting Zed-team review/merge to go live). id `carve` (free). Deps current: `zed_extension_api 0.7.0`, grammar rev = tree-sitter-carve HEAD. Installs `@markup-carve/carve-lsp` from npm at runtime. Zed publishing = PR to zed-industries/extensions (fork + git submodule + sorted `extensions.toml` via `node src/sort-extensions.js` after `pnpm install`), NOT a tag/marketplace upload. |
| `helix-carve` | (config repo) | `0.1.0` | ◑ | `languages.toml` + grammar pin. **Tag `0.1.0` + GitHub release 2026-07-15** (config repo, nothing pulls it by tag; tagged for consistency). |
| `vim-carve` | (git plugin) | `0.1.0` | ◑ | Regex `syntax/carve.vim` + tree-sitter queries. **Tag `0.1.0` + GitHub release 2026-07-15** (installable by tag via vim-plug/lazy.nvim etc.). |
| `emacs-carve` | MELPA(?) | `0.1.0` | ◑ | `carve-mode` font-lock. **Tag `0.1.0` + GitHub release 2026-07-15** (enables MELPA-stable). MELPA listing status unverified. |
| `LSP-carve` | Package Control | untagged | ⬚ | **New 2026-07-20.** Sublime LSP client for `carve-lsp`, following the current sublimelsp convention (`LspPlugin` + `lsp_utils` `NodeManager`); the server is pinned in `language-server/package.json` and installed into plugin storage with a managed Node runtime, so users need no global Node. Brings diagnostics, code actions, hover, symbols, definition, references, rename, formatting, folding, completion. Needs `sublime-carve` installed for the `text.carve` selector. No tag, not on Package Control yet. |
| `sublime-carve` | Package Control | `0.1.1` | ✅ | `Carve.sublime-syntax`. **Live on Package Control**: channel PR [sublimehq/package_control_channel#9482](https://github.com/sublimehq/package_control_channel/pull/9482) **merged 2026-07-20** - normal Package Control install now works, no "Add Repository" step. Package Control reads git tags (`"tags": true`), no publish workflow. **Tag `0.1.1` + GitHub release 2026-07-19**: braced-only sup/sub (sublime#3), forced brace-emphasis family (#4), the highlight rule which had been missing entirely (#5), deflist terms + table alignment colons (#6). Syntax tests run in CI via `SublimeText/syntax-test-action`. |

## Integrations

| Repo | Package / Registry | Current | Pub | Notes |
|---|---|---|---|---|
| `wp-carve` | WP.org slug `carve-markup` | `0.1.2` | ✅ | **0.1.3 is prepared on `main` at `9fbcdbdf`, with its draft release pinned to that commit.** It consumes exact `@markup-carve/carve-grammars@0.1.3`; the complete JS/PHP/build/integration/Plugin Check matrix is green. WP.org remains live at 0.1.2 until publishing/deployment. |
| `shopware-carve` | Packagist + GH release ZIP + Shopware Store | **`0.1.1`** | ◑ | **Released 2026-08-10 at `62b559c3`; Packagist resolves that exact commit and the validated `ShopwareCarve-0.1.1.zip` is attached to the GitHub release.** Requires carve-php ^0.1.4, uses stable tagged tooling, and ships the YAML service configuration. Shopware Store upload was skipped because account secrets are not configured. |
| `laravel-carve` | Packagist `markup-carve/laravel-carve` | **`0.1.4`** | ✅ | **Released 2026-08-10 at `39a59950`; Packagist resolves that exact commit.** Requires carve-php ^0.1.4 and replaces the floating code-sniffer dependency with tagged ^0.6.0. The demo is green against this release. |
| `symfony-carve` | Packagist `markup-carve/symfony-carve` | **`0.1.3`** | ✅ | **Released 2026-08-10 at `42dc347d`; Packagist resolves that exact commit.** Requires carve-php ^0.1.4. The demo is green against this release. |
| `vite-plugin-carve` | npm `@markup-carve/vite-plugin-carve` | `0.1.0` (manifest) | ⬚ | No tag. |
| `astro-carve` | npm `@markup-carve/astro-carve` | `0.1.0` (manifest) | ⬚ | No tag. |
| `eleventy-carve` | npm `@markup-carve/eleventy-carve` | `0.1.0` (manifest) | ⬚ | Vendors carve-js. No tag. |
| `carve-wysiwyg` | npm `@markup-carve/carve-wysiwyg` (private) | `0.1.0` | ⬚ | Tiptap editor. The obsolete vendored grammar is removed; it now consumes exact published `@markup-carve/carve-grammars@0.1.3`. No tag. |
| `hugo-carve` | `pkg.go.dev` | untagged | ⬚ | Wraps carve-go (preprocessor - Hugo has no markup-plugin API). |
| `mkdocs-carve` | PyPI | (pyproject) | ⬚ | Wraps carve-py (floating `git+main`). Blocked on carve-py hitting PyPI. |
| `jekyll-carve` | RubyGems | untagged | ⬚ | Gem 404. Rides the `carve-lang` gem. |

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

## Open release work

1. **Core coordinated release** - ✅ DONE 2026-08-10: spec `0.1.2`, JS `0.1.3`, Rust `0.1.2`, PHP `0.1.4`; tags equal their release-time `main`, all are GitHub Latest, and all three registries are live.
2. **carve-grammars v0.1.3** - ✅ DONE 2026-08-10: tag/release/npm all resolve to `451b929e`; release CI and registry `gitHead` verified; issue #72 closed.
3. **Downstream release wave** - ✅ DONE 2026-08-10: tree-sitter `0.1.2`, LSP `v0.1.2`, Symfony `0.1.3`, and Laravel `0.1.4` are published and registry/tag verified; editor consumers and both framework demos are green. wp-carve `0.1.3` is fully prepared but intentionally remains a draft pending WP.org deployment.
4. **carve-py 0.1.0** - not on PyPI as `carve-lang`; blocks `mkdocs-carve`.
5. **carve-go v0.1.0** - ✅ DONE 2026-08-10: tag/release/Go proxy resolve to `95c16d60`; its WASI engine was rebuilt from carve-rs `1d788a73` and all 892 corpus documents pass. `carve-wasm` remains unpublished and needs its first npm publish.
6. **Deprecate unscoped `carve-grammars`** on npm (needs OTP).
7. **carve-hexapdf** - released on GitHub, not on RubyGems.
8. **Symbol downstream bumps (carve#258)** - carve-go is complete; carve-py, carve-rb, carve-wasm, the docs playground's vendored wasm, and the Tiptap serializer check remain.
9. **vscode-carve Marketplace + Open VSX publish** - tag/GitHub release done (vsix attached); needs `VSCE_PAT` + the `markup-carve` Marketplace publisher, and `OVSX_PAT` + a claimed Open VSX namespace. Then tag re-publishes automatically.
10. **zed-carve registry listing** - tag + GitHub release done; submission PR [zed-industries/extensions#6830](https://github.com/zed-industries/extensions/pull/6830) awaiting Zed-team review/merge.
11. ~~**sublime-carve Package Control listing**~~ - DONE: channel PR [sublimehq/package_control_channel#9482](https://github.com/sublimehq/package_control_channel/pull/9482) merged 2026-07-20; the package installs from Package Control normally at `0.1.1`.

---
*Updated 2026-08-10: completed carve-go v0.1.0 and registry-verified carve-php-media-embed 0.1.2 and shopware-carve 0.1.1 in addition to the core/downstream release chain; the Go proxy is live while pkg.go.dev indexing propagates, and the Shopware GitHub ZIP is validated and live while its Community Store upload remains pending credentials.*

*Last full audit 2026-07-14: every row re-verified against the actual tag/release and a live registry query (npm, crates.io, PyPI, RubyGems, Packagist, WP.org). Corrections made in this pass: `carve` is released (was listed `0.0.0`/unpublished); `carve-grammars` is now `@markup-carve/carve-grammars` 0.1.2 (was "leave it unscoped"); the `carve` crate name is NOT free (was "appears free"); `wp-carve` IS live on WP.org 0.1.2 (was "unverified"); `carve-rs` release is a draft with no tag (was implied ready).*
