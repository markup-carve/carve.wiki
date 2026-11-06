# Dependency Map

Every dependency one `markup-carve` repo declares on another, read from the manifests rather than from prose, with what the pin actually resolves to.

**Generated - do not edit by hand.** `node tools/dependency-map.mjs` in the `carve` repo. The narrative half of the ecosystem lives on [Home](Home), which is hand-written on purpose; this page is only the part a machine can re-derive.

Read 70 repositories, 155 edges, from each repository's default branch.

## Release order

The graphs further down show every edge, which is what makes them complete and what makes them hard to read as an ORDER. This is the same data layered: a repo may be released once everything it depends on has been.

Within a stage there is no order - those repos do not depend on each other, so they go in parallel or not at all. Across stages the order binds: releasing against an unreleased dependency ships a build no release names. The trailing count is commits past that repo's own latest tag, so it says a release is possible, not that one is warranted - the CHANGELOG says that.

```text
STAGE 0  the spec - everything downstream verifies against it
  carve                    0.1.13     +663  <- carve-js (carve#5282 pending), carve-js (carve#5280 pending)

STAGE 1  everything that pins only the spec
  carve-js                 0.1.15     +530

STAGE 2
  from carve-js
    ├── carve-compat             UNRELEASED
    ├── carve-components         0.1.3      +2
    ├── carve-css                0.1.9      +6  ~ carve
    ├── carve-latex              0.1.3      +4  <- carve-js (carve-latex#41 pending)
    ├── carve-lsp                v0.1.15    +16
    ├── carve-okf                0.1.1      +2  <- carve-js (carve-okf#23 pending)
    ├── vite-plugin-carve        0.1.3      +2
    └── webpack-loader-carve     0.1.3      +2

STAGE 3
  carve                    0.1.13     +663  <- carve-js (carve#5282 pending), carve-js (carve#5280 pending)  <- carve-lsp  ~ carve-php, carve-rb, carve-rs
  sublime-carve-lsp        0.1.6      +1  <- carve-lsp  ~ carve-js

STAGE 4
  carve-ast2-lab           UNRELEASED  <- carve, carve-js
  carve-conformance        UNRELEASED   <- carve-js (carve-conformance#21 pending)  <- carve, carve-js
  carve-grammars           v0.1.22    +10  <- carve, carve-js
  carve-php                0.1.16     +503  <- carve  ~ carve-grammars
  carve-proofs             UNRELEASED  <- carve, carve-js
  carve-rs                 0.1.13     +432  <- carve  ~ carve-grammars
  carve-skill              0.1.8      +7  <- carve-js (carve-skill#217 pending)  <- carve, carve-js
  pandoc-carve             0.1.12     +3  <- carve-js (pandoc-carve#278 pending)  <- carve, carve-js
  tree-sitter-carve        0.1.13     +1  <- carve-js (tree-sitter-carve#639 pending)  <- carve, carve-js

STAGE 5
  astro-carve              0.1.4      +2  <- carve-grammars, carve-js
  cakephp-carve            0.1.3      +1  <- carve-php
  carve-mcp                0.1.12     +3  <- carve-js (carve-mcp#128 pending), carve-rs (carve-mcp#128 pending)  <- carve, carve-js, carve-rs
  carve-php-chat           0.1.4      +3  <- carve-php
  carve-php-media-embed    0.1.6      +2  <- carve-php
  carve-press              v0.1.8     +5  <- carve-grammars, carve-js  ~ carve
  carve-py                 v0.1.12    +1  <- carve-rs (carve-py#123 pending)  <- carve-rs  ~ carve, carve-rb
  carve-rb                 v0.1.13    +5  <- carve-rs (carve-rb#244 pending)  <- carve-rs  ~ carve
  carve-wasm               v0.1.11      <- carve-rs (carve-wasm#192 pending)  <- carve-rs  ~ carve, carve-rb
  carve-wysiwyg            UNRELEASED  <- carve-grammars, carve-js
  docling-carve            0.1.1      +1  <- carve-rs (docling-carve#19 pending), carve-rs (docling-carve#19 pending)  <- carve-rs
  docusaurus-carve         0.1.4      +3  <- carve-grammars, carve-js
  echo-carve               UNRELEASED  <- carve-rs
  eleventy-carve           0.1.4      +4  <- carve-grammars, carve-js
  emacs-carve              0.1.10     +3  <- carve-grammars
  highlightjs-carve        0.1.8      +1  <- carve-grammars (highlightjs-carve#49 pending)  <- carve-grammars
  homebrew-carve           0.1.6      +1  <- carve-js, carve-rs
  intellij-carve           0.1.18     +9  <- carve, carve-css, carve-grammars, carve-js, carve-lsp
  laravel-carve            0.1.9      +5  <- carve-php  ~ carve
  obsidian-carve           0.1.6      +5  <- carve-grammars, carve-js, carve-lsp
  pygments-carve           0.1.4      +2  <- carve, carve-grammars
  reveal-carve             0.1.4      +5  <- carve-grammars, carve-js
  shopware-carve           0.1.9      +1  <- carve-php (shopware-carve#107 pending)  <- carve-php  ~ carve
  symfony-carve            0.1.6      +4  <- carve-php  ~ carve
  tempest-carve            0.1.2      +1  <- carve-php (tempest-carve#22 pending)  <- carve-php
  vscode-carve             v0.1.16    +7  <- carve, carve-grammars, carve-js, carve-lsp
  zed-carve                v0.1.8     +4  <- tree-sitter-carve

STAGE 6
  carve-hexapdf            v0.1.5     +6  <- carve-rb
  carve-pdf                0.1.5      +7  <- carve-css, pygments-carve  ~ carve
  jekyll-carve             v0.1.4     +4  <- carve-rb
  mkdocs-carve             0.1.5      +2  <- carve-py
  pdf-to-carve             v0.1.9     +2  <- carve-py
  wp-carve                 0.1.12     +13  <- carve-grammars, carve-js, carve-php, carve-php-media-embed  ~ carve
  zensical-carve           0.1.6      +4  <- carve-py, pygments-carve

NOTHING DECLARED, BUT CI NAMES ONE  coupling rather than containment
  carve-go                 v0.1.10  ~ carve, carve-rs
  helix-carve              0.1.9      +5  ~ tree-sitter-carve
  hugo-carve               v0.1.5     +4  ~ carve, carve-go, carve-rs
  rouge-carve              0.1.4      +4  ~ carve

NOTHING FOUND EITHER WAY  release whenever, in any order
  carve-sile               UNRELEASED
  sublime-carve            0.1.12     +3
  tempest-highlight-carve  0.1.3      +2
  vim-carve                0.1.8      +3

NOT A RELEASE ARTIFACT  listed so an omission cannot pass for a broken query
  .github, awesome-carve, carve-bench, laravel-carve-demo, pandoc-format-fidelity, symfony-carve-demo <- carve-php (symfony-carve-demo#25 pending), symfony-carve (symfony-carve-demo#25 pending), tempest-carve-demo <- carve-php (tempest-carve-demo#11 pending), zensical-carve-demo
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

🔴 not a release 44 · 🟠 unpinned 1 · 🟡 older release 6 · 🟦 range 44 · 🔗 undeclared 26 · ✅ released 34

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
  carve_lsp -->|"^0.1.15"| carve
  carve_js -->|"59a95832"| carve
  carve_grammars -->|"ac2eea2f"| carve
  carve_rs -->|"?"| carve
  carve_php -->|"?"| carve
  carve_rb -->|"?"| carve
  carve_js -->|"pending #5282"| carve
  carve_js -->|"pending #5280"| carve
  carve -->|"b02640ee"| carve_js
  carve -->|"b02640ee"| carve_php
  carve_grammars -->|"?"| carve_php
  carve -->|"b02640ee"| carve_rs
  carve_grammars -->|"?"| carve_rs
  carve_rs -->|"0.1.13"| carve_wasm
  carve_rb -->|"?"| carve_wasm
  carve -->|"?"| carve_wasm
  carve_rs -->|"pending #192"| carve_wasm
  carve -->|"4ea649cf"| carve_lsp
  carve_js -->|"^0.1.15"| carve_lsp
  carve -->|"0.1.13"| carve_grammars
  carve_js -->|"0.1.15"| carve_grammars
  carve_js -->|"^0.1.15"| carve_components
  carve_rs -->|"0.1.13"| carve_py
  carve_rb -->|"?"| carve_py
  carve -->|"?"| carve_py
  carve_rs -->|"pending #123"| carve_py
  carve_rs -->|"?"| carve_go
  carve -->|"?"| carve_go
  carve_rs -->|"b93e9323"| carve_rb
  carve -->|"?"| carve_rb
  carve_rs -->|"pending #244"| carve_rb
  classDef ok fill:#d7f5dd,stroke:#2a7d4f,color:#0b3d22
  classDef old fill:#fdf3c8,stroke:#a07c17,color:#4a3a06
  classDef range fill:#e6eefc,stroke:#3b6ea5,color:#12304f
  classDef loose fill:#fde6cf,stroke:#a35d17,color:#4a2906
  classDef bad fill:#fbdcdc,stroke:#a72020,color:#4a0d0d
  class carve bad
  class carve_js bad
  class carve_php bad
  class carve_rs bad
  class carve_wasm bad
  class carve_lsp bad
  class carve_grammars ok
  class carve_components range
  class carve_py bad
  class carve_go undefined
  class carve_rb bad
```

## Everything else, one fan per hub

Nineteen repos pin carve-js and eleven pin the spec, so one picture of all of them is a funnel rather than a tree. Split by what they pin, each consumer sits beside it.

```mermaid
flowchart LR
  subgraph fan_carve_js["uses carve-js"]
    carve_js(["carve-js"])
    carve_js__tree_sitter_carve["tree-sitter-carve"]
    carve_js__tree_sitter_carve["tree-sitter-carve"]
    carve_js__vite_plugin_carve["vite-plugin-carve"]
    carve_js__vscode_carve["vscode-carve"]
    carve_js__wp_carve["wp-carve"]
    carve_js__intellij_carve["intellij-carve"]
    carve_js__carve_wysiwyg["carve-wysiwyg"]
    carve_js__eleventy_carve["eleventy-carve"]
    carve_js__astro_carve["astro-carve"]
    carve_js__carve_bench["carve-bench"]
    carve_js__carve_skill["carve-skill"]
    carve_js__carve_skill["carve-skill"]
    carve_js__pandoc_carve["pandoc-carve"]
    carve_js__pandoc_carve["pandoc-carve"]
    carve_js__sublime_carve_lsp["sublime-carve-lsp"]
    carve_js__carve_press["carve-press"]
    carve_js__homebrew_carve["homebrew-carve"]
    carve_js__webpack_loader_carve["webpack-loader-carve"]
    carve_js__docusaurus_carve["docusaurus-carve"]
    carve_js__obsidian_carve["obsidian-carve"]
    carve_js__carve_css["carve-css"]
    carve_js__carve_mcp["carve-mcp"]
    carve_js__carve_mcp["carve-mcp"]
    carve_js__carve_latex["carve-latex"]
    carve_js__carve_latex["carve-latex"]
    carve_js__carve_okf["carve-okf"]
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
  end
  carve_js -->|"0.1.15"| carve_js__tree_sitter_carve
  carve_js -->|"pending #639"| carve_js__tree_sitter_carve
  carve_js -->|"^0.1.13"| carve_js__vite_plugin_carve
  carve_js -->|"0.1.15"| carve_js__vscode_carve
  carve_js -->|"^0.1.15"| carve_js__wp_carve
  carve_js -->|"c62fad2a"| carve_js__intellij_carve
  carve_js -->|"^0.1.15"| carve_js__carve_wysiwyg
  carve_js -->|"^0.1.14"| carve_js__eleventy_carve
  carve_js -->|"^0.1.14"| carve_js__astro_carve
  carve_js -->|"0.1.15"| carve_js__carve_bench
  carve_js -->|"0.1.15"| carve_js__carve_skill
  carve_js -->|"pending #217"| carve_js__carve_skill
  carve_js -->|"^0.1.15"| carve_js__pandoc_carve
  carve_js -->|"pending #278"| carve_js__pandoc_carve
  carve_js -->|"?"| carve_js__sublime_carve_lsp
  carve_js -->|"0.1.15"| carve_js__carve_press
  carve_js -->|"0.1.15"| carve_js__homebrew_carve
  carve_js -->|"^0.1.15"| carve_js__webpack_loader_carve
  carve_js -->|"^0.1.14"| carve_js__docusaurus_carve
  carve_js -->|"0.1.15"| carve_js__obsidian_carve
  carve_js -->|"^0.1.13"| carve_js__carve_css
  carve_js -->|"^0.1.15"| carve_js__carve_mcp
  carve_js -->|"pending #128"| carve_js__carve_mcp
  carve_js -->|"^0.1.13"| carve_js__carve_latex
  carve_js -->|"pending #41"| carve_js__carve_latex
  carve_js -->|"^0.1.14"| carve_js__carve_okf
  carve_js -->|"pending #23"| carve_js__carve_okf
  carve_js -->|"0.1.15"| carve_js__reveal_carve
  carve_js -->|"=0.1.15 0.2.0"| carve_js__reveal_carve
  carve_js -->|"c5df77f6"| carve_js__carve_proofs
  carve_js -->|"6d02fa70"| carve_js__carve_proofs
  carve_js -->|"8fe00fd6"| carve_js__carve_proofs
  carve_js -->|"5001ebb0"| carve_js__carve_proofs
  carve_js -->|"00fed5fe"| carve_js__carve_compat
  carve_js -->|"9c934657"| carve_js__carve_conformance
  carve_js -->|"c5df77f6"| carve_js__carve_conformance
  carve_js -->|"6d02fa70"| carve_js__carve_conformance
  carve_js -->|"8fe00fd6"| carve_js__carve_conformance
  carve_js -->|"5001ebb0"| carve_js__carve_conformance
  carve_js -->|"pending #21"| carve_js__carve_conformance
  carve_js -->|"0.1.14"| carve_js__carve_ast2_lab
  subgraph fan_carve["uses carve"]
    carve(["carve"])
    carve__tree_sitter_carve["tree-sitter-carve"]
    carve__vscode_carve["vscode-carve"]
    carve__wp_carve["wp-carve"]
    carve__intellij_carve["intellij-carve"]
    carve__symfony_carve["symfony-carve"]
    carve__hugo_carve["hugo-carve"]
    carve__shopware_carve["shopware-carve"]
    carve__laravel_carve["laravel-carve"]
    carve__carve_pdf["carve-pdf"]
    carve__carve_skill["carve-skill"]
    carve__pandoc_carve["pandoc-carve"]
    carve__carve_press["carve-press"]
    carve__carve_css["carve-css"]
    carve__pygments_carve["pygments-carve"]
    carve__rouge_carve["rouge-carve"]
    carve__carve_mcp["carve-mcp"]
    carve__carve_proofs["carve-proofs"]
    carve__carve_conformance["carve-conformance"]
    carve__carve_ast2_lab["carve-ast2-lab"]
  end
  carve -->|"0.1.13"| carve__tree_sitter_carve
  carve -->|"0.1.13"| carve__vscode_carve
  carve -->|"?"| carve__wp_carve
  carve -->|"0.1.13"| carve__intellij_carve
  carve -->|"?"| carve__symfony_carve
  carve -->|"?"| carve__hugo_carve
  carve -->|"?"| carve__shopware_carve
  carve -->|"?"| carve__laravel_carve
  carve -->|"?"| carve__carve_pdf
  carve -->|"b97ffd30"| carve__carve_skill
  carve -->|"0.1.13"| carve__pandoc_carve
  carve -->|"?"| carve__carve_press
  carve -->|"?"| carve__carve_css
  carve -->|"0.1.13"| carve__pygments_carve
  carve -->|"?"| carve__rouge_carve
  carve -->|"a610f775"| carve__carve_mcp
  carve -->|"d20ebd94"| carve__carve_proofs
  carve -->|"d20ebd94"| carve__carve_conformance
  carve -->|"2d8e545e"| carve__carve_ast2_lab
  subgraph fan_carve_grammars["uses carve-grammars"]
    carve_grammars(["carve-grammars"])
    carve_grammars__vscode_carve["vscode-carve"]
    carve_grammars__wp_carve["wp-carve"]
    carve_grammars__intellij_carve["intellij-carve"]
    carve_grammars__carve_wysiwyg["carve-wysiwyg"]
    carve_grammars__eleventy_carve["eleventy-carve"]
    carve_grammars__eleventy_carve["eleventy-carve"]
    carve_grammars__astro_carve["astro-carve"]
    carve_grammars__carve_press["carve-press"]
    carve_grammars__docusaurus_carve["docusaurus-carve"]
    carve_grammars__obsidian_carve["obsidian-carve"]
    carve_grammars__highlightjs_carve["highlightjs-carve"]
    carve_grammars__highlightjs_carve["highlightjs-carve"]
    carve_grammars__pygments_carve["pygments-carve"]
    carve_grammars__reveal_carve["reveal-carve"]
    carve_grammars__emacs_carve["emacs-carve"]
  end
  carve_grammars -->|"e6ad26c2"| carve_grammars__vscode_carve
  carve_grammars -->|"^0.1.22"| carve_grammars__wp_carve
  carve_grammars -->|"32341bc7"| carve_grammars__intellij_carve
  carve_grammars -->|"^0.1.22"| carve_grammars__carve_wysiwyg
  carve_grammars -->|"^0.1.22"| carve_grammars__eleventy_carve
  carve_grammars -->|"^0.1.20"| carve_grammars__eleventy_carve
  carve_grammars -->|"^0.1.20"| carve_grammars__astro_carve
  carve_grammars -->|"0.1.22"| carve_grammars__carve_press
  carve_grammars -->|"^0.1.20"| carve_grammars__docusaurus_carve
  carve_grammars -->|"0.1.22"| carve_grammars__obsidian_carve
  carve_grammars -->|"908273d4"| carve_grammars__highlightjs_carve
  carve_grammars -->|"pending #49"| carve_grammars__highlightjs_carve
  carve_grammars -->|"v0.1.22"| carve_grammars__pygments_carve
  carve_grammars -->|"0.1.22"| carve_grammars__reveal_carve
  carve_grammars -->|"?"| carve_grammars__emacs_carve
  subgraph fan_carve_php["uses carve-php"]
    carve_php(["carve-php"])
    carve_php__wp_carve["wp-carve"]
    carve_php__symfony_carve["symfony-carve"]
    carve_php__symfony_carve_demo["symfony-carve-demo"]
    carve_php__shopware_carve["shopware-carve"]
    carve_php__shopware_carve["shopware-carve"]
    carve_php__carve_bench["carve-bench"]
    carve_php__carve_php_media_embed["carve-php-media-embed"]
    carve_php__laravel_carve["laravel-carve"]
    carve_php__carve_php_chat["carve-php-chat"]
    carve_php__tempest_carve["tempest-carve"]
    carve_php__tempest_carve["tempest-carve"]
    carve_php__tempest_carve_demo["tempest-carve-demo"]
    carve_php__tempest_carve_demo["tempest-carve-demo"]
    carve_php__cakephp_carve["cakephp-carve"]
  end
  carve_php -->|"^0.1.16"| carve_php__wp_carve
  carve_php -->|"dev-main as 0.1…"| carve_php__symfony_carve
  carve_php -->|"pending #25"| carve_php__symfony_carve_demo
  carve_php -->|"^0.1.15"| carve_php__shopware_carve
  carve_php -->|"pending #107"| carve_php__shopware_carve
  carve_php -->|"0.1.16"| carve_php__carve_bench
  carve_php -->|"^0.1.14"| carve_php__carve_php_media_embed
  carve_php -->|"^0.1.14"| carve_php__laravel_carve
  carve_php -->|"^0.1.14"| carve_php__carve_php_chat
  carve_php -->|"^0.1.14"| carve_php__tempest_carve
  carve_php -->|"pending #22"| carve_php__tempest_carve
  carve_php -->|"^0.1.16"| carve_php__tempest_carve_demo
  carve_php -->|"pending #11"| carve_php__tempest_carve_demo
  carve_php -->|"dev-main as 0.1…"| carve_php__cakephp_carve
  subgraph fan_carve_rs["uses carve-rs"]
    carve_rs(["carve-rs"])
    carve_rs__hugo_carve["hugo-carve"]
    carve_rs__carve_bench["carve-bench"]
    carve_rs__carve_bench["carve-bench"]
    carve_rs__homebrew_carve["homebrew-carve"]
    carve_rs__carve_mcp["carve-mcp"]
    carve_rs__carve_mcp["carve-mcp"]
    carve_rs__echo_carve["echo-carve"]
    carve_rs__docling_carve["docling-carve"]
    carve_rs__docling_carve["docling-carve"]
    carve_rs__docling_carve["docling-carve"]
  end
  carve_rs -->|"?"| carve_rs__hugo_carve
  carve_rs -->|"0.1.13"| carve_rs__carve_bench
  carve_rs -->|"0.1.13"| carve_rs__carve_bench
  carve_rs -->|"0.1.13"| carve_rs__homebrew_carve
  carve_rs -->|"0.1.13"| carve_rs__carve_mcp
  carve_rs -->|"pending #128"| carve_rs__carve_mcp
  carve_rs -->|"0.1.11"| carve_rs__echo_carve
  carve_rs -->|"0.1.13"| carve_rs__docling_carve
  carve_rs -->|"pending #19"| carve_rs__docling_carve
  carve_rs -->|"pending #19"| carve_rs__docling_carve
  subgraph fan_carve_lsp["uses carve-lsp"]
    carve_lsp(["carve-lsp"])
    carve_lsp__vscode_carve["vscode-carve"]
    carve_lsp__intellij_carve["intellij-carve"]
    carve_lsp__intellij_carve["intellij-carve"]
    carve_lsp__sublime_carve_lsp["sublime-carve-lsp"]
    carve_lsp__obsidian_carve["obsidian-carve"]
  end
  carve_lsp -->|"0.1.15"| carve_lsp__vscode_carve
  carve_lsp -->|"0.1.15"| carve_lsp__intellij_carve
  carve_lsp -->|"8a56e648"| carve_lsp__intellij_carve
  carve_lsp -->|"0.1.15"| carve_lsp__sublime_carve_lsp
  carve_lsp -->|"0.1.15"| carve_lsp__obsidian_carve
  subgraph fan_carve_py["uses carve-py"]
    carve_py(["carve-py"])
    carve_py__mkdocs_carve["mkdocs-carve"]
    carve_py__pdf_to_carve["pdf-to-carve"]
    carve_py__zensical_carve["zensical-carve"]
    carve_py__zensical_carve_demo["zensical-carve-demo"]
  end
  carve_py -->|"=0.1.11,0.2.0"| carve_py__mkdocs_carve
  carve_py -->|"0.1.12"| carve_py__pdf_to_carve
  carve_py -->|"=0.1.11,0.2.0"| carve_py__zensical_carve
  carve_py -->|"0.1.10"| carve_py__zensical_carve_demo
  subgraph fan_pygments_carve["uses pygments-carve"]
    pygments_carve(["pygments-carve"])
    pygments_carve__carve_pdf["carve-pdf"]
    pygments_carve__zensical_carve["zensical-carve"]
    pygments_carve__zensical_carve_demo["zensical-carve-demo"]
  end
  pygments_carve -->|"e9598b90"| pygments_carve__carve_pdf
  pygments_carve -->|"=0.1.3,0.2.0"| pygments_carve__zensical_carve
  pygments_carve -->|"0.1.3"| pygments_carve__zensical_carve_demo
  subgraph fan_tree_sitter_carve["uses tree-sitter-carve"]
    tree_sitter_carve(["tree-sitter-carve"])
    tree_sitter_carve__zed_carve["zed-carve"]
    tree_sitter_carve__helix_carve["helix-carve"]
  end
  tree_sitter_carve -->|"https://github.…"| tree_sitter_carve__zed_carve
  tree_sitter_carve -->|"?"| tree_sitter_carve__helix_carve
  subgraph fan_carve_css["uses carve-css"]
    carve_css(["carve-css"])
    carve_css__intellij_carve["intellij-carve"]
    carve_css__carve_pdf["carve-pdf"]
  end
  carve_css -->|"247db22"| carve_css__intellij_carve
  carve_css -->|"f96a5e9"| carve_css__carve_pdf
  subgraph fan_symfony_carve["uses symfony-carve"]
    symfony_carve(["symfony-carve"])
    symfony_carve__symfony_carve_demo["symfony-carve-demo"]
    symfony_carve__symfony_carve_demo["symfony-carve-demo"]
  end
  symfony_carve -->|"^0.1.6"| symfony_carve__symfony_carve_demo
  symfony_carve -->|"pending #25"| symfony_carve__symfony_carve_demo
  subgraph fan_carve_rb["uses carve-rb"]
    carve_rb(["carve-rb"])
    carve_rb__jekyll_carve["jekyll-carve"]
    carve_rb__carve_hexapdf["carve-hexapdf"]
  end
  carve_rb -->|"= 0.1.11"| carve_rb__jekyll_carve
  carve_rb -->|"= 0.1.1"| carve_rb__carve_hexapdf
  subgraph fan_vite_plugin_carve["uses vite-plugin-carve"]
    vite_plugin_carve(["vite-plugin-carve"])
    vite_plugin_carve__carve["carve"]
  end
  vite_plugin_carve -->|"0b355241"| vite_plugin_carve__carve
  subgraph fan_carve_php_media_embed["uses carve-php-media-embed"]
    carve_php_media_embed(["carve-php-media-embed"])
    carve_php_media_embed__wp_carve["wp-carve"]
  end
  carve_php_media_embed -->|"^0.1.6"| carve_php_media_embed__wp_carve
  subgraph fan_carve_go["uses carve-go"]
    carve_go(["carve-go"])
    carve_go__hugo_carve["hugo-carve"]
  end
  carve_go -->|"?"| carve_go__hugo_carve
  subgraph fan_laravel_carve["uses laravel-carve"]
    laravel_carve(["laravel-carve"])
    laravel_carve__laravel_carve_demo["laravel-carve-demo"]
  end
  laravel_carve -->|"^0.1.9"| laravel_carve__laravel_carve_demo
  subgraph fan_zensical_carve["uses zensical-carve"]
    zensical_carve(["zensical-carve"])
    zensical_carve__zensical_carve_demo["zensical-carve-demo"]
  end
  zensical_carve -->|"0.1.5"| zensical_carve__zensical_carve_demo
  classDef ok fill:#d7f5dd,stroke:#2a7d4f,color:#0b3d22
  classDef old fill:#fdf3c8,stroke:#a07c17,color:#4a3a06
  classDef range fill:#e6eefc,stroke:#3b6ea5,color:#12304f
  classDef loose fill:#fde6cf,stroke:#a35d17,color:#4a2906
  classDef bad fill:#fbdcdc,stroke:#a72020,color:#4a0d0d
  class carve_js__tree_sitter_carve bad
  class carve_js__vite_plugin_carve range
  class carve_js__vscode_carve ok
  class carve_js__wp_carve range
  class carve_js__intellij_carve ok
  class carve_js__carve_wysiwyg range
  class carve_js__eleventy_carve range
  class carve_js__astro_carve range
  class carve_js__carve_bench ok
  class carve_js__carve_skill bad
  class carve_js__pandoc_carve bad
  class carve_js__sublime_carve_lsp undefined
  class carve_js__carve_press ok
  class carve_js__homebrew_carve ok
  class carve_js__webpack_loader_carve range
  class carve_js__docusaurus_carve range
  class carve_js__obsidian_carve ok
  class carve_js__carve_css range
  class carve_js__carve_mcp bad
  class carve_js__carve_latex bad
  class carve_js__carve_okf bad
  class carve_js__reveal_carve range
  class carve_js__carve_proofs bad
  class carve_js__carve_compat bad
  class carve_js__carve_conformance bad
  class carve_js__carve_ast2_lab old
  class carve__tree_sitter_carve ok
  class carve__vscode_carve ok
  class carve__wp_carve undefined
  class carve__intellij_carve ok
  class carve__symfony_carve undefined
  class carve__hugo_carve undefined
  class carve__shopware_carve undefined
  class carve__laravel_carve undefined
  class carve__carve_pdf undefined
  class carve__carve_skill bad
  class carve__pandoc_carve ok
  class carve__carve_press undefined
  class carve__carve_css undefined
  class carve__pygments_carve ok
  class carve__rouge_carve undefined
  class carve__carve_mcp old
  class carve__carve_proofs bad
  class carve__carve_conformance bad
  class carve__carve_ast2_lab bad
  class carve_grammars__vscode_carve bad
  class carve_grammars__wp_carve range
  class carve_grammars__intellij_carve bad
  class carve_grammars__carve_wysiwyg range
  class carve_grammars__eleventy_carve range
  class carve_grammars__astro_carve range
  class carve_grammars__carve_press ok
  class carve_grammars__docusaurus_carve range
  class carve_grammars__obsidian_carve ok
  class carve_grammars__highlightjs_carve bad
  class carve_grammars__pygments_carve ok
  class carve_grammars__reveal_carve ok
  class carve_grammars__emacs_carve undefined
  class carve_php__wp_carve range
  class carve_php__symfony_carve range
  class carve_php__symfony_carve_demo range
  class carve_php__shopware_carve range
  class carve_php__carve_bench ok
  class carve_php__carve_php_media_embed range
  class carve_php__laravel_carve range
  class carve_php__carve_php_chat range
  class carve_php__tempest_carve range
  class carve_php__tempest_carve_demo range
  class carve_php__cakephp_carve range
  class carve_rs__hugo_carve undefined
  class carve_rs__carve_bench ok
  class carve_rs__homebrew_carve ok
  class carve_rs__carve_mcp bad
  class carve_rs__echo_carve old
  class carve_rs__docling_carve bad
  class carve_lsp__vscode_carve ok
  class carve_lsp__intellij_carve ok
  class carve_lsp__sublime_carve_lsp ok
  class carve_lsp__obsidian_carve ok
  class carve_py__mkdocs_carve range
  class carve_py__pdf_to_carve ok
  class carve_py__zensical_carve range
  class carve_py__zensical_carve_demo old
  class pygments_carve__carve_pdf bad
  class pygments_carve__zensical_carve range
  class pygments_carve__zensical_carve_demo old
  class tree_sitter_carve__zed_carve loose
  class tree_sitter_carve__helix_carve undefined
  class carve_css__intellij_carve bad
  class carve_css__carve_pdf bad
  class symfony_carve__symfony_carve_demo range
  class carve_rb__jekyll_carve range
  class carve_rb__carve_hexapdf range
  class vite_plugin_carve__carve bad
  class carve_php_media_embed__wp_carve range
  class carve_go__hugo_carve undefined
  class laravel_carve__laravel_carve_demo range
  class zensical_carve__zensical_carve_demo old
```

## Every edge, worst first

| Consumer | Depends on | Declared | Resolves to | Verdict | Note |
|---|---|---|---|---|---|
| `carve` | `carve-js` | `github:markup-carve/carve-js#59a9583249b84d…` | `59a95832` | 🔴 not a release | 509 past 0.1.15, 21 behind main |
| `carve` | `carve-grammars` | `github:markup-carve/carve-grammars#ac2eea2f…` | `ac2eea2f` | 🔴 not a release | 4 past v0.1.22, 6 behind main |
| `carve` | `vite-plugin-carve` | `git+https://github.com/markup-carve/vite-pl…` | `0b355241` | 🔴 not a release | 24 BEHIND 0.1.3, 26 behind main |
| `carve` | `carve-js` | `github:markup-carve/carve-js#9e84ad11d8d9fe…` | `9e84ad11` | 🔴 not a release (pending carve#5282) | 529 past 0.1.15, 1 behind main |
| `carve` | `carve-js` | `github:markup-carve/carve-js#a684ce34eeb7c2…` | `a684ce34` | 🔴 not a release (pending carve#5280) | 527 past 0.1.15, 3 behind main |
| `carve-ast2-lab` | `carve` | `https://github.com/markup-carve/carve.git` | `2d8e545e` | 🔴 not a release | 28 BEHIND 0.1.13, 691 behind main |
| `carve-compat` | `carve-js` | `git+https://github.com/markup-carve/carve-j…` | `00fed5fe` | 🔴 not a release | 1037 BEHIND 0.1.15, 1567 behind main |
| `carve-conformance` | `carve` | `https://github.com/markup-carve/carve.git` | `d20ebd94` | 🔴 not a release | 938 BEHIND 0.1.13, 1601 behind main |
| `carve-conformance` | `carve-js` | `github:markup-carve/carve-js#9c9346578d3138…` | `9c934657` | 🔴 not a release | 346 BEHIND 0.1.15, 876 behind main |
| `carve-conformance` | `carve-js` | `github:markup-carve/carve-js#c5df77f658c80a…` | `c5df77f6` | 🔴 not a release | 1221 BEHIND 0.1.15, 1751 behind main |
| `carve-conformance` | `carve-js` | `github:markup-carve/carve-js#6d02fa7062dd03…` | `6d02fa70` | 🔴 not a release | 1081 BEHIND 0.1.15, 1611 behind main |
| `carve-conformance` | `carve-js` | `github:markup-carve/carve-js#8fe00fd672e1d9…` | `8fe00fd6` | 🔴 not a release | 1 past 0.1.15, 1640 behind main |
| `carve-conformance` | `carve-js` | `github:markup-carve/carve-js#5001ebb049eda7…` | `5001ebb0` | 🔴 not a release | 1105 BEHIND 0.1.15, 1635 behind main |
| `carve-conformance` | `carve-js` | `github:markup-carve/carve-js#1f2178becced93…` | `1f2178be` | 🔴 not a release (pending carve-conformance#21) | 455 past 0.1.15, 75 behind main |
| `carve-js` | `carve` | `https://github.com/markup-carve/carve.git` | `b02640ee` | 🔴 not a release | 651 past 0.1.13, 12 behind main |
| `carve-latex` | `carve-js` | `github:markup-carve/carve-js#78593547309cad…` | `78593547` | 🔴 not a release (pending carve-latex#41) | 459 past 0.1.15, 71 behind main |
| `carve-lsp` | `carve` | `https://github.com/markup-carve/carve.git` | `4ea649cf` | 🔴 not a release | 188 past 0.1.13, 475 behind main |
| `carve-mcp` | `carve-js` | `github:markup-carve/carve-js#78593547309cad…` | `78593547` | 🔴 not a release (pending carve-mcp#128) | 459 past 0.1.15, 71 behind main |
| `carve-mcp` | `carve-rs` | `https://github.com/markup-carve/carve-rs#95…` | `95968986` | 🔴 not a release (pending carve-mcp#128) | 377 past 0.1.13, 55 behind main |
| `carve-okf` | `carve-js` | `github:markup-carve/carve-js#d282792cb925ee…` | `d282792c` | 🔴 not a release (pending carve-okf#23) | 460 past 0.1.15, 70 behind main |
| `carve-pdf` | `pygments-carve` | `pygments-carve@e9598b90788f6232526ef6cbf034…` | `e9598b90` | 🔴 not a release | vendored in lib/carve_lexer.py, 2 past 0.1.4, 0 behind main |
| `carve-pdf` | `carve-css` | `carve-css@f96a5e9` | `f96a5e9` | 🔴 not a release | vendored in themes/carve-css/UPSTREAM.md, 0 past 0.1.9, 13 behind main |
| `carve-php` | `carve` | `https://github.com/markup-carve/carve.git` | `b02640ee` | 🔴 not a release | 651 past 0.1.13, 12 behind main |
| `carve-proofs` | `carve` | `https://github.com/markup-carve/carve.git` | `d20ebd94` | 🔴 not a release | 938 BEHIND 0.1.13, 1601 behind main |
| `carve-proofs` | `carve-js` | `github:markup-carve/carve-js#c5df77f658c80a…` | `c5df77f6` | 🔴 not a release | 1221 BEHIND 0.1.15, 1751 behind main |
| `carve-proofs` | `carve-js` | `github:markup-carve/carve-js#6d02fa7062dd03…` | `6d02fa70` | 🔴 not a release | 1081 BEHIND 0.1.15, 1611 behind main |
| `carve-proofs` | `carve-js` | `github:markup-carve/carve-js#8fe00fd672e1d9…` | `8fe00fd6` | 🔴 not a release | 1 past 0.1.15, 1640 behind main |
| `carve-proofs` | `carve-js` | `github:markup-carve/carve-js#5001ebb049eda7…` | `5001ebb0` | 🔴 not a release | 1105 BEHIND 0.1.15, 1635 behind main |
| `carve-py` | `carve-rs` | `https://github.com/markup-carve/carve-rs#55…` | `5572046d` | 🔴 not a release (pending carve-py#123) | 372 past 0.1.13, 60 behind main |
| `carve-rb` | `carve-rs` | `https://github.com/markup-carve/carve-rs#b9…` | `b93e9323` | 🔴 not a release | 20 past 0.1.13, 412 behind main |
| `carve-rb` | `carve-rs` | `https://github.com/markup-carve/carve-rs#0d…` | `0d050675` | 🔴 not a release (pending carve-rb#244) | 374 past 0.1.13, 58 behind main |
| `carve-rs` | `carve` | `https://github.com/markup-carve/carve.git` | `b02640ee` | 🔴 not a release | 651 past 0.1.13, 12 behind main |
| `carve-skill` | `carve` | `https://github.com/markup-carve/carve.git` | `b97ffd30` | 🔴 not a release | 341 past 0.1.13, 322 behind main |
| `carve-skill` | `carve-js` | `github:markup-carve/carve-js#78593547309cad…` | `78593547` | 🔴 not a release (pending carve-skill#217) | 459 past 0.1.15, 71 behind main |
| `carve-wasm` | `carve-rs` | `https://github.com/markup-carve/carve-rs#55…` | `5572046d` | 🔴 not a release (pending carve-wasm#192) | 372 past 0.1.13, 60 behind main |
| `docling-carve` | `carve-rs` | `https://github.com/markup-carve/carve-rs#95…` | `95968986` | 🔴 not a release (pending docling-carve#19) | 377 past 0.1.13, 55 behind main |
| `docling-carve` | `carve-rs` | `https://github.com/markup-carve/carve-rs#95…` | `95968986` | 🔴 not a release (pending docling-carve#19) | 377 past 0.1.13, 55 behind main |
| `highlightjs-carve` | `carve-grammars` | `github:markup-carve/carve-grammars#908273d4…` | `908273d4` | 🔴 not a release | 10 past v0.1.22, 0 behind main |
| `highlightjs-carve` | `carve-grammars` | `github:markup-carve/carve-grammars#114de39c…` | `114de39c` | 🔴 not a release (pending highlightjs-carve#49) | 17 past v0.1.22, 1 behind main |
| `intellij-carve` | `carve-css` | `carve-css@247db22` | `247db22` | 🔴 not a release | vendored in src/main/resources/css/contrast.css, 0 past 0.1.9, 6 behind main |
| `intellij-carve` | `carve-grammars` | `carve-grammars@32341bc7cdc88dc02a55c9171853…` | `32341bc7` | 🔴 not a release | vendored in tools/vendor-preview-assets.sh, 9 past v0.1.22, 1 behind main |
| `pandoc-carve` | `carve-js` | `github:markup-carve/carve-js#ba11cba1853d84…` | `ba11cba1` | 🔴 not a release (pending pandoc-carve#278) | 4 past 0.1.15, 543 behind main |
| `tree-sitter-carve` | `carve-js` | `git+https://github.com/markup-carve/carve-j…` | `0c2538a5` | 🔴 not a release (pending tree-sitter-carve#639) | 452 past 0.1.15, 78 behind main |
| `vscode-carve` | `carve-grammars` | `github:markup-carve/carve-grammars#e6ad26c2…` | `e6ad26c2` | 🔴 not a release | 6 past v0.1.22, 4 behind main |
| `zed-carve` | `tree-sitter-carve` | `https://github.com/markup-carve/tree-sitter…` | - | 🟠 unpinned | no ref: tracks the default branch |
| `carve-ast2-lab` | `carve-js` | `0.1.14` | `0.1.14` | 🟡 older release | latest release is 0.1.15 |
| `carve-mcp` | `carve` | `carve@a610f775af20e92fd08bf988416b91721fd2954c` | `a610f775` | 🟡 older release | vendored in src/rules.generated.ts, 0 past 0.1.13, 732 behind main |
| `echo-carve` | `carve-rs` | `https://github.com/markup-carve/carve-rs.gi…` | `0.1.11` | 🟡 older release | the 0.1.11 tag; latest is 0.1.13 |
| `zensical-carve-demo` | `carve-py` | `==0.1.10` | `0.1.10` | 🟡 older release | latest release is v0.1.12 |
| `zensical-carve-demo` | `zensical-carve` | `==0.1.5` | `0.1.5` | 🟡 older release | latest release is 0.1.6 |
| `zensical-carve-demo` | `pygments-carve` | `==0.1.3` | `0.1.3` | 🟡 older release | latest release is 0.1.4 |
| `astro-carve` | `carve-js` | `^0.1.14` | `^0.1.14` | 🟦 range | a range floats to whatever the registry serves |
| `astro-carve` | `carve-grammars` | `^0.1.20` | `^0.1.20` | 🟦 range | a range floats to whatever the registry serves |
| `cakephp-carve` | `carve-php` | `dev-main as 0.1.17` | `dev-main as 0.1.17` | 🟦 range | a range floats to whatever the registry serves |
| `carve` | `carve-lsp` | `^0.1.15` | `^0.1.15` | 🟦 range | a range floats to whatever the registry serves |
| `carve` | `carve-rs` | `-` | - | 🔗 undeclared | named in .github/workflows/ast-conformance.yml, not in any manifest |
| `carve` | `carve-php` | `-` | - | 🔗 undeclared | named in .github/workflows/ast-conformance.yml, not in any manifest |
| `carve` | `carve-rb` | `-` | - | 🔗 undeclared | named in .github/workflows/ast-conformance.yml, not in any manifest |
| `carve-components` | `carve-js` | `^0.1.15` | `^0.1.15` | 🟦 range | a range floats to whatever the registry serves |
| `carve-css` | `carve-js` | `^0.1.13` | `^0.1.13` | 🟦 range | a range floats to whatever the registry serves |
| `carve-css` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `carve-go` | `carve-rs` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `carve-go` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `carve-hexapdf` | `carve-rb` | `>= 0.1.1` | `>= 0.1.1` | 🟦 range | a range floats to whatever the registry serves |
| `carve-latex` | `carve-js` | `^0.1.13` | `^0.1.13` | 🟦 range | a range floats to whatever the registry serves |
| `carve-lsp` | `carve-js` | `^0.1.15` | `^0.1.15` | 🟦 range | a range floats to whatever the registry serves |
| `carve-mcp` | `carve-js` | `^0.1.15` | `^0.1.15` | 🟦 range | a range floats to whatever the registry serves |
| `carve-okf` | `carve-js` | `^0.1.14` | `^0.1.14` | 🟦 range | a range floats to whatever the registry serves |
| `carve-pdf` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `carve-php` | `carve-grammars` | `-` | - | 🔗 undeclared | named in .github/workflows/schema-map-drift.yml, not in any manifest |
| `carve-php-chat` | `carve-php` | `^0.1.14` | `^0.1.14` | 🟦 range | a range floats to whatever the registry serves |
| `carve-php-media-embed` | `carve-php` | `^0.1.14` | `^0.1.14` | 🟦 range | a range floats to whatever the registry serves |
| `carve-press` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `carve-py` | `carve-rb` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `carve-py` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `carve-rb` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/binding-parity.yml, not in any manifest |
| `carve-rs` | `carve-grammars` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `carve-wasm` | `carve-rb` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `carve-wasm` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `carve-wysiwyg` | `carve-js` | `^0.1.15` | `^0.1.15` | 🟦 range | a range floats to whatever the registry serves |
| `carve-wysiwyg` | `carve-grammars` | `^0.1.22` | `^0.1.22` | 🟦 range | a range floats to whatever the registry serves |
| `docusaurus-carve` | `carve-js` | `^0.1.14` | `^0.1.14` | 🟦 range | a range floats to whatever the registry serves |
| `docusaurus-carve` | `carve-grammars` | `^0.1.20` | `^0.1.20` | 🟦 range | a range floats to whatever the registry serves |
| `eleventy-carve` | `carve-js` | `^0.1.14` | `^0.1.14` | 🟦 range | a range floats to whatever the registry serves |
| `eleventy-carve` | `carve-grammars` | `^0.1.22` | `^0.1.22` | 🟦 range | a range floats to whatever the registry serves |
| `eleventy-carve` | `carve-grammars` | `^0.1.20` | `^0.1.20` | 🟦 range | a range floats to whatever the registry serves |
| `emacs-carve` | `carve-grammars` | `-` | - | 🔗 undeclared | declared by hand: tests/lib/block-battery.json is carve-grammars' block battery, copied with no provenance header and no CI check; only a code comment records where it came from |
| `helix-carve` | `tree-sitter-carve` | `-` | - | 🔗 undeclared | named in .github/workflows/grammar-drift.yml, not in any manifest |
| `hugo-carve` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `hugo-carve` | `carve-go` | `-` | - | 🔗 undeclared | named in .github/workflows/engine-drift.yml, not in any manifest |
| `hugo-carve` | `carve-rs` | `-` | - | 🔗 undeclared | named in .github/workflows/engine-drift.yml, not in any manifest |
| `jekyll-carve` | `carve-rb` | `>= 0.1.11` | `>= 0.1.11` | 🟦 range | a range floats to whatever the registry serves |
| `laravel-carve` | `carve-php` | `^0.1.14` | `^0.1.14` | 🟦 range | a range floats to whatever the registry serves |
| `laravel-carve` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/engine-drift.yml, not in any manifest |
| `laravel-carve-demo` | `laravel-carve` | `^0.1.9` | `^0.1.9` | 🟦 range | a range floats to whatever the registry serves |
| `mkdocs-carve` | `carve-py` | `>=0.1.11,<0.2.0` | `>=0.1.11,<0.2.0` | 🟦 range | a range floats to whatever the registry serves |
| `pandoc-carve` | `carve-js` | `^0.1.15` | `^0.1.15` | 🟦 range | a range floats to whatever the registry serves |
| `reveal-carve` | `carve-js` | `>=0.1.15 <0.2.0` | `>=0.1.15 <0.2.0` | 🟦 range | a range floats to whatever the registry serves |
| `rouge-carve` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `shopware-carve` | `carve-php` | `^0.1.15` | `^0.1.15` | 🟦 range | a range floats to whatever the registry serves |
| `shopware-carve` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/engine-drift.yml, not in any manifest |
| `shopware-carve` | `carve-php` | `dev-main as 0.1.17` | `dev-main as 0.1.17` | 🟦 range (pending shopware-carve#107) | a range floats to whatever the registry serves |
| `sublime-carve-lsp` | `carve-js` | `-` | - | 🔗 undeclared | named in .github/workflows/engine-drift.yml, not in any manifest |
| `symfony-carve` | `carve-php` | `dev-main as 0.1.17` | `dev-main as 0.1.17` | 🟦 range | a range floats to whatever the registry serves |
| `symfony-carve` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/engine-drift.yml, not in any manifest |
| `symfony-carve-demo` | `symfony-carve` | `^0.1.6` | `^0.1.6` | 🟦 range | a range floats to whatever the registry serves |
| `symfony-carve-demo` | `carve-php` | `dev-main as 0.1.17` | `dev-main as 0.1.17` | 🟦 range (pending symfony-carve-demo#25) | a range floats to whatever the registry serves |
| `symfony-carve-demo` | `symfony-carve` | `dev-prep/engine-wave-0.1.x as 0.1.7` | `dev-prep/engine-wave-0.1.x as 0.1.7` | 🟦 range (pending symfony-carve-demo#25) | a range floats to whatever the registry serves |
| `tempest-carve` | `carve-php` | `^0.1.14` | `^0.1.14` | 🟦 range | a range floats to whatever the registry serves |
| `tempest-carve` | `carve-php` | `dev-main as 0.1.17` | `dev-main as 0.1.17` | 🟦 range (pending tempest-carve#22) | a range floats to whatever the registry serves |
| `tempest-carve-demo` | `carve-php` | `^0.1.16` | `^0.1.16` | 🟦 range | a range floats to whatever the registry serves |
| `tempest-carve-demo` | `carve-php` | `dev-main as 0.1.17` | `dev-main as 0.1.17` | 🟦 range (pending tempest-carve-demo#11) | a range floats to whatever the registry serves |
| `vite-plugin-carve` | `carve-js` | `^0.1.13` | `^0.1.13` | 🟦 range | a range floats to whatever the registry serves |
| `webpack-loader-carve` | `carve-js` | `^0.1.15` | `^0.1.15` | 🟦 range | a range floats to whatever the registry serves |
| `wp-carve` | `carve-php` | `^0.1.16` | `^0.1.16` | 🟦 range | a range floats to whatever the registry serves |
| `wp-carve` | `carve-php-media-embed` | `^0.1.6` | `^0.1.6` | 🟦 range | a range floats to whatever the registry serves |
| `wp-carve` | `carve-js` | `^0.1.15` | `^0.1.15` | 🟦 range | a range floats to whatever the registry serves |
| `wp-carve` | `carve-grammars` | `^0.1.22` | `^0.1.22` | 🟦 range | a range floats to whatever the registry serves |
| `wp-carve` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `zensical-carve` | `carve-py` | `>=0.1.11,<0.2.0` | `>=0.1.11,<0.2.0` | 🟦 range | a range floats to whatever the registry serves |
| `zensical-carve` | `pygments-carve` | `>=0.1.3,<0.2.0` | `>=0.1.3,<0.2.0` | 🟦 range | a range floats to whatever the registry serves |
| `carve-bench` | `carve-rs` | `https://github.com/markup-carve/carve-rs#5e…` | `0.1.13` | ✅ released | the tag itself |
| `carve-bench` | `carve-js` | `0.1.15` | `0.1.15` | ✅ released | pinned at the latest release |
| `carve-bench` | `carve-php` | `0.1.16` | `0.1.16` | ✅ released | pinned at the latest release |
| `carve-bench` | `carve-rs` | `=0.1.13` | `0.1.13` | ✅ released | pinned at the latest release |
| `carve-grammars` | `carve` | `https://github.com/markup-carve/carve` | `0.1.13` | ✅ released | the tag itself |
| `carve-grammars` | `carve-js` | `0.1.15` | `0.1.15` | ✅ released | pinned at the latest release |
| `carve-mcp` | `carve-rs` | `=0.1.13` | `0.1.13` | ✅ released | pinned at the latest release |
| `carve-press` | `carve-js` | `0.1.15` | `0.1.15` | ✅ released | pinned at the latest release |
| `carve-press` | `carve-grammars` | `0.1.22` | `0.1.22` | ✅ released | pinned at the latest release |
| `carve-py` | `carve-rs` | `=0.1.13` | `0.1.13` | ✅ released | pinned at the latest release |
| `carve-skill` | `carve-js` | `0.1.15` | `0.1.15` | ✅ released | pinned at the latest release |
| `carve-wasm` | `carve-rs` | `=0.1.13` | `0.1.13` | ✅ released | pinned at the latest release |
| `docling-carve` | `carve-rs` | `=0.1.13` | `0.1.13` | ✅ released | pinned at the latest release |
| `homebrew-carve` | `carve-rs` | `carve-rs@0.1.13` | `0.1.13` | ✅ released | pinned to a tag |
| `homebrew-carve` | `carve-js` | `0.1.15` | `0.1.15` | ✅ released | pinned at the latest release |
| `intellij-carve` | `carve` | `https://github.com/markup-carve/carve` | `0.1.13` | ✅ released | the tag itself |
| `intellij-carve` | `carve-lsp` | `0.1.15` | `0.1.15` | ✅ released | pinned at the latest release |
| `intellij-carve` | `carve-js` | `carve-js@c62fad2a9f408d17e2388fc6e15845dc72…` | `c62fad2a` | ✅ released | vendored in src/main/resources/js/carve.iife.js, 0 past 0.1.15, 530 behind main |
| `intellij-carve` | `carve-lsp` | `carve-lsp@8a56e64828ffc4ef73b1047dd583345cd…` | `8a56e648` | ✅ released | vendored in src/main/resources/lsp/server.js, 0 past v0.1.15, 16 behind main |
| `obsidian-carve` | `carve-js` | `0.1.15` | `0.1.15` | ✅ released | pinned at the latest release |
| `obsidian-carve` | `carve-grammars` | `0.1.22` | `0.1.22` | ✅ released | pinned at the latest release |
| `obsidian-carve` | `carve-lsp` | `0.1.15` | `0.1.15` | ✅ released | pinned at the latest release |
| `pandoc-carve` | `carve` | `https://github.com/markup-carve/carve` | `0.1.13` | ✅ released | the tag itself |
| `pdf-to-carve` | `carve-py` | `==0.1.12` | `0.1.12` | ✅ released | pinned at the latest release |
| `pygments-carve` | `carve` | `https://github.com/markup-carve/carve.git` | `0.1.13` | ✅ released | the tag itself |
| `pygments-carve` | `carve-grammars` | `https://github.com/markup-carve/carve-gramm…` | `v0.1.22` | ✅ released | the tag itself |
| `reveal-carve` | `carve-grammars` | `0.1.22` | `0.1.22` | ✅ released | pinned at the latest release |
| `reveal-carve` | `carve-js` | `0.1.15` | `0.1.15` | ✅ released | pinned at the latest release |
| `sublime-carve-lsp` | `carve-lsp` | `0.1.15` | `0.1.15` | ✅ released | pinned at the latest release |
| `tree-sitter-carve` | `carve` | `https://github.com/markup-carve/carve` | `0.1.13` | ✅ released | the tag itself |
| `tree-sitter-carve` | `carve-js` | `0.1.15` | `0.1.15` | ✅ released | pinned at the latest release |
| `vscode-carve` | `carve` | `https://github.com/markup-carve/carve` | `0.1.13` | ✅ released | the tag itself |
| `vscode-carve` | `carve-js` | `0.1.15` | `0.1.15` | ✅ released | pinned at the latest release |
| `vscode-carve` | `carve-lsp` | `0.1.15` | `0.1.15` | ✅ released | pinned at the latest release |

## No org dependency DECLARED

These declare nothing in a manifest. Several still depend on the org - a vendored grammar, an embedded wasm build, a copied query file - and that kind of dependency is invisible here by construction. Absence from the table above is not independence.

`.github`, `awesome-carve`, `vim-carve`, `sublime-carve`, `carve-sile`, `pandoc-format-fidelity`, `tempest-highlight-carve`

