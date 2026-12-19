# Dependency Map

Every dependency one `markup-carve` repo declares on another, read from the manifests rather than from prose, with what the pin actually resolves to.

**Generated - do not edit by hand.** `node tools/dependency-map.mjs` in the `carve` repo. The narrative half of the ecosystem lives on [Home](Home), which is hand-written on purpose; this page is only the part a machine can re-derive.

Read 75 repositories, 142 edges, from each repository's default branch.

## Release order

The graphs further down show every edge, which is what makes them complete and what makes them hard to read as an ORDER. This is the same data layered: a repo may be released once everything it depends on has been.

Within a stage there is no order - those repos do not depend on each other, so they go in parallel or not at all. Across stages the order binds: releasing against an unreleased dependency ships a build no release names. The trailing count is commits past that repo's own latest tag, so it says a release is possible, not that one is warranted - the CHANGELOG says that.

```text
STAGE 0  the spec - everything downstream verifies against it
  carve                    0.2.3      +2

STAGE 1  everything that pins only the spec
  cakephp-carve            0.2.1      +1
  carve-js                 0.2.3      +2
  carve-php-chat           0.2.1
  carve-php-media-embed    0.2.1
  carve-py                 v0.2.3  ~ carve
  carve-rb                 v0.2.2     +2  ~ carve
  carve-wasm               v0.2.2     +2  ~ carve, carve-rb
  docling-carve            0.2.1      +3
  echo-carve               UNRELEASED
  laravel-carve            0.2.3      +2  ~ carve
  midy-carve               UNRELEASED
  shopware-carve           0.2.1      +1  ~ carve
  symfony-carve            0.2.1      +3  ~ carve
  tempest-carve            0.2.1      +5
  zed-carve                v0.2.3

STAGE 2
  from carve-js
    ├── carve-compat             UNRELEASED
    ├── carve-components         0.2.1
    ├── carve-css                0.2.2  ~ carve
    ├── carve-latex              0.2.3
    ├── carve-lsp                v0.2.2     +1
    ├── carve-mcp                0.2.2      +4
    ├── carve-okf                0.2.2
    ├── homebrew-carve           0.2.1      +2
    ├── unified-carve            UNRELEASED   <- carve-js (unified-carve#13 pending)
    ├── vite-plugin-carve        0.2.0      +6
    └── webpack-loader-carve     0.2.1      +3
  several hubs
    ├── carve-hexapdf            v0.2.2  <- carve-rb
    ├── jekyll-carve             v0.2.1  <- carve-rb
    ├── mkdocs-carve             0.2.2  <- carve-py
    └── pdf-to-carve             v0.2.3  <- carve-py

STAGE 3
  carve                    0.2.3      +2  <- carve-lsp, carve-rs  ~ carve-php
  carve-pdf                0.2.2      +1  <- carve-css
  sublime-carve-lsp        0.2.2  <- carve-lsp  ~ carve-js

STAGE 4
  carve-ast2-lab           UNRELEASED  <- carve, carve-js
  carve-conformance        UNRELEASED  <- carve, carve-js
  carve-grammars           v0.2.8     +22  <- carve, carve-js
  carve-proofs             UNRELEASED  <- carve, carve-js
  carve-skill              0.2.2      +1  <- carve, carve-js
  pandoc-carve             0.2.2      +2  <- carve, carve-js

STAGE 5
  astro-carve              0.2.2      +2  <- carve-grammars, carve-js
  browser-carve            0.2.1  <- carve-grammars, carve-js
  carve-press              v0.2.2     +3  <- carve-grammars, carve-js  ~ carve
  carve-wysiwyg            UNRELEASED   <- carve-grammars (carve-wysiwyg#113 pending)  <- carve-grammars, carve-js
  docusaurus-carve         0.2.1      +2  <- carve-grammars, carve-js
  eleventy-carve           0.2.2      +1  <- carve-grammars, carve-js
  emacs-carve              0.2.1      +6  <- carve-grammars
  highlightjs-carve        0.2.2  <- carve-grammars
  intellij-carve           0.2.2      +4  <- carve, carve-css, carve-grammars, carve-js, carve-lsp
  obsidian-carve           0.2.7  <- carve-grammars, carve-js, carve-lsp
  orca-carve               v0.2.1       <- carve-js (.carve-deps.json), carve-css (.carve-deps.json), carve-grammars (.carve-deps.json)  <- carve-css, carve-grammars, carve-js
  pygments-carve           0.2.2      +1  <- carve, carve-grammars
  reveal-carve             0.2.2      +2  <- carve-grammars, carve-js
  vscode-carve             v0.2.3     +3  <- carve, carve-grammars, carve-js, carve-lsp
  wp-carve                 0.2.3      +5  <- carve-php (wp-carve#282 pending), carve-php-media-embed (wp-carve#282 pending), carve-js (wp-carve#282 pending), carve-grammars (wp-carve#282 pending)  <- carve-grammars, carve-js, carve-php, carve-php-media-embed  ~ carve

STAGE 6
  zensical-carve           0.2.2  <- carve-py, pygments-carve

NOTHING DECLARED, BUT CI NAMES ONE  coupling rather than containment
  carve-go                 v0.2.3  ~ carve, carve-rs
  carve-rs                 0.2.3      +2  ~ carve
  helix-carve              0.2.1  ~ tree-sitter-carve
  hugo-carve               v0.2.1  ~ carve, carve-go, carve-rs
  rouge-carve              0.2.1  ~ carve

NOTHING FOUND EITHER WAY  release whenever, in any order
  carve-php                0.2.3      +1
  carve-sile               UNRELEASED
  kate-carve               0.2.1      +5
  sublime-carve            0.2.1      +5
  tempest-highlight-carve  0.2.1      +3
  tree-sitter-carve        0.2.1      +2
  vim-carve                0.2.1      +4

NOT A RELEASE ARTIFACT  listed so an omission cannot pass for a broken query
  .github, awesome-carve, carve-bench, laravel-carve-demo, pandoc-format-fidelity, symfony-carve-demo, tempest-carve-demo, zensical-carve-demo
```

A `~` marks a dependency no manifest declares, read out of the repo's own CI: a vendored grammar or an embedded engine build is usually checked against its source by a workflow, and that checkout names it. It is coupling rather than containment - a manifest pin says this build CONTAINS that version, a workflow checkout says the two are TESTED together - so it never decides a stage, and a vendored file with no CI check on it stays invisible.

The spec's own devDependencies are left out of the layering: `carve` dev-depends on its engines to render its own corpus and they submodule the spec back, which is a verification cycle rather than a build dependency. It does mean a spec cut wants the engine pin bumped first, and an engine cut wants its spec submodule current.

## What the verdicts mean

| | Meaning |
|---|---|
| ✅ released | The pin names a tag, and it is the latest release. |
| 🟡 older release | A real release, but not the newest one. Often deliberate. |
| 🟦 range | A registry range. Floats to whatever resolves at install time. |
| 🟠 unpinned | A branch name, or no ref at all. Whatever that branch says today. |
| 🟠 unpinned-vendor | A vendored header names a branch or no commit. |
| 🔴 not a release | A commit that was never tagged. The build ships something no release names. |
| ⬚ local | A path dependency. Pins nothing, and is fine inside one checkout. |
| 🔗 undeclared | No manifest declares it; the repo's own CI checks the target out. Coupling rather than containment, and it pins nothing by construction. |

🔴 not a release 15 · 🟠 unpinned 1 · 🟠 unpinned-vendor 1 · 🟡 older release 30 · 🟦 range 32 · 🔗 undeclared 26 · ✅ released 37

## The spine

Arrows point from a dependency to what uses it, so the spec is on the left and everything it feeds fans right. A node is painted by the worst pin pointing OUT of it.

```mermaid
flowchart LR
  subgraph Spec["Spec"]
    carve["carve"]
  end
  subgraph Engines["Engines"]
    carve_js["carve-js"]
    carve_rs["carve-rs"]
    carve_php["carve-php"]
  end
  subgraph Bindings["Bindings"]
    carve_py["carve-py"]
    carve_rb["carve-rb"]
    carve_go["carve-go"]
    carve_wasm["carve-wasm"]
  end
  subgraph Shared_libraries["Shared libraries"]
    carve_grammars["carve-grammars"]
    carve_lsp["carve-lsp"]
    carve_components["carve-components"]
  end
  carve_lsp -->|"0.2.2"| carve
  carve_js -->|"0.2.2"| carve
  carve_grammars -->|"0.2.6"| carve
  carve_rs -->|"package = carve…"| carve
  carve_php -->|"?"| carve
  carve -->|"0.2.3"| carve_js
  carve -->|"?"| carve_rs
  carve_rs -->|"0.2.3"| carve_wasm
  carve_rb -->|"?"| carve_wasm
  carve -->|"?"| carve_wasm
  carve -->|"0.2.3"| carve_lsp
  carve_js -->|"0.2.3"| carve_lsp
  carve -->|"0.2.2"| carve_grammars
  carve_js -->|"0.2.2"| carve_grammars
  carve_js -->|"^0.2.1"| carve_components
  carve_rs -->|"0.2.3"| carve_py
  carve -->|"?"| carve_py
  carve_rs -->|"?"| carve_go
  carve -->|"?"| carve_go
  carve_rs -->|"0.2.3"| carve_rb
  carve -->|"?"| carve_rb
  classDef ok fill:#d7f5dd,stroke:#2a7d4f,color:#0b3d22
  classDef old fill:#fdf3c8,stroke:#a07c17,color:#4a3a06
  classDef range fill:#e6eefc,stroke:#3b6ea5,color:#12304f
  classDef loose fill:#fde6cf,stroke:#a35d17,color:#4a2906
  classDef bad fill:#fbdcdc,stroke:#a72020,color:#4a0d0d
  class carve old
  class carve_js ok
  class carve_rs undefined
  class carve_wasm undefined
  class carve_lsp ok
  class carve_grammars old
  class carve_components range
  class carve_py undefined
  class carve_go undefined
  class carve_rb undefined
```

## Everything else, one fan per hub

Nineteen repos pin carve-js and eleven pin the spec, so one picture of all of them is a funnel rather than a tree. Split by what they pin, each consumer sits beside it.

```mermaid
flowchart LR
  subgraph fan_carve_js["uses carve-js"]
    carve_js(["carve-js"])
    carve_js__vite_plugin_carve["vite-plugin-carve"]
    carve_js__vscode_carve["vscode-carve"]
    carve_js__wp_carve["wp-carve"]
    carve_js__wp_carve["wp-carve"]
    carve_js__intellij_carve["intellij-carve"]
    carve_js__carve_wysiwyg["carve-wysiwyg"]
    carve_js__eleventy_carve["eleventy-carve"]
    carve_js__astro_carve["astro-carve"]
    carve_js__carve_bench["carve-bench"]
    carve_js__carve_skill["carve-skill"]
    carve_js__pandoc_carve["pandoc-carve"]
    carve_js__sublime_carve_lsp["sublime-carve-lsp"]
    carve_js__carve_press["carve-press"]
    carve_js__homebrew_carve["homebrew-carve"]
    carve_js__webpack_loader_carve["webpack-loader-carve"]
    carve_js__docusaurus_carve["docusaurus-carve"]
    carve_js__obsidian_carve["obsidian-carve"]
    carve_js__carve_css["carve-css"]
    carve_js__carve_mcp["carve-mcp"]
    carve_js__carve_latex["carve-latex"]
    carve_js__carve_okf["carve-okf"]
    carve_js__reveal_carve["reveal-carve"]
    carve_js__reveal_carve["reveal-carve"]
    carve_js__carve_proofs["carve-proofs"]
    carve_js__carve_proofs["carve-proofs"]
    carve_js__carve_proofs["carve-proofs"]
    carve_js__carve_proofs["carve-proofs"]
    carve_js__carve_compat["carve-compat"]
    carve_js__carve_conformance["carve-conformance"]
    carve_js__carve_conformance["carve-conformance"]
    carve_js__carve_conformance["carve-conformance"]
    carve_js__carve_conformance["carve-conformance"]
    carve_js__carve_conformance["carve-conformance"]
    carve_js__carve_conformance["carve-conformance"]
    carve_js__carve_ast2_lab["carve-ast2-lab"]
    carve_js__unified_carve["unified-carve"]
    carve_js__unified_carve["unified-carve"]
    carve_js__orca_carve["orca-carve"]
    carve_js__browser_carve["browser-carve"]
  end
  carve_js -->|"^0.2.3"| carve_js__vite_plugin_carve
  carve_js -->|"0.2.3"| carve_js__vscode_carve
  carve_js -->|"0.2.3"| carve_js__wp_carve
  carve_js -->|"pending #282"| carve_js__wp_carve
  carve_js -->|"156446da"| carve_js__intellij_carve
  carve_js -->|"0.2.2"| carve_js__carve_wysiwyg
  carve_js -->|"0.2.3"| carve_js__eleventy_carve
  carve_js -->|"0.2.3"| carve_js__astro_carve
  carve_js -->|"0.2.2"| carve_js__carve_bench
  carve_js -->|"0.2.3"| carve_js__carve_skill
  carve_js -->|"^0.2.2"| carve_js__pandoc_carve
  carve_js -->|"?"| carve_js__sublime_carve_lsp
  carve_js -->|"0.2.3"| carve_js__carve_press
  carve_js -->|"0.2.2"| carve_js__homebrew_carve
  carve_js -->|"^0.2.3"| carve_js__webpack_loader_carve
  carve_js -->|"0.2.3"| carve_js__docusaurus_carve
  carve_js -->|"0.2.2"| carve_js__obsidian_carve
  carve_js -->|"0.2.2"| carve_js__carve_css
  carve_js -->|"0.2.3"| carve_js__carve_mcp
  carve_js -->|"0.2.2"| carve_js__carve_latex
  carve_js -->|"0.2.2"| carve_js__carve_okf
  carve_js -->|"0.2.3"| carve_js__reveal_carve
  carve_js -->|"^0.2"| carve_js__reveal_carve
  carve_js -->|"c5df77f6"| carve_js__carve_proofs
  carve_js -->|"6d02fa70"| carve_js__carve_proofs
  carve_js -->|"8fe00fd6"| carve_js__carve_proofs
  carve_js -->|"5001ebb0"| carve_js__carve_proofs
  carve_js -->|"00fed5fe"| carve_js__carve_compat
  carve_js -->|"0.1.16"| carve_js__carve_conformance
  carve_js -->|"0.2.2"| carve_js__carve_conformance
  carve_js -->|"c5df77f6"| carve_js__carve_conformance
  carve_js -->|"6d02fa70"| carve_js__carve_conformance
  carve_js -->|"a01cf96a"| carve_js__carve_conformance
  carve_js -->|"5001ebb0"| carve_js__carve_conformance
  carve_js -->|"0.1.14"| carve_js__carve_ast2_lab
  carve_js -->|"0.2.1"| carve_js__unified_carve
  carve_js -->|"pending #13"| carve_js__unified_carve
  carve_js -->|"vendored"| carve_js__orca_carve
  carve_js -->|"^0.2.1"| carve_js__browser_carve
  subgraph fan_carve_grammars["uses carve-grammars"]
    carve_grammars(["carve-grammars"])
    carve_grammars__vscode_carve["vscode-carve"]
    carve_grammars__wp_carve["wp-carve"]
    carve_grammars__wp_carve["wp-carve"]
    carve_grammars__intellij_carve["intellij-carve"]
    carve_grammars__carve_wysiwyg["carve-wysiwyg"]
    carve_grammars__carve_wysiwyg["carve-wysiwyg"]
    carve_grammars__eleventy_carve["eleventy-carve"]
    carve_grammars__eleventy_carve["eleventy-carve"]
    carve_grammars__astro_carve["astro-carve"]
    carve_grammars__carve_press["carve-press"]
    carve_grammars__docusaurus_carve["docusaurus-carve"]
    carve_grammars__obsidian_carve["obsidian-carve"]
    carve_grammars__obsidian_carve["obsidian-carve"]
    carve_grammars__highlightjs_carve["highlightjs-carve"]
    carve_grammars__pygments_carve["pygments-carve"]
    carve_grammars__reveal_carve["reveal-carve"]
    carve_grammars__orca_carve["orca-carve"]
    carve_grammars__browser_carve["browser-carve"]
    carve_grammars__emacs_carve["emacs-carve"]
  end
  carve_grammars -->|"0.2.8"| carve_grammars__vscode_carve
  carve_grammars -->|"0.2.8"| carve_grammars__wp_carve
  carve_grammars -->|"pending #282"| carve_grammars__wp_carve
  carve_grammars -->|"v0.2.5"| carve_grammars__intellij_carve
  carve_grammars -->|"0.2.5"| carve_grammars__carve_wysiwyg
  carve_grammars -->|"pending #113"| carve_grammars__carve_wysiwyg
  carve_grammars -->|"^0.2.8"| carve_grammars__eleventy_carve
  carve_grammars -->|"^0.2.5"| carve_grammars__eleventy_carve
  carve_grammars -->|"0.2.8"| carve_grammars__astro_carve
  carve_grammars -->|"0.2.5"| carve_grammars__carve_press
  carve_grammars -->|"0.2.8"| carve_grammars__docusaurus_carve
  carve_grammars -->|"0.2.5"| carve_grammars__obsidian_carve
  carve_grammars -->|"carve-grammars"| carve_grammars__obsidian_carve
  carve_grammars -->|"0.2.5"| carve_grammars__highlightjs_carve
  carve_grammars -->|"v0.2.5"| carve_grammars__pygments_carve
  carve_grammars -->|"^0.2.5"| carve_grammars__reveal_carve
  carve_grammars -->|"vendored"| carve_grammars__orca_carve
  carve_grammars -->|"^0.2.2"| carve_grammars__browser_carve
  carve_grammars -->|"?"| carve_grammars__emacs_carve
  subgraph fan_carve["uses carve"]
    carve(["carve"])
    carve__vscode_carve["vscode-carve"]
    carve__wp_carve["wp-carve"]
    carve__intellij_carve["intellij-carve"]
    carve__symfony_carve["symfony-carve"]
    carve__hugo_carve["hugo-carve"]
    carve__shopware_carve["shopware-carve"]
    carve__laravel_carve["laravel-carve"]
    carve__carve_skill["carve-skill"]
    carve__pandoc_carve["pandoc-carve"]
    carve__carve_press["carve-press"]
    carve__carve_css["carve-css"]
    carve__pygments_carve["pygments-carve"]
    carve__rouge_carve["rouge-carve"]
    carve__carve_proofs["carve-proofs"]
    carve__carve_conformance["carve-conformance"]
    carve__carve_conformance["carve-conformance"]
    carve__carve_ast2_lab["carve-ast2-lab"]
  end
  carve -->|"0.2.3"| carve__vscode_carve
  carve -->|"?"| carve__wp_carve
  carve -->|"0.2.3"| carve__intellij_carve
  carve -->|"?"| carve__symfony_carve
  carve -->|"?"| carve__hugo_carve
  carve -->|"?"| carve__shopware_carve
  carve -->|"?"| carve__laravel_carve
  carve -->|"0.2.3"| carve__carve_skill
  carve -->|"0.2.2"| carve__pandoc_carve
  carve -->|"?"| carve__carve_press
  carve -->|"?"| carve__carve_css
  carve -->|"0.2.2"| carve__pygments_carve
  carve -->|"?"| carve__rouge_carve
  carve -->|"d20ebd94"| carve__carve_proofs
  carve -->|"d20ebd94"| carve__carve_conformance
  carve -->|"0.2.2"| carve__carve_conformance
  carve -->|"2d8e545e"| carve__carve_ast2_lab
  subgraph fan_carve_php["uses carve-php"]
    carve_php(["carve-php"])
    carve_php__wp_carve["wp-carve"]
    carve_php__wp_carve["wp-carve"]
    carve_php__symfony_carve["symfony-carve"]
    carve_php__symfony_carve_demo["symfony-carve-demo"]
    carve_php__shopware_carve["shopware-carve"]
    carve_php__carve_bench["carve-bench"]
    carve_php__carve_php_media_embed["carve-php-media-embed"]
    carve_php__laravel_carve["laravel-carve"]
    carve_php__laravel_carve_demo["laravel-carve-demo"]
    carve_php__carve_php_chat["carve-php-chat"]
    carve_php__tempest_carve["tempest-carve"]
    carve_php__tempest_carve_demo["tempest-carve-demo"]
    carve_php__cakephp_carve["cakephp-carve"]
    carve_php__midy_carve["midy-carve"]
  end
  carve_php -->|"0.2.3"| carve_php__wp_carve
  carve_php -->|"pending #282"| carve_php__wp_carve
  carve_php -->|"^0.2.3"| carve_php__symfony_carve
  carve_php -->|"^0.2.2"| carve_php__symfony_carve_demo
  carve_php -->|"^0.2.3"| carve_php__shopware_carve
  carve_php -->|"?"| carve_php__carve_bench
  carve_php -->|"^0.2.1"| carve_php__carve_php_media_embed
  carve_php -->|"^0.2.3"| carve_php__laravel_carve
  carve_php -->|"^0.2.2"| carve_php__laravel_carve_demo
  carve_php -->|"^0.2.1"| carve_php__carve_php_chat
  carve_php -->|"^0.2.3"| carve_php__tempest_carve
  carve_php -->|"^0.2.2"| carve_php__tempest_carve_demo
  carve_php -->|"^0.2.3"| carve_php__cakephp_carve
  carve_php -->|"^0.2.1"| carve_php__midy_carve
  subgraph fan_carve_rs["uses carve-rs"]
    carve_rs(["carve-rs"])
    carve_rs__hugo_carve["hugo-carve"]
    carve_rs__carve_bench["carve-bench"]
    carve_rs__carve_bench["carve-bench"]
    carve_rs__homebrew_carve["homebrew-carve"]
    carve_rs__carve_mcp["carve-mcp"]
    carve_rs__echo_carve["echo-carve"]
    carve_rs__docling_carve["docling-carve"]
  end
  carve_rs -->|"?"| carve_rs__hugo_carve
  carve_rs -->|"0.1.14"| carve_rs__carve_bench
  carve_rs -->|"package = carve…"| carve_rs__carve_bench
  carve_rs -->|"0.2.3"| carve_rs__homebrew_carve
  carve_rs -->|"0.2.3"| carve_rs__carve_mcp
  carve_rs -->|"0.2.1"| carve_rs__echo_carve
  carve_rs -->|"0.2.3"| carve_rs__docling_carve
  subgraph fan_carve_lsp["uses carve-lsp"]
    carve_lsp(["carve-lsp"])
    carve_lsp__vscode_carve["vscode-carve"]
    carve_lsp__intellij_carve["intellij-carve"]
    carve_lsp__intellij_carve["intellij-carve"]
    carve_lsp__sublime_carve_lsp["sublime-carve-lsp"]
    carve_lsp__obsidian_carve["obsidian-carve"]
  end
  carve_lsp -->|"0.2.2"| carve_lsp__vscode_carve
  carve_lsp -->|"0.2.2"| carve_lsp__intellij_carve
  carve_lsp -->|"d28a3e5b"| carve_lsp__intellij_carve
  carve_lsp -->|"0.2.2"| carve_lsp__sublime_carve_lsp
  carve_lsp -->|"0.2.2"| carve_lsp__obsidian_carve
  subgraph fan_carve_py["uses carve-py"]
    carve_py(["carve-py"])
    carve_py__mkdocs_carve["mkdocs-carve"]
    carve_py__pdf_to_carve["pdf-to-carve"]
    carve_py__zensical_carve["zensical-carve"]
    carve_py__zensical_carve_demo["zensical-carve-demo"]
  end
  carve_py -->|"=0.2.1,0.3.0"| carve_py__mkdocs_carve
  carve_py -->|"0.2.2"| carve_py__pdf_to_carve
  carve_py -->|"=0.2.1,0.3.0"| carve_py__zensical_carve
  carve_py -->|"0.2.1"| carve_py__zensical_carve_demo
  subgraph fan_carve_css["uses carve-css"]
    carve_css(["carve-css"])
    carve_css__intellij_carve["intellij-carve"]
    carve_css__carve_pdf["carve-pdf"]
    carve_css__orca_carve["orca-carve"]
  end
  carve_css -->|"c30d4270"| carve_css__intellij_carve
  carve_css -->|"0.2.2"| carve_css__carve_pdf
  carve_css -->|"vendored"| carve_css__orca_carve
  subgraph fan_tree_sitter_carve["uses tree-sitter-carve"]
    tree_sitter_carve(["tree-sitter-carve"])
    tree_sitter_carve__zed_carve["zed-carve"]
    tree_sitter_carve__helix_carve["helix-carve"]
  end
  tree_sitter_carve -->|"https://github.…"| tree_sitter_carve__zed_carve
  tree_sitter_carve -->|"?"| tree_sitter_carve__helix_carve
  subgraph fan_carve_php_media_embed["uses carve-php-media-embed"]
    carve_php_media_embed(["carve-php-media-embed"])
    carve_php_media_embed__wp_carve["wp-carve"]
    carve_php_media_embed__wp_carve["wp-carve"]
  end
  carve_php_media_embed -->|"0.2.1"| carve_php_media_embed__wp_carve
  carve_php_media_embed -->|"pending #282"| carve_php_media_embed__wp_carve
  subgraph fan_carve_rb["uses carve-rb"]
    carve_rb(["carve-rb"])
    carve_rb__jekyll_carve["jekyll-carve"]
    carve_rb__carve_hexapdf["carve-hexapdf"]
  end
  carve_rb -->|"= 0.2.1"| carve_rb__jekyll_carve
  carve_rb -->|"= 0.2.1"| carve_rb__carve_hexapdf
  subgraph fan_pygments_carve["uses pygments-carve"]
    pygments_carve(["pygments-carve"])
    pygments_carve__zensical_carve["zensical-carve"]
    pygments_carve__zensical_carve_demo["zensical-carve-demo"]
  end
  pygments_carve -->|"=0.2.1,0.3"| pygments_carve__zensical_carve
  pygments_carve -->|"0.2.1"| pygments_carve__zensical_carve_demo
  subgraph fan_carve_bench["uses carve-bench"]
    carve_bench(["carve-bench"])
    carve_bench__carve["carve"]
  end
  carve_bench -->|"?"| carve_bench__carve
  subgraph fan_symfony_carve["uses symfony-carve"]
    symfony_carve(["symfony-carve"])
    symfony_carve__symfony_carve_demo["symfony-carve-demo"]
  end
  symfony_carve -->|"^0.2.1"| symfony_carve__symfony_carve_demo
  subgraph fan_carve_go["uses carve-go"]
    carve_go(["carve-go"])
    carve_go__hugo_carve["hugo-carve"]
  end
  carve_go -->|"?"| carve_go__hugo_carve
  subgraph fan_laravel_carve["uses laravel-carve"]
    laravel_carve(["laravel-carve"])
    laravel_carve__laravel_carve_demo["laravel-carve-demo"]
  end
  laravel_carve -->|"^0.2.2"| laravel_carve__laravel_carve_demo
  subgraph fan_zensical_carve["uses zensical-carve"]
    zensical_carve(["zensical-carve"])
    zensical_carve__zensical_carve_demo["zensical-carve-demo"]
  end
  zensical_carve -->|"0.2.2"| zensical_carve__zensical_carve_demo
  classDef ok fill:#d7f5dd,stroke:#2a7d4f,color:#0b3d22
  classDef old fill:#fdf3c8,stroke:#a07c17,color:#4a3a06
  classDef range fill:#e6eefc,stroke:#3b6ea5,color:#12304f
  classDef loose fill:#fde6cf,stroke:#a35d17,color:#4a2906
  classDef bad fill:#fbdcdc,stroke:#a72020,color:#4a0d0d
  class carve_js__vite_plugin_carve range
  class carve_js__vscode_carve ok
  class carve_js__wp_carve bad
  class carve_js__intellij_carve ok
  class carve_js__carve_wysiwyg old
  class carve_js__eleventy_carve ok
  class carve_js__astro_carve ok
  class carve_js__carve_bench old
  class carve_js__carve_skill ok
  class carve_js__pandoc_carve range
  class carve_js__sublime_carve_lsp undefined
  class carve_js__carve_press ok
  class carve_js__homebrew_carve old
  class carve_js__webpack_loader_carve range
  class carve_js__docusaurus_carve ok
  class carve_js__obsidian_carve old
  class carve_js__carve_css old
  class carve_js__carve_mcp ok
  class carve_js__carve_latex old
  class carve_js__carve_okf old
  class carve_js__reveal_carve range
  class carve_js__carve_proofs bad
  class carve_js__carve_compat bad
  class carve_js__carve_conformance bad
  class carve_js__carve_ast2_lab old
  class carve_js__unified_carve bad
  class carve_js__orca_carve undefined
  class carve_js__browser_carve range
  class carve_grammars__vscode_carve ok
  class carve_grammars__wp_carve bad
  class carve_grammars__intellij_carve old
  class carve_grammars__carve_wysiwyg old
  class carve_grammars__eleventy_carve range
  class carve_grammars__astro_carve ok
  class carve_grammars__carve_press old
  class carve_grammars__docusaurus_carve ok
  class carve_grammars__obsidian_carve loose
  class carve_grammars__highlightjs_carve old
  class carve_grammars__pygments_carve old
  class carve_grammars__reveal_carve range
  class carve_grammars__orca_carve undefined
  class carve_grammars__browser_carve range
  class carve_grammars__emacs_carve undefined
  class carve__vscode_carve ok
  class carve__wp_carve undefined
  class carve__intellij_carve ok
  class carve__symfony_carve undefined
  class carve__hugo_carve undefined
  class carve__shopware_carve undefined
  class carve__laravel_carve undefined
  class carve__carve_skill ok
  class carve__pandoc_carve old
  class carve__carve_press undefined
  class carve__carve_css undefined
  class carve__pygments_carve old
  class carve__rouge_carve undefined
  class carve__carve_proofs bad
  class carve__carve_conformance bad
  class carve__carve_ast2_lab bad
  class carve_php__wp_carve old
  class carve_php__symfony_carve range
  class carve_php__symfony_carve_demo range
  class carve_php__shopware_carve range
  class carve_php__carve_bench undefined
  class carve_php__carve_php_media_embed range
  class carve_php__laravel_carve range
  class carve_php__laravel_carve_demo range
  class carve_php__carve_php_chat range
  class carve_php__tempest_carve range
  class carve_php__tempest_carve_demo range
  class carve_php__cakephp_carve range
  class carve_php__midy_carve range
  class carve_rs__hugo_carve undefined
  class carve_rs__carve_bench old
  class carve_rs__homebrew_carve ok
  class carve_rs__carve_mcp ok
  class carve_rs__echo_carve old
  class carve_rs__docling_carve ok
  class carve_lsp__vscode_carve ok
  class carve_lsp__intellij_carve ok
  class carve_lsp__sublime_carve_lsp ok
  class carve_lsp__obsidian_carve ok
  class carve_py__mkdocs_carve range
  class carve_py__pdf_to_carve old
  class carve_py__zensical_carve range
  class carve_py__zensical_carve_demo old
  class carve_css__intellij_carve ok
  class carve_css__carve_pdf ok
  class carve_css__orca_carve undefined
  class tree_sitter_carve__zed_carve loose
  class tree_sitter_carve__helix_carve undefined
  class carve_php_media_embed__wp_carve range
  class carve_rb__jekyll_carve range
  class carve_rb__carve_hexapdf range
  class pygments_carve__zensical_carve range
  class pygments_carve__zensical_carve_demo old
  class carve_bench__carve undefined
  class symfony_carve__symfony_carve_demo range
  class carve_go__hugo_carve undefined
  class laravel_carve__laravel_carve_demo range
  class zensical_carve__zensical_carve_demo ok
```

## Every edge, worst first

| Consumer | Depends on | Declared | Resolves to | Verdict | Note |
|---|---|---|---|---|---|
| `carve-ast2-lab` | `carve` | `https://github.com/markup-carve/carve.git` | `2d8e545e` | 🔴 not a release | 2925 BEHIND 0.2.3, 2927 behind main |
| `carve-compat` | `carve-js` | `git+https://github.com/markup-carve/carve-j…` | `00fed5fe` | 🔴 not a release | 3777 BEHIND 0.2.3, 3779 behind main |
| `carve-conformance` | `carve` | `https://github.com/markup-carve/carve.git` | `d20ebd94` | 🔴 not a release | 3835 BEHIND 0.2.3, 3837 behind main |
| `carve-conformance` | `carve-js` | `github:markup-carve/carve-js#c5df77f658c80a…` | `c5df77f6` | 🔴 not a release | 3961 BEHIND 0.2.3, 3963 behind main |
| `carve-conformance` | `carve-js` | `github:markup-carve/carve-js#6d02fa7062dd03…` | `6d02fa70` | 🔴 not a release | 3821 BEHIND 0.2.3, 3823 behind main |
| `carve-conformance` | `carve-js` | `github:markup-carve/carve-js#a01cf96a2555e6…` | `a01cf96a` | 🔴 not a release | 3849 BEHIND 0.2.3, 3851 behind main |
| `carve-conformance` | `carve-js` | `github:markup-carve/carve-js#5001ebb049eda7…` | `5001ebb0` | 🔴 not a release | 3845 BEHIND 0.2.3, 3847 behind main |
| `carve-proofs` | `carve` | `https://github.com/markup-carve/carve.git` | `d20ebd94` | 🔴 not a release | 3835 BEHIND 0.2.3, 3837 behind main |
| `carve-proofs` | `carve-js` | `github:markup-carve/carve-js#c5df77f658c80a…` | `c5df77f6` | 🔴 not a release | 3961 BEHIND 0.2.3, 3963 behind main |
| `carve-proofs` | `carve-js` | `github:markup-carve/carve-js#6d02fa7062dd03…` | `6d02fa70` | 🔴 not a release | 3821 BEHIND 0.2.3, 3823 behind main |
| `carve-proofs` | `carve-js` | `github:markup-carve/carve-js#8fe00fd672e1d9…` | `8fe00fd6` | 🔴 not a release | 1 past 0.2.3, 3852 behind main |
| `carve-proofs` | `carve-js` | `github:markup-carve/carve-js#5001ebb049eda7…` | `5001ebb0` | 🔴 not a release | 3845 BEHIND 0.2.3, 3847 behind main |
| `unified-carve` | `carve-js` | `github:markup-carve/carve-js#33741febd8dfae…` | `33741feb` | 🔴 not a release (pending unified-carve#13) | 389 BEHIND 0.2.3, 391 behind main |
| `wp-carve` | `carve-js` | `github:markup-carve/carve-js#72b713493a258b…` | `72b71349` | 🔴 not a release (pending wp-carve#282) | 7 BEHIND 0.2.3, 9 behind main |
| `wp-carve` | `carve-grammars` | `github:markup-carve/carve-grammars#689d1715…` | `689d1715` | 🔴 not a release (pending wp-carve#282) | 20 past v0.2.8, 2 behind main |
| `obsidian-carve` | `carve-grammars` | `carve-grammars` | - | 🟠 unpinned-vendor | vendored in scripts/no-git-dependencies.mjs, header names no commit |
| `zed-carve` | `tree-sitter-carve` | `https://github.com/markup-carve/tree-sitter…` | - | 🟠 unpinned | no ref: tracks the default branch |
| `carve` | `carve-js` | `0.2.2` | `0.2.2` | 🟡 older release | latest release is 0.2.3 |
| `carve` | `carve-grammars` | `0.2.6` | `0.2.6` | 🟡 older release | latest release is v0.2.8 |
| `carve-ast2-lab` | `carve-js` | `0.1.14` | `0.1.14` | 🟡 older release | latest release is 0.2.3 |
| `carve-bench` | `carve-rs` | `=0.1.14` | `0.1.14` | 🟡 older release | latest release is 0.2.3 |
| `carve-bench` | `carve-js` | `0.2.2` | `0.2.2` | 🟡 older release | latest release is 0.2.3 |
| `carve-conformance` | `carve` | `https://github.com/markup-carve/carve.git` | `0.2.2` | 🟡 older release | the 0.2.2 tag; latest is 0.2.3 |
| `carve-conformance` | `carve-js` | `github:markup-carve/carve-js#130a0423658b74…` | `0.1.16` | 🟡 older release | the 0.1.16 tag; latest is 0.2.3 |
| `carve-conformance` | `carve-js` | `github:markup-carve/carve-js#6362bba5a4502b…` | `0.2.2` | 🟡 older release | the 0.2.2 tag; latest is 0.2.3 |
| `carve-css` | `carve-js` | `0.2.2` | `0.2.2` | 🟡 older release | latest release is 0.2.3 |
| `carve-grammars` | `carve` | `https://github.com/markup-carve/carve` | `0.2.2` | 🟡 older release | the 0.2.2 tag; latest is 0.2.3 |
| `carve-grammars` | `carve-js` | `0.2.2` | `0.2.2` | 🟡 older release | latest release is 0.2.3 |
| `carve-latex` | `carve-js` | `0.2.2` | `0.2.2` | 🟡 older release | latest release is 0.2.3 |
| `carve-okf` | `carve-js` | `0.2.2` | `0.2.2` | 🟡 older release | latest release is 0.2.3 |
| `carve-press` | `carve-grammars` | `0.2.5` | `0.2.5` | 🟡 older release | latest release is v0.2.8 |
| `carve-wysiwyg` | `carve-js` | `0.2.2` | `0.2.2` | 🟡 older release | latest release is 0.2.3 |
| `carve-wysiwyg` | `carve-grammars` | `0.2.5` | `0.2.5` | 🟡 older release | latest release is v0.2.8 |
| `echo-carve` | `carve-rs` | `https://github.com/markup-carve/carve-rs.gi…` | `0.2.1` | 🟡 older release | the 0.2.1 tag; latest is 0.2.3 |
| `highlightjs-carve` | `carve-grammars` | `0.2.5` | `0.2.5` | 🟡 older release | latest release is v0.2.8 |
| `homebrew-carve` | `carve-js` | `0.2.2` | `0.2.2` | 🟡 older release | latest release is 0.2.3 |
| `intellij-carve` | `carve-grammars` | `carve-grammars@v0.2.5` | `v0.2.5` | 🟡 older release | vendored in src/main/resources/preview-assets/VENDOR.md, the v0.2.5 tag; latest is v0.2.8 |
| `obsidian-carve` | `carve-js` | `0.2.2` | `0.2.2` | 🟡 older release | latest release is 0.2.3 |
| `obsidian-carve` | `carve-grammars` | `0.2.5` | `0.2.5` | 🟡 older release | latest release is v0.2.8 |
| `pandoc-carve` | `carve` | `https://github.com/markup-carve/carve` | `0.2.2` | 🟡 older release | the 0.2.2 tag; latest is 0.2.3 |
| `pdf-to-carve` | `carve-py` | `==0.2.2` | `0.2.2` | 🟡 older release | latest release is v0.2.3 |
| `pygments-carve` | `carve` | `https://github.com/markup-carve/carve.git` | `0.2.2` | 🟡 older release | the 0.2.2 tag; latest is 0.2.3 |
| `pygments-carve` | `carve-grammars` | `https://github.com/markup-carve/carve-gramm…` | `v0.2.5` | 🟡 older release | the v0.2.5 tag; latest is v0.2.8 |
| `unified-carve` | `carve-js` | `0.2.1` | `0.2.1` | 🟡 older release | latest release is 0.2.3 |
| `wp-carve` | `carve-php` | `0.2.2` | `0.2.2` | 🟡 older release (pending wp-carve#282) | latest release is 0.2.3 |
| `zensical-carve-demo` | `carve-py` | `==0.2.1` | `0.2.1` | 🟡 older release | latest release is v0.2.3 |
| `zensical-carve-demo` | `pygments-carve` | `==0.2.1` | `0.2.1` | 🟡 older release | latest release is 0.2.2 |
| `browser-carve` | `carve-js` | `^0.2.1` | `^0.2.1` | 🟦 range | a range floats to whatever the registry serves |
| `browser-carve` | `carve-grammars` | `^0.2.2` | `^0.2.2` | 🟦 range | a range floats to whatever the registry serves |
| `cakephp-carve` | `carve-php` | `^0.2.3` | `^0.2.3` | 🟦 range | a range floats to whatever the registry serves |
| `carve` | `carve-rs` | `{ package = "carve-lang", path = "../../eng…` | `{ package = "carve-lang", path = "../../engines/carve-rs" }` | 🟦 range | a range floats to whatever the registry serves |
| `carve` | `carve-php` | `-` | - | 🔗 undeclared | named in .github/workflows/conformance-numbers.yml, not in any manifest |
| `carve` | `carve-bench` | `-` | - | 🔗 undeclared | named in .github/workflows/perf-gate.yml, not in any manifest |
| `carve-bench` | `carve-rs` | `{ package = "carve-lang", path = "../../.en…` | `{ package = "carve-lang", path = "../../.engines/carve-rs" }` | 🟦 range | a range floats to whatever the registry serves |
| `carve-bench` | `carve-php` | `-` | - | 🔗 undeclared | named in .github/workflows/perf-nightly.yml, not in any manifest |
| `carve-components` | `carve-js` | `^0.2.1` | `^0.2.1` | 🟦 range | a range floats to whatever the registry serves |
| `carve-css` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `carve-go` | `carve-rs` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `carve-go` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `carve-hexapdf` | `carve-rb` | `>= 0.2.1` | `>= 0.2.1` | 🟦 range | a range floats to whatever the registry serves |
| `carve-php-chat` | `carve-php` | `^0.2.1` | `^0.2.1` | 🟦 range | a range floats to whatever the registry serves |
| `carve-php-media-embed` | `carve-php` | `^0.2.1` | `^0.2.1` | 🟦 range | a range floats to whatever the registry serves |
| `carve-press` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `carve-py` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `carve-rb` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/binding-parity.yml, not in any manifest |
| `carve-rs` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/engine.yml, not in any manifest |
| `carve-wasm` | `carve-rb` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `carve-wasm` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `carve-wysiwyg` | `carve-grammars` | `^0.2.8` | `^0.2.8` | 🟦 range (pending carve-wysiwyg#113) | a range floats to whatever the registry serves |
| `eleventy-carve` | `carve-grammars` | `^0.2.8` | `^0.2.8` | 🟦 range | a range floats to whatever the registry serves |
| `eleventy-carve` | `carve-grammars` | `^0.2.5` | `^0.2.5` | 🟦 range | a range floats to whatever the registry serves |
| `emacs-carve` | `carve-grammars` | `-` | - | 🔗 undeclared | declared by hand: tests/lib/block-battery.json is carve-grammars' block battery, copied with no provenance header and no CI check; only a code comment records where it came from |
| `helix-carve` | `tree-sitter-carve` | `-` | - | 🔗 undeclared | named in .github/workflows/grammar-drift.yml, not in any manifest |
| `hugo-carve` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `hugo-carve` | `carve-go` | `-` | - | 🔗 undeclared | named in .github/workflows/engine-drift.yml, not in any manifest |
| `hugo-carve` | `carve-rs` | `-` | - | 🔗 undeclared | named in .github/workflows/engine-drift.yml, not in any manifest |
| `jekyll-carve` | `carve-rb` | `>= 0.2.1` | `>= 0.2.1` | 🟦 range | a range floats to whatever the registry serves |
| `laravel-carve` | `carve-php` | `^0.2.3` | `^0.2.3` | 🟦 range | a range floats to whatever the registry serves |
| `laravel-carve` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/engine-drift.yml, not in any manifest |
| `laravel-carve-demo` | `carve-php` | `^0.2.2` | `^0.2.2` | 🟦 range | a range floats to whatever the registry serves |
| `laravel-carve-demo` | `laravel-carve` | `^0.2.2` | `^0.2.2` | 🟦 range | a range floats to whatever the registry serves |
| `midy-carve` | `carve-php` | `^0.2.1` | `^0.2.1` | 🟦 range | a range floats to whatever the registry serves |
| `mkdocs-carve` | `carve-py` | `>=0.2.1,<0.3.0` | `>=0.2.1,<0.3.0` | 🟦 range | a range floats to whatever the registry serves |
| `orca-carve` | `carve-js` | `vendored` | - | 🔗 undeclared | .carve-deps.json (vendored): vendor/carve-preview.js is an esbuild bundle of carve-js; vendor/SOURCES.json records the commit |
| `orca-carve` | `carve-css` | `vendored` | - | 🔗 undeclared | .carve-deps.json (vendored): vendor/carve.css is built from carve-css src; vendor/SOURCES.json records the commit |
| `orca-carve` | `carve-grammars` | `vendored` | - | 🔗 undeclared | .carve-deps.json (vendored): syntaxes/carve.tmLanguage.json and vendor/hljs come from carve-grammars; vendor/SOURCES.json records the commit |
| `pandoc-carve` | `carve-js` | `^0.2.2` | `^0.2.2` | 🟦 range | a range floats to whatever the registry serves |
| `reveal-carve` | `carve-grammars` | `^0.2.5` | `^0.2.5` | 🟦 range | a range floats to whatever the registry serves |
| `reveal-carve` | `carve-js` | `^0.2` | `^0.2` | 🟦 range | a range floats to whatever the registry serves |
| `rouge-carve` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `shopware-carve` | `carve-php` | `^0.2.3` | `^0.2.3` | 🟦 range | a range floats to whatever the registry serves |
| `shopware-carve` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/engine-drift.yml, not in any manifest |
| `sublime-carve-lsp` | `carve-js` | `-` | - | 🔗 undeclared | named in .github/workflows/engine-drift.yml, not in any manifest |
| `symfony-carve` | `carve-php` | `^0.2.3` | `^0.2.3` | 🟦 range | a range floats to whatever the registry serves |
| `symfony-carve` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/engine-drift.yml, not in any manifest |
| `symfony-carve-demo` | `carve-php` | `^0.2.2` | `^0.2.2` | 🟦 range | a range floats to whatever the registry serves |
| `symfony-carve-demo` | `symfony-carve` | `^0.2.1` | `^0.2.1` | 🟦 range | a range floats to whatever the registry serves |
| `tempest-carve` | `carve-php` | `^0.2.3` | `^0.2.3` | 🟦 range | a range floats to whatever the registry serves |
| `tempest-carve-demo` | `carve-php` | `^0.2.2` | `^0.2.2` | 🟦 range | a range floats to whatever the registry serves |
| `vite-plugin-carve` | `carve-js` | `^0.2.3` | `^0.2.3` | 🟦 range | a range floats to whatever the registry serves |
| `webpack-loader-carve` | `carve-js` | `^0.2.3` | `^0.2.3` | 🟦 range | a range floats to whatever the registry serves |
| `wp-carve` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `wp-carve` | `carve-php-media-embed` | `dev-main#2e2fd9e7478184bae45b0c7fba0bcfd031…` | `dev-main#2e2fd9e7478184bae45b0c7fba0bcfd031c291f0` | 🟦 range (pending wp-carve#282) | a range floats to whatever the registry serves |
| `zensical-carve` | `carve-py` | `>=0.2.1,<0.3.0` | `>=0.2.1,<0.3.0` | 🟦 range | a range floats to whatever the registry serves |
| `zensical-carve` | `pygments-carve` | `>=0.2.1,<0.3` | `>=0.2.1,<0.3` | 🟦 range | a range floats to whatever the registry serves |
| `astro-carve` | `carve-js` | `0.2.3` | `0.2.3` | ✅ released | pinned at the latest release |
| `astro-carve` | `carve-grammars` | `0.2.8` | `0.2.8` | ✅ released | pinned at the latest release |
| `carve` | `carve-lsp` | `0.2.2` | `0.2.2` | ✅ released | pinned at the latest release |
| `carve-js` | `carve` | `https://github.com/markup-carve/carve.git` | `0.2.3` | ✅ released | the tag itself |
| `carve-lsp` | `carve` | `https://github.com/markup-carve/carve.git` | `0.2.3` | ✅ released | the tag itself |
| `carve-lsp` | `carve-js` | `0.2.3` | `0.2.3` | ✅ released | pinned at the latest release |
| `carve-mcp` | `carve-js` | `0.2.3` | `0.2.3` | ✅ released | pinned at the latest release |
| `carve-mcp` | `carve-rs` | `=0.2.3` | `0.2.3` | ✅ released | pinned at the latest release |
| `carve-pdf` | `carve-css` | `carve-css@0.2.2` | `0.2.2` | ✅ released | vendored in themes/carve-css/UPSTREAM.md, the 0.2.2 tag |
| `carve-press` | `carve-js` | `0.2.3` | `0.2.3` | ✅ released | pinned at the latest release |
| `carve-py` | `carve-rs` | `=0.2.3` | `0.2.3` | ✅ released | pinned at the latest release |
| `carve-rb` | `carve-rs` | `=0.2.3` | `0.2.3` | ✅ released | pinned at the latest release |
| `carve-skill` | `carve` | `https://github.com/markup-carve/carve.git` | `0.2.3` | ✅ released | the tag itself |
| `carve-skill` | `carve-js` | `0.2.3` | `0.2.3` | ✅ released | pinned at the latest release |
| `carve-wasm` | `carve-rs` | `=0.2.3` | `0.2.3` | ✅ released | pinned at the latest release |
| `docling-carve` | `carve-rs` | `=0.2.3` | `0.2.3` | ✅ released | pinned at the latest release |
| `docusaurus-carve` | `carve-js` | `0.2.3` | `0.2.3` | ✅ released | pinned at the latest release |
| `docusaurus-carve` | `carve-grammars` | `0.2.8` | `0.2.8` | ✅ released | pinned at the latest release |
| `eleventy-carve` | `carve-js` | `0.2.3` | `0.2.3` | ✅ released | pinned at the latest release |
| `homebrew-carve` | `carve-rs` | `carve-rs@0.2.3` | `0.2.3` | ✅ released | pinned to a tag |
| `intellij-carve` | `carve` | `https://github.com/markup-carve/carve` | `0.2.3` | ✅ released | the tag itself |
| `intellij-carve` | `carve-lsp` | `0.2.2` | `0.2.2` | ✅ released | pinned at the latest release |
| `intellij-carve` | `carve-css` | `carve-css@c30d4270cb785f30674d4609f11a26345…` | `c30d4270` | ✅ released | vendored in src/main/resources/css/contrast.css, 0 past 0.2.2, 0 behind main |
| `intellij-carve` | `carve-js` | `carve-js@156446daee36b908e549c7638ebd790782…` | `156446da` | ✅ released | vendored in src/main/resources/js/carve.iife.js, 0 past 0.2.3, 2 behind main |
| `intellij-carve` | `carve-lsp` | `carve-lsp@d28a3e5b7608c2227a5051506364ff732…` | `d28a3e5b` | ✅ released | vendored in src/main/resources/lsp/server.js, 0 past v0.2.2, 1 behind main |
| `obsidian-carve` | `carve-lsp` | `0.2.2` | `0.2.2` | ✅ released | pinned at the latest release |
| `reveal-carve` | `carve-js` | `0.2.3` | `0.2.3` | ✅ released | pinned at the latest release |
| `sublime-carve-lsp` | `carve-lsp` | `0.2.2` | `0.2.2` | ✅ released | pinned at the latest release |
| `vscode-carve` | `carve` | `https://github.com/markup-carve/carve` | `0.2.3` | ✅ released | the tag itself |
| `vscode-carve` | `carve-js` | `0.2.3` | `0.2.3` | ✅ released | pinned at the latest release |
| `vscode-carve` | `carve-lsp` | `0.2.2` | `0.2.2` | ✅ released | pinned at the latest release |
| `vscode-carve` | `carve-grammars` | `0.2.8` | `0.2.8` | ✅ released | pinned at the latest release |
| `wp-carve` | `carve-php` | `0.2.3` | `0.2.3` | ✅ released | pinned at the latest release |
| `wp-carve` | `carve-php-media-embed` | `0.2.1` | `0.2.1` | ✅ released | pinned at the latest release |
| `wp-carve` | `carve-js` | `0.2.3` | `0.2.3` | ✅ released | pinned at the latest release |
| `wp-carve` | `carve-grammars` | `0.2.8` | `0.2.8` | ✅ released | pinned at the latest release |
| `zensical-carve-demo` | `zensical-carve` | `==0.2.2` | `0.2.2` | ✅ released | pinned at the latest release |

## No org dependency DECLARED

These declare nothing in a manifest. Several still depend on the org - a vendored grammar, an embedded wasm build, a copied query file - and that kind of dependency is invisible here by construction. Absence from the table above is not independence.

`.github`, `awesome-carve`, `carve-php`, `tree-sitter-carve`, `vim-carve`, `sublime-carve`, `carve-sile`, `pandoc-format-fidelity`, `tempest-highlight-carve`, `kate-carve`

