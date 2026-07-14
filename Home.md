# Version Map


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
| `carve-js` | npm `@markup-carve/carve` | TS | `0.1.0` | `0.1.0` | ✅ | **published `@markup-carve/carve@0.1.0` 2026-07-14** via `NPM_TOKEN` (OIDC couldn't bootstrap a brand-new scope — see Special cases). |
| `carve-rs` | crates.io `carve` | Rust | `0.1.0` | `0.1.0` | ⬚ | crate name appears free; `cargo publish`. |
| `carve-php` | Packagist `markup-carve/carve-php` | PHP | `0.1.2` | `0.1.0`+ | ✅ | **published on Packagist (0.1.2).** Tag-driven; has advanced by patches ahead of js/rs (allowed - patches are per-repo). |

## Bindings (track core feature set, own cadence)

| Repo | Package / Registry | Lang | Current | Target 0.1 | Pub | Notes |
|---|---|---|---|---|---|---|
| `carve-py` | PyPI `carve-lang` | PyO3 | `0.1.0` | `0.1.0` | ⬚ | renamed → `carve-lang` (import stays `carve`). **Not yet on PyPI** (`carve-lang` 404). Ready to publish. |
| `carve-rb` | RubyGems `carve-lang` | magnus | `0.1.0` | `0.1.0` | ✅ | **published on RubyGems as `carve-lang` (0.1.0);** `require "carve"` unchanged. |
| `carve-go` | `pkg.go.dev/.../carve-go` | Go | git-tag | `0.1.0` | ⬚ | tag `v0.1.0`; Go proxy auto-indexes. embeds carve-rs wasm. |
| `carve-wasm` | npm `@markup-carve/carve-wasm` | Rust→wasm | `0.1.0` | `0.1.0` | ⬚ | needs a `wasm-pack build` + publish workflow; README is a stub. |

## Libraries

| Repo | Package / Registry | Lang | Current | Target 0.1 | Pub | Notes |
|---|---|---|---|---|---|---|
| `carve-components` | npm `carve-components` | React/Vue | `0.1.0` | `0.1.0` | ⬚ | `file:` dep + LICENSE fix in flight. consider `@markup-carve/` scope. |
| `carve-grammars` | npm `carve-grammars` (unscoped) | Prism/hljs/tiptap | `0.1.1` | `0.1.0` | ✅ | **published `carve-grammars@0.1.1`** — but **unscoped, under the personal `dereuromark` account**, not `@markup-carve/*`. Naming inconsistency; see Special cases. |
| `carve-lsp` | npm `@markup-carve/carve-lsp`(?) | TS | `0.1.0` | `0.1.0` | ⬚ | language server. |
| `carve-php-media-embed` | Packagist `markup-carve/carve-php-media-embed` | PHP | `0.1.1` | — | ✅ | **published on Packagist (0.1.1).** New library; not in the original map. |
| `carve-hexapdf` | RubyGems (unpublished) | Ruby | `0.1.0` | — | ⬚ | GH release `v0.1.0`; **not on RubyGems.** Carve → PDF via HexaPDF. New; not in original map. |

## Editors

| Repo | Marketplace | Current | Target 0.1 | Pub | Notes |
|---|---|---|---|---|---|
| `intellij-carve` | JetBrains | **`0.1.2`** | (own cadence) | ✅ | **published 0.1.0 + 0.1.1 + 0.1.2** — the per-repo-patch precedent. |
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
| `symfony-carve` | Packagist `markup-carve/symfony-carve` | `0.1.1` | `0.1.0` | ✅ | **published on Packagist (0.1.1).** Wraps carve-php. |
| `laravel-carve` | Packagist `markup-carve/laravel-carve` | `0.1.2` | — | ✅ | **published on Packagist (0.1.2).** Wraps carve-php. New; not in original map. |
| `shopware-carve` | Packagist `markup-carve/shopware-carve` / GH release ZIP / Shopware Store | `0.1.0` | `0.1.0` | ✅ | **Packagist (0.1.0) + GitHub release + `ShopwareCarve-0.1.0.zip` published 2026-07-14.** Shopware Store upload still pending (needs account secrets). Needed carve-js on npm first. |
| `wp-carve` | WP.org (slug `carve-markup`) | `0.1.2` | `0.1.0` | ⬚ | **GH releases through `0.1.2` (+ `0.1.3` draft);** WP.org publish status unverified. Version in plugin header. |
| `jekyll-carve` | RubyGems | gemspec | `0.1.0` | ⬚ | |

## Not tagged / released

`awesome-carve` (curated link list), `symfony-carve-demo` and `laravel-carve-demo` (demo apps), `.github` (org meta), `carve-bench` (internal benchmarks).

## Registry name collisions (PyPI / RubyGems)

`carve` is already taken on **both** PyPI (an unrelated nested-data package) and RubyGems (an unrelated gem). The bindings need a distinct *distribution* name; the *import/require* name can stay `carve` (dist name != import name).

Availability checked 2026-06-27:

| Candidate | PyPI | RubyGems | Note |
|---|---|---|---|
| `carve` | ❌ taken | ❌ taken | — |
| **`carve-lang`** | ✅ free | ✅ free | **recommended** — descriptive, consistent on both |
| `markup-carve` | ✅ free | ✅ free | matches the GitHub org |
| `carve-markup` | ✅ free | ✅ free | descriptive |
| `carvelang` | ✅ free | ✅ free | compact |
| `pycarve` | ✅ free | — | PyPI-idiomatic fallback |
| `carve-py` | ✅ free | — | PyPI-idiomatic fallback |
| `carve-rb` / `carve-ruby` / `rcarve` | — | ✅ free | RubyGems-idiomatic fallbacks |
| `carveml` | ✅ free | ✅ free | avoid — reads as "carve ML" |

Done: carve-py `pyproject.toml` `name` and carve-rb gemspec `spec.name` are now `carve-lang` (import/require stays `carve`); ready to publish under that name.

## Special cases (release gotchas)

Hard-won during the first publishes. Read before tagging anything.

### npm scoping and first publish

- **Core JS package is scoped: `@markup-carve/carve`** (org `markup-carve` is owned on npm). The org *name* reads as "not available" in npm's signup suggestion box, but the org exists and publishing under the scope works.
- **`carve-grammars` is UNSCOPED, under the personal `dereuromark` account** — inconsistent with the scoped `@markup-carve/carve`. It is already published (`0.1.1`) and consumed (docs shiki kit), so renaming it is a breaking change; leave it. **Convention going forward: new npm packages publish under `@markup-carve/*`.** Optionally later publish `@markup-carve/grammars` and `npm deprecate carve-grammars` pointing at it.
- **OIDC Trusted Publishing cannot bootstrap a brand-new scoped package.** The first `npm publish` of a name that does not yet exist fails with `404 PUT …/@markup-carve/<pkg>` under OIDC. **Use a classic `NPM_TOKEN` for the first publish** (granular token, read+write on the `@markup-carve` scope, set as a repo secret; publish step uses `NODE_AUTH_TOKEN`). Switch back to OIDC for later releases once the package exists. Note: a granular token can only be scoped to the **scope** for a not-yet-existing package, not to the (nonexistent) package name.

### Release ordering (dependency chain)

- **Consumers that bundle carve-js at build time must have `@markup-carve/carve` on npm first.** `shopware-carve` (admin live preview), `eleventy-carve`, `carve-wysiwyg`, etc. run `npm install` during their build/package step; if carve-js is not on npm, that step 404s. **Publish carve-js before any JS-consuming integration.**

### GitHub release body / deploy

- **Keep release notes in the repo, not only on the release object.** e.g. `.github/release-notes/<version>.md` fed to `softprops/action-gh-release` via `body_path`. A deleted or rebuilt release then loses nothing, and a bare tag yields a fully-populated release. (Pattern documented in `shopware-carve/RELEASING.md`.)
- **The tag drives the deploy, so the notes must exist before/at tag time.** `softprops` attaches the ZIP to an existing release for the tag and preserves its body; if none exists it creates an empty one.
- **Never `gh release delete` mid-flow.** Fix and re-run (`gh run rerun <id>`). A re-run replays the workflow **as of the tagged commit** — if the fix landed after the tag, move the tag (`git push origin :refs/tags/X.Y.Z`, re-tag on updated `main`, push).

### Shopware-specific

- `shopware-cli extension validate` requires `composer.json` `extra.description` (en-GB **and** de-DE) to be **150-185 characters**.
- Store upload needs `CHANGELOG_en-GB.md` in store format (`# X.Y.Z` headings) inside the ZIP.
- The ZIP is built by `shopware-cli extension zip`; its contents are controlled by **`.sw-zip-blacklist`**, NOT by `.gitattributes export-ignore` (that only affects the Composer/Packagist tarball).
- The `version` field in `composer.json` is the plugin version Shopware reads (unlike plain Composer libs where the git tag drives it).

---
*Generated 2026-06-27; last full audit 2026-07-14 - reconciled every repo against its actual latest tag/release + registry status. Newly reflected: carve-js (npm), carve-rb (RubyGems carve-lang), carve-php 0.1.2, symfony-carve 0.1.1, intellij-carve 0.1.2, wp-carve 0.1.2, shopware-carve 0.1.0, carve-grammars 0.1.1; added carve-php-media-embed, laravel-carve, carve-hexapdf; Special cases section added. Update the Current column as repos tag/publish; the policy above means a repo's Current can advance (patches) without touching the others.*
