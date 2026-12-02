# Dependency Map

Every dependency one `markup-carve` repo declares on another, read from the manifests rather than from prose, with what the pin actually resolves to.

**Generated - do not edit by hand.** `node tools/dependency-map.mjs` in the `carve` repo. The narrative half of the ecosystem lives on [Home](Home), which is hand-written on purpose; this page is only the part a machine can re-derive.

Read 71 repositories, 142 edges, from each repository's default branch.

## Release order

The graphs further down show every edge, which is what makes them complete and what makes them hard to read as an ORDER. This is the same data layered: a repo may be released once everything it depends on has been.

Within a stage there is no order - those repos do not depend on each other, so they go in parallel or not at all. Across stages the order binds: releasing against an unreleased dependency ships a build no release names. The trailing count is commits past that repo's own latest tag, so it says a release is possible, not that one is warranted - the CHANGELOG says that.

```text
STAGE 0  the spec - everything downstream verifies against it
  carve                    0.1.14     +1313  <- carve-js (carve#6894 pending)

STAGE 1  everything that pins only the spec
  cakephp-carve            0.1.4      +14
  carve-js                 0.1.17     +1456
  carve-php-chat           0.1.5      +7
  carve-php-media-embed    0.1.7      +9
  carve-py                 v0.1.13    +19  ~ carve
  carve-rb                 v0.1.14    +29  <- carve-rs (carve-rb#297 pending)  ~ carve
  carve-wasm               v0.1.12    +15  ~ carve, carve-rb
  docling-carve            0.1.2      +7
  echo-carve               UNRELEASED   <- carve-rs (echo-carve#13 pending)
  laravel-carve            0.1.10     +20  ~ carve
  shopware-carve           0.1.10     +10  ~ carve
  symfony-carve            0.1.7      +14  ~ carve
  tempest-carve            0.1.3      +13
  zed-carve                v0.1.9     +17

STAGE 2
  from carve-js
    ├── carve-compat             UNRELEASED
    ├── carve-components         0.1.4      +7
    ├── carve-css                0.1.10     +14  ~ carve
    ├── carve-latex              0.1.4      +6
    ├── carve-lsp                v0.1.17    +33
    ├── carve-mcp                0.1.13     +14
    ├── carve-okf                0.1.2      +5
    ├── homebrew-carve           0.1.7
    ├── unified-carve            UNRELEASED
    ├── vite-plugin-carve        0.1.4      +9  <- carve-js (vite-plugin-carve#50 pending)
    └── webpack-loader-carve     0.1.4      +7
  several hubs
    ├── carve-hexapdf            v0.1.7     +10  <- carve-rb (carve-hexapdf#85 pending)  <- carve-rb
    ├── jekyll-carve             v0.1.5     +9  <- carve-rb (jekyll-carve#51 pending)  <- carve-rb
    ├── mkdocs-carve             0.1.6      +12  <- carve-py
    └── pdf-to-carve             v0.1.10    +9  <- carve-py

STAGE 3
  carve                    0.1.14     +1313  <- carve-js (carve#6894 pending)  <- carve-lsp, carve-rs  ~ carve-php
  sublime-carve-lsp        0.1.8      +15  <- carve-lsp  ~ carve-js

STAGE 4
  carve-ast2-lab           UNRELEASED  <- carve, carve-js
  carve-conformance        UNRELEASED  <- carve, carve-js
  carve-grammars           v0.1.24    +82  <- carve, carve-js
  carve-proofs             UNRELEASED  <- carve, carve-js
  carve-skill              0.1.9      +22  <- carve, carve-js
  pandoc-carve             0.1.13     +70  <- carve, carve-js

STAGE 5
  astro-carve              0.1.5      +9  <- carve-js (astro-carve#60 pending)  <- carve-grammars, carve-js
  carve-press              v0.1.10    +6  <- carve-grammars, carve-js  ~ carve
  carve-wysiwyg            UNRELEASED  <- carve-css, carve-grammars, carve-js
  docusaurus-carve         0.1.6      +16  <- carve-grammars, carve-js
  eleventy-carve           0.1.5      +16  <- carve-js (eleventy-carve#66 pending), carve-grammars (eleventy-carve#66 pending)  <- carve-grammars, carve-js
  emacs-carve              0.1.11     +10  <- carve-grammars
  highlightjs-carve        0.1.9      +8  <- carve-grammars (highlightjs-carve#64 pending)  <- carve-grammars
  intellij-carve           0.1.20     +21  <- carve, carve-css, carve-grammars, carve-js, carve-lsp
  obsidian-carve           0.1.7      +13  <- carve-grammars, carve-js, carve-lsp
  pygments-carve           0.1.5      +19  <- carve, carve-grammars
  reveal-carve             0.1.6      +20  <- carve-js (reveal-carve#71 pending)  <- carve-grammars, carve-js
  vscode-carve             v0.1.19    +25  <- carve, carve-css, carve-grammars, carve-js, carve-lsp
  wp-carve                 0.1.14     +22  <- carve-grammars, carve-js, carve-php, carve-php-media-embed  ~ carve

STAGE 6
  carve-pdf                0.1.6      +11  <- carve-css, pygments-carve
  zensical-carve           0.1.7      +10  <- pygments-carve (zensical-carve#60 pending)  <- carve-py, pygments-carve

NOTHING DECLARED, BUT CI NAMES ONE  coupling rather than containment
  carve-go                 v0.1.11    +15  ~ carve, carve-rs
  carve-rs                 0.1.14     +661  ~ carve
  helix-carve              0.1.10     +19  ~ tree-sitter-carve
  hugo-carve               v0.1.7     +14  ~ carve, carve-go, carve-rs
  rouge-carve              0.1.5      +6  ~ carve

NOTHING FOUND EITHER WAY  release whenever, in any order
  carve-php                0.1.18     +788
  carve-sile               UNRELEASED
  sublime-carve            0.1.13     +15
  tempest-highlight-carve  0.1.4      +4
  tree-sitter-carve        0.1.14     +50
  vim-carve                0.1.9      +16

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

🔴 not a release 80 · 🟠 unpinned 1 · 🟠 unpinned-vendor 1 · 🟡 older release 2 · 🟦 range 29 · 🔗 undeclared 23 · ✅ released 6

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
  carve_lsp -->|"d0875ced"| carve
  carve_js -->|"06565335"| carve
  carve_grammars -->|"e70587fd"| carve
  carve_rs -->|"package = carve…"| carve
  carve_php -->|"?"| carve
  carve_js -->|"pending #6894"| carve
  carve -->|"a90ab7ec"| carve_js
  carve -->|"?"| carve_rs
  carve_rs -->|"8809210e"| carve_wasm
  carve_rb -->|"?"| carve_wasm
  carve -->|"?"| carve_wasm
  carve -->|"1c8d5679"| carve_lsp
  carve_js -->|"5e42377b"| carve_lsp
  carve -->|"1c8d5679"| carve_grammars
  carve_js -->|"a5a7bbd2"| carve_grammars
  carve_js -->|"edd6e00a"| carve_components
  carve_rs -->|"efbd280c"| carve_py
  carve -->|"?"| carve_py
  carve_rs -->|"?"| carve_go
  carve -->|"?"| carve_go
  carve_rs -->|"f2c71621"| carve_rb
  carve -->|"?"| carve_rb
  carve_rs -->|"pending #297"| carve_rb
  classDef ok fill:#d7f5dd,stroke:#2a7d4f,color:#0b3d22
  classDef old fill:#fdf3c8,stroke:#a07c17,color:#4a3a06
  classDef range fill:#e6eefc,stroke:#3b6ea5,color:#12304f
  classDef loose fill:#fde6cf,stroke:#a35d17,color:#4a2906
  classDef bad fill:#fbdcdc,stroke:#a72020,color:#4a0d0d
  class carve bad
  class carve_js bad
  class carve_rs undefined
  class carve_wasm bad
  class carve_lsp bad
  class carve_grammars bad
  class carve_components bad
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
    carve_js__vite_plugin_carve["vite-plugin-carve"]
    carve_js__vite_plugin_carve["vite-plugin-carve"]
    carve_js__vscode_carve["vscode-carve"]
    carve_js__wp_carve["wp-carve"]
    carve_js__intellij_carve["intellij-carve"]
    carve_js__carve_wysiwyg["carve-wysiwyg"]
    carve_js__eleventy_carve["eleventy-carve"]
    carve_js__eleventy_carve["eleventy-carve"]
    carve_js__astro_carve["astro-carve"]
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
  end
  carve_js -->|"1d178d19"| carve_js__vite_plugin_carve
  carve_js -->|"pending #50"| carve_js__vite_plugin_carve
  carve_js -->|"a5a7bbd2"| carve_js__vscode_carve
  carve_js -->|"a5a7bbd2"| carve_js__wp_carve
  carve_js -->|"1d178d19"| carve_js__intellij_carve
  carve_js -->|"c25bccc9"| carve_js__carve_wysiwyg
  carve_js -->|"a8357641"| carve_js__eleventy_carve
  carve_js -->|"pending #66"| carve_js__eleventy_carve
  carve_js -->|"a8357641"| carve_js__astro_carve
  carve_js -->|"pending #60"| carve_js__astro_carve
  carve_js -->|"?"| carve_js__carve_bench
  carve_js -->|"42644b71"| carve_js__carve_skill
  carve_js -->|"fb271849"| carve_js__pandoc_carve
  carve_js -->|"?"| carve_js__sublime_carve_lsp
  carve_js -->|"2003ec43"| carve_js__carve_press
  carve_js -->|"0.1.17"| carve_js__homebrew_carve
  carve_js -->|"2003ec43"| carve_js__webpack_loader_carve
  carve_js -->|"fb271849"| carve_js__docusaurus_carve
  carve_js -->|"fb271849"| carve_js__obsidian_carve
  carve_js -->|"edd6e00a"| carve_js__carve_css
  carve_js -->|"edd6e00a"| carve_js__carve_mcp
  carve_js -->|"edd6e00a"| carve_js__carve_latex
  carve_js -->|"edd6e00a"| carve_js__carve_okf
  carve_js -->|"f60995a9"| carve_js__reveal_carve
  carve_js -->|"=0.2.0-0"| carve_js__reveal_carve
  carve_js -->|"pending #71"| carve_js__reveal_carve
  carve_js -->|"c5df77f6"| carve_js__carve_proofs
  carve_js -->|"6d02fa70"| carve_js__carve_proofs
  carve_js -->|"8fe00fd6"| carve_js__carve_proofs
  carve_js -->|"5001ebb0"| carve_js__carve_proofs
  carve_js -->|"00fed5fe"| carve_js__carve_compat
  carve_js -->|"0.1.16"| carve_js__carve_conformance
  carve_js -->|"42644b71"| carve_js__carve_conformance
  carve_js -->|"c5df77f6"| carve_js__carve_conformance
  carve_js -->|"6d02fa70"| carve_js__carve_conformance
  carve_js -->|"8fe00fd6"| carve_js__carve_conformance
  carve_js -->|"5001ebb0"| carve_js__carve_conformance
  carve_js -->|"0.1.14"| carve_js__carve_ast2_lab
  carve_js -->|"078dcb39"| carve_js__unified_carve
  subgraph fan_carve_grammars["uses carve-grammars"]
    carve_grammars(["carve-grammars"])
    carve_grammars__vscode_carve["vscode-carve"]
    carve_grammars__wp_carve["wp-carve"]
    carve_grammars__intellij_carve["intellij-carve"]
    carve_grammars__carve_wysiwyg["carve-wysiwyg"]
    carve_grammars__eleventy_carve["eleventy-carve"]
    carve_grammars__eleventy_carve["eleventy-carve"]
    carve_grammars__eleventy_carve["eleventy-carve"]
    carve_grammars__astro_carve["astro-carve"]
    carve_grammars__carve_press["carve-press"]
    carve_grammars__docusaurus_carve["docusaurus-carve"]
    carve_grammars__obsidian_carve["obsidian-carve"]
    carve_grammars__obsidian_carve["obsidian-carve"]
    carve_grammars__highlightjs_carve["highlightjs-carve"]
    carve_grammars__highlightjs_carve["highlightjs-carve"]
    carve_grammars__pygments_carve["pygments-carve"]
    carve_grammars__reveal_carve["reveal-carve"]
    carve_grammars__emacs_carve["emacs-carve"]
  end
  carve_grammars -->|"558680dd"| carve_grammars__vscode_carve
  carve_grammars -->|"cd7f05fa"| carve_grammars__wp_carve
  carve_grammars -->|"558680dd"| carve_grammars__intellij_carve
  carve_grammars -->|"3eaab0b9"| carve_grammars__carve_wysiwyg
  carve_grammars -->|"5875ac2f"| carve_grammars__eleventy_carve
  carve_grammars -->|"^0.1.23"| carve_grammars__eleventy_carve
  carve_grammars -->|"pending #66"| carve_grammars__eleventy_carve
  carve_grammars -->|"5875ac2f"| carve_grammars__astro_carve
  carve_grammars -->|"0.1.24"| carve_grammars__carve_press
  carve_grammars -->|"5875ac2f"| carve_grammars__docusaurus_carve
  carve_grammars -->|"31215996"| carve_grammars__obsidian_carve
  carve_grammars -->|"carve-grammars"| carve_grammars__obsidian_carve
  carve_grammars -->|"8d1923ee"| carve_grammars__highlightjs_carve
  carve_grammars -->|"pending #64"| carve_grammars__highlightjs_carve
  carve_grammars -->|"5875ac2f"| carve_grammars__pygments_carve
  carve_grammars -->|"31215996"| carve_grammars__reveal_carve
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
    carve__carve_ast2_lab["carve-ast2-lab"]
  end
  carve -->|"1c8d5679"| carve__vscode_carve
  carve -->|"?"| carve__wp_carve
  carve -->|"dbcbbe12"| carve__intellij_carve
  carve -->|"?"| carve__symfony_carve
  carve -->|"?"| carve__hugo_carve
  carve -->|"?"| carve__shopware_carve
  carve -->|"?"| carve__laravel_carve
  carve -->|"26e9ff0c"| carve__carve_skill
  carve -->|"0.1.14"| carve__pandoc_carve
  carve -->|"?"| carve__carve_press
  carve -->|"?"| carve__carve_css
  carve -->|"eb8ffcdb"| carve__pygments_carve
  carve -->|"?"| carve__rouge_carve
  carve -->|"d20ebd94"| carve__carve_proofs
  carve -->|"d20ebd94"| carve__carve_conformance
  carve -->|"2d8e545e"| carve__carve_ast2_lab
  subgraph fan_carve_php["uses carve-php"]
    carve_php(["carve-php"])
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
  end
  carve_php -->|"dev-main#c82c14…"| carve_php__wp_carve
  carve_php -->|"dev-main#e8bca2…"| carve_php__symfony_carve
  carve_php -->|"dev-main#193e3a…"| carve_php__symfony_carve_demo
  carve_php -->|"dev-next2#0f547…"| carve_php__shopware_carve
  carve_php -->|"?"| carve_php__carve_bench
  carve_php -->|"dev-main#440e32…"| carve_php__carve_php_media_embed
  carve_php -->|"dev-main#e8bca2…"| carve_php__laravel_carve
  carve_php -->|"dev-main#193e3a…"| carve_php__laravel_carve_demo
  carve_php -->|"dev-main#6ceebc…"| carve_php__carve_php_chat
  carve_php -->|"dev-main#e8bca2…"| carve_php__tempest_carve
  carve_php -->|"dev-main#193e3a…"| carve_php__tempest_carve_demo
  carve_php -->|"dev-main#e8bca2…"| carve_php__cakephp_carve
  subgraph fan_carve_rs["uses carve-rs"]
    carve_rs(["carve-rs"])
    carve_rs__hugo_carve["hugo-carve"]
    carve_rs__carve_bench["carve-bench"]
    carve_rs__carve_bench["carve-bench"]
    carve_rs__homebrew_carve["homebrew-carve"]
    carve_rs__carve_mcp["carve-mcp"]
    carve_rs__carve_mcp["carve-mcp"]
    carve_rs__echo_carve["echo-carve"]
    carve_rs__echo_carve["echo-carve"]
    carve_rs__docling_carve["docling-carve"]
  end
  carve_rs -->|"?"| carve_rs__hugo_carve
  carve_rs -->|"0.1.14"| carve_rs__carve_bench
  carve_rs -->|"package = carve…"| carve_rs__carve_bench
  carve_rs -->|"0.1.14"| carve_rs__homebrew_carve
  carve_rs -->|"8388a5a4"| carve_rs__carve_mcp
  carve_rs -->|"0.1.14"| carve_rs__carve_mcp
  carve_rs -->|"8388a5a4"| carve_rs__echo_carve
  carve_rs -->|"pending #13"| carve_rs__echo_carve
  carve_rs -->|"284c05f3"| carve_rs__docling_carve
  subgraph fan_carve_css["uses carve-css"]
    carve_css(["carve-css"])
    carve_css__carve["carve"]
    carve_css__vscode_carve["vscode-carve"]
    carve_css__intellij_carve["intellij-carve"]
    carve_css__carve_wysiwyg["carve-wysiwyg"]
    carve_css__carve_pdf["carve-pdf"]
  end
  carve_css -->|"ad402980"| carve_css__carve
  carve_css -->|"ad402980"| carve_css__vscode_carve
  carve_css -->|"ad402980"| carve_css__intellij_carve
  carve_css -->|"ad402980"| carve_css__carve_wysiwyg
  carve_css -->|"f96a5e9"| carve_css__carve_pdf
  subgraph fan_carve_lsp["uses carve-lsp"]
    carve_lsp(["carve-lsp"])
    carve_lsp__vscode_carve["vscode-carve"]
    carve_lsp__intellij_carve["intellij-carve"]
    carve_lsp__sublime_carve_lsp["sublime-carve-lsp"]
    carve_lsp__obsidian_carve["obsidian-carve"]
  end
  carve_lsp -->|"5d1cb4f1"| carve_lsp__vscode_carve
  carve_lsp -->|"5950b7a4"| carve_lsp__intellij_carve
  carve_lsp -->|"9bdefb1e"| carve_lsp__sublime_carve_lsp
  carve_lsp -->|"9bdefb1e"| carve_lsp__obsidian_carve
  subgraph fan_carve_rb["uses carve-rb"]
    carve_rb(["carve-rb"])
    carve_rb__jekyll_carve["jekyll-carve"]
    carve_rb__jekyll_carve["jekyll-carve"]
    carve_rb__carve_hexapdf["carve-hexapdf"]
    carve_rb__carve_hexapdf["carve-hexapdf"]
  end
  carve_rb -->|"= 0.1.11"| carve_rb__jekyll_carve
  carve_rb -->|"pending #51"| carve_rb__jekyll_carve
  carve_rb -->|"= 0.1.1"| carve_rb__carve_hexapdf
  carve_rb -->|"pending #85"| carve_rb__carve_hexapdf
  subgraph fan_carve_py["uses carve-py"]
    carve_py(["carve-py"])
    carve_py__mkdocs_carve["mkdocs-carve"]
    carve_py__pdf_to_carve["pdf-to-carve"]
    carve_py__zensical_carve["zensical-carve"]
  end
  carve_py -->|"@ git+https://g…"| carve_py__mkdocs_carve
  carve_py -->|"@ git+https://g…"| carve_py__pdf_to_carve
  carve_py -->|"@ git+https://g…"| carve_py__zensical_carve
  subgraph fan_pygments_carve["uses pygments-carve"]
    pygments_carve(["pygments-carve"])
    pygments_carve__carve_pdf["carve-pdf"]
    pygments_carve__zensical_carve["zensical-carve"]
    pygments_carve__zensical_carve["zensical-carve"]
  end
  pygments_carve -->|"12843183"| pygments_carve__carve_pdf
  pygments_carve -->|"=0.1.3,0.2.0"| pygments_carve__zensical_carve
  pygments_carve -->|"pending #60"| pygments_carve__zensical_carve
  subgraph fan_tree_sitter_carve["uses tree-sitter-carve"]
    tree_sitter_carve(["tree-sitter-carve"])
    tree_sitter_carve__zed_carve["zed-carve"]
    tree_sitter_carve__helix_carve["helix-carve"]
  end
  tree_sitter_carve -->|"https://github.…"| tree_sitter_carve__zed_carve
  tree_sitter_carve -->|"?"| tree_sitter_carve__helix_carve
  subgraph fan_vite_plugin_carve["uses vite-plugin-carve"]
    vite_plugin_carve(["vite-plugin-carve"])
    vite_plugin_carve__carve["carve"]
  end
  vite_plugin_carve -->|"ac9ff163"| vite_plugin_carve__carve
  subgraph fan_carve_php_media_embed["uses carve-php-media-embed"]
    carve_php_media_embed(["carve-php-media-embed"])
    carve_php_media_embed__wp_carve["wp-carve"]
  end
  carve_php_media_embed -->|"dev-main#27498d…"| carve_php_media_embed__wp_carve
  subgraph fan_symfony_carve["uses symfony-carve"]
    symfony_carve(["symfony-carve"])
    symfony_carve__symfony_carve_demo["symfony-carve-demo"]
  end
  symfony_carve -->|"dev-main"| symfony_carve__symfony_carve_demo
  subgraph fan_carve_go["uses carve-go"]
    carve_go(["carve-go"])
    carve_go__hugo_carve["hugo-carve"]
  end
  carve_go -->|"?"| carve_go__hugo_carve
  subgraph fan_laravel_carve["uses laravel-carve"]
    laravel_carve(["laravel-carve"])
    laravel_carve__laravel_carve_demo["laravel-carve-demo"]
  end
  laravel_carve -->|"dev-main"| laravel_carve__laravel_carve_demo
  classDef ok fill:#d7f5dd,stroke:#2a7d4f,color:#0b3d22
  classDef old fill:#fdf3c8,stroke:#a07c17,color:#4a3a06
  classDef range fill:#e6eefc,stroke:#3b6ea5,color:#12304f
  classDef loose fill:#fde6cf,stroke:#a35d17,color:#4a2906
  classDef bad fill:#fbdcdc,stroke:#a72020,color:#4a0d0d
  class carve_js__vite_plugin_carve bad
  class carve_js__vscode_carve bad
  class carve_js__wp_carve bad
  class carve_js__intellij_carve bad
  class carve_js__carve_wysiwyg bad
  class carve_js__eleventy_carve bad
  class carve_js__astro_carve bad
  class carve_js__carve_bench undefined
  class carve_js__carve_skill bad
  class carve_js__pandoc_carve bad
  class carve_js__sublime_carve_lsp undefined
  class carve_js__carve_press bad
  class carve_js__homebrew_carve ok
  class carve_js__webpack_loader_carve bad
  class carve_js__docusaurus_carve bad
  class carve_js__obsidian_carve bad
  class carve_js__carve_css bad
  class carve_js__carve_mcp bad
  class carve_js__carve_latex bad
  class carve_js__carve_okf bad
  class carve_js__reveal_carve bad
  class carve_js__carve_proofs bad
  class carve_js__carve_compat bad
  class carve_js__carve_conformance bad
  class carve_js__carve_ast2_lab old
  class carve_js__unified_carve bad
  class carve_grammars__vscode_carve bad
  class carve_grammars__wp_carve bad
  class carve_grammars__intellij_carve bad
  class carve_grammars__carve_wysiwyg bad
  class carve_grammars__eleventy_carve bad
  class carve_grammars__astro_carve bad
  class carve_grammars__carve_press ok
  class carve_grammars__docusaurus_carve bad
  class carve_grammars__obsidian_carve bad
  class carve_grammars__highlightjs_carve bad
  class carve_grammars__pygments_carve bad
  class carve_grammars__reveal_carve bad
  class carve_grammars__emacs_carve undefined
  class carve__vscode_carve bad
  class carve__wp_carve undefined
  class carve__intellij_carve bad
  class carve__symfony_carve undefined
  class carve__hugo_carve undefined
  class carve__shopware_carve undefined
  class carve__laravel_carve undefined
  class carve__carve_skill bad
  class carve__pandoc_carve ok
  class carve__carve_press undefined
  class carve__carve_css undefined
  class carve__pygments_carve bad
  class carve__rouge_carve undefined
  class carve__carve_proofs bad
  class carve__carve_conformance bad
  class carve__carve_ast2_lab bad
  class carve_php__wp_carve range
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
  class carve_rs__hugo_carve undefined
  class carve_rs__carve_bench range
  class carve_rs__homebrew_carve ok
  class carve_rs__carve_mcp bad
  class carve_rs__echo_carve bad
  class carve_rs__docling_carve bad
  class carve_css__carve bad
  class carve_css__vscode_carve bad
  class carve_css__intellij_carve bad
  class carve_css__carve_wysiwyg bad
  class carve_css__carve_pdf bad
  class carve_lsp__vscode_carve bad
  class carve_lsp__intellij_carve bad
  class carve_lsp__sublime_carve_lsp bad
  class carve_lsp__obsidian_carve bad
  class carve_rb__jekyll_carve range
  class carve_rb__carve_hexapdf range
  class carve_py__mkdocs_carve range
  class carve_py__pdf_to_carve range
  class carve_py__zensical_carve range
  class pygments_carve__carve_pdf bad
  class pygments_carve__zensical_carve range
  class tree_sitter_carve__zed_carve loose
  class tree_sitter_carve__helix_carve undefined
  class vite_plugin_carve__carve bad
  class carve_php_media_embed__wp_carve range
  class symfony_carve__symfony_carve_demo range
  class carve_go__hugo_carve undefined
  class laravel_carve__laravel_carve_demo range
```

## Every edge, worst first

| Consumer | Depends on | Declared | Resolves to | Verdict | Note |
|---|---|---|---|---|---|
| `astro-carve` | `carve-js` | `github:markup-carve/carve-js#a8357641996c7a…` | `a8357641` | 🔴 not a release | 1179 past 0.1.17, 277 behind main |
| `astro-carve` | `carve-grammars` | `github:markup-carve/carve-grammars#5875ac2f…` | `5875ac2f` | 🔴 not a release | 51 past v0.1.24, 31 behind main |
| `astro-carve` | `carve-js` | `github:markup-carve/carve-js#2003ec4327a736…` | `2003ec43` | 🔴 not a release (pending astro-carve#60) | 1062 past 0.1.17, 394 behind main |
| `carve` | `carve-lsp` | `github:markup-carve/carve-lsp#d0875ced05f1c…` | `d0875ced` | 🔴 not a release | 14 past v0.1.17, 21 behind main |
| `carve` | `carve-js` | `github:markup-carve/carve-js#06565335d761f1…` | `06565335` | 🔴 not a release | 1268 past 0.1.17, 188 behind main |
| `carve` | `carve-css` | `github:markup-carve/carve-css#ad402980774f1…` | `ad402980` | 🔴 not a release | 8 past 0.1.10, 6 behind main |
| `carve` | `carve-grammars` | `github:markup-carve/carve-grammars#e70587fd…` | `e70587fd` | 🔴 not a release | 46 past v0.1.24, 36 behind main |
| `carve` | `vite-plugin-carve` | `git+https://github.com/markup-carve/vite-pl…` | `ac9ff163` | 🔴 not a release | 6 past 0.1.4, 3 behind main |
| `carve` | `carve-js` | `github:markup-carve/carve-js#0e36b16b1d7b9b…` | `0e36b16b` | 🔴 not a release (pending carve#6894) | 1216 past 0.1.17, 240 behind main |
| `carve-ast2-lab` | `carve` | `https://github.com/markup-carve/carve.git` | `2d8e545e` | 🔴 not a release | 956 BEHIND 0.1.14, 2269 behind main |
| `carve-compat` | `carve-js` | `git+https://github.com/markup-carve/carve-j…` | `00fed5fe` | 🔴 not a release | 1889 BEHIND 0.1.17, 3345 behind main |
| `carve-components` | `carve-js` | `git+https://github.com/markup-carve/carve-j…` | `edd6e00a` | 🔴 not a release | 853 past 0.1.17, 603 behind main |
| `carve-conformance` | `carve` | `https://github.com/markup-carve/carve.git` | `d20ebd94` | 🔴 not a release | 1866 BEHIND 0.1.14, 3179 behind main |
| `carve-conformance` | `carve-js` | `github:markup-carve/carve-js#42644b716ea55e…` | `42644b71` | 🔴 not a release | 1099 past 0.1.17, 357 behind main |
| `carve-conformance` | `carve-js` | `github:markup-carve/carve-js#c5df77f658c80a…` | `c5df77f6` | 🔴 not a release | 2073 BEHIND 0.1.17, 3529 behind main |
| `carve-conformance` | `carve-js` | `github:markup-carve/carve-js#6d02fa7062dd03…` | `6d02fa70` | 🔴 not a release | 1933 BEHIND 0.1.17, 3389 behind main |
| `carve-conformance` | `carve-js` | `github:markup-carve/carve-js#8fe00fd672e1d9…` | `8fe00fd6` | 🔴 not a release | 1 past 0.1.17, 3418 behind main |
| `carve-conformance` | `carve-js` | `github:markup-carve/carve-js#5001ebb049eda7…` | `5001ebb0` | 🔴 not a release | 1957 BEHIND 0.1.17, 3413 behind main |
| `carve-css` | `carve-js` | `github:markup-carve/carve-js#edd6e00a76729c…` | `edd6e00a` | 🔴 not a release | 853 past 0.1.17, 603 behind main |
| `carve-grammars` | `carve` | `https://github.com/markup-carve/carve` | `1c8d5679` | 🔴 not a release | 1101 past 0.1.14, 212 behind main |
| `carve-grammars` | `carve-js` | `github:markup-carve/carve-js#a5a7bbd2c47487…` | `a5a7bbd2` | 🔴 not a release | 1139 past 0.1.17, 317 behind main |
| `carve-js` | `carve` | `https://github.com/markup-carve/carve.git` | `a90ab7ec` | 🔴 not a release | 1296 past 0.1.14, 17 behind main |
| `carve-latex` | `carve-js` | `github:markup-carve/carve-js#edd6e00a76729c…` | `edd6e00a` | 🔴 not a release | 853 past 0.1.17, 603 behind main |
| `carve-lsp` | `carve` | `https://github.com/markup-carve/carve.git` | `1c8d5679` | 🔴 not a release | 1101 past 0.1.14, 212 behind main |
| `carve-lsp` | `carve-js` | `github:markup-carve/carve-js#5e42377b25432f…` | `5e42377b` | 🔴 not a release | 1218 past 0.1.17, 238 behind main |
| `carve-mcp` | `carve-js` | `github:markup-carve/carve-js#edd6e00a76729c…` | `edd6e00a` | 🔴 not a release | 853 past 0.1.17, 603 behind main |
| `carve-mcp` | `carve-rs` | `https://github.com/markup-carve/carve-rs#83…` | `8388a5a4` | 🔴 not a release | 196 past 0.1.14, 465 behind main |
| `carve-okf` | `carve-js` | `github:markup-carve/carve-js#edd6e00a76729c…` | `edd6e00a` | 🔴 not a release | 853 past 0.1.17, 603 behind main |
| `carve-pdf` | `pygments-carve` | `pygments-carve@12843183ed7cc2293294cdf6eb55…` | `12843183` | 🔴 not a release | vendored in lib/carve_lexer.py, 5 past 0.1.5, 14 behind main |
| `carve-pdf` | `carve-css` | `carve-css@f96a5e9` | `f96a5e9` | 🔴 not a release | vendored in themes/carve-css/UPSTREAM.md, 0 past 0.1.10, 30 behind main |
| `carve-press` | `carve-js` | `github:markup-carve/carve-js#2003ec4327a736…` | `2003ec43` | 🔴 not a release | 1062 past 0.1.17, 394 behind main |
| `carve-proofs` | `carve` | `https://github.com/markup-carve/carve.git` | `d20ebd94` | 🔴 not a release | 1866 BEHIND 0.1.14, 3179 behind main |
| `carve-proofs` | `carve-js` | `github:markup-carve/carve-js#c5df77f658c80a…` | `c5df77f6` | 🔴 not a release | 2073 BEHIND 0.1.17, 3529 behind main |
| `carve-proofs` | `carve-js` | `github:markup-carve/carve-js#6d02fa7062dd03…` | `6d02fa70` | 🔴 not a release | 1933 BEHIND 0.1.17, 3389 behind main |
| `carve-proofs` | `carve-js` | `github:markup-carve/carve-js#8fe00fd672e1d9…` | `8fe00fd6` | 🔴 not a release | 1 past 0.1.17, 3418 behind main |
| `carve-proofs` | `carve-js` | `github:markup-carve/carve-js#5001ebb049eda7…` | `5001ebb0` | 🔴 not a release | 1957 BEHIND 0.1.17, 3413 behind main |
| `carve-py` | `carve-rs` | `https://github.com/markup-carve/carve-rs#ef…` | `efbd280c` | 🔴 not a release | 337 past 0.1.14, 324 behind main |
| `carve-rb` | `carve-rs` | `https://github.com/markup-carve/carve-rs#f2…` | `f2c71621` | 🔴 not a release | 493 past 0.1.14, 168 behind main |
| `carve-rb` | `carve-rs` | `https://github.com/markup-carve/carve-rs#41…` | `41596a52` | 🔴 not a release (pending carve-rb#297) | 468 past 0.1.14, 193 behind main |
| `carve-skill` | `carve` | `https://github.com/markup-carve/carve.git` | `26e9ff0c` | 🔴 not a release | 1078 past 0.1.14, 235 behind main |
| `carve-skill` | `carve-js` | `github:markup-carve/carve-js#42644b716ea55e…` | `42644b71` | 🔴 not a release | 1099 past 0.1.17, 357 behind main |
| `carve-wasm` | `carve-rs` | `https://github.com/markup-carve/carve-rs#88…` | `8809210e` | 🔴 not a release | 415 past 0.1.14, 246 behind main |
| `carve-wysiwyg` | `carve-js` | `github:markup-carve/carve-js#c25bccc979240d…` | `c25bccc9` | 🔴 not a release | 1065 past 0.1.17, 391 behind main |
| `carve-wysiwyg` | `carve-css` | `github:markup-carve/carve-css#ad402980774f1…` | `ad402980` | 🔴 not a release | 8 past 0.1.10, 6 behind main |
| `carve-wysiwyg` | `carve-grammars` | `github:markup-carve/carve-grammars#3eaab0b9…` | `3eaab0b9` | 🔴 not a release | 23 past v0.1.24, 59 behind main |
| `docling-carve` | `carve-rs` | `https://github.com/markup-carve/carve-rs#28…` | `284c05f3` | 🔴 not a release | 195 past 0.1.14, 466 behind main |
| `docusaurus-carve` | `carve-js` | `github:markup-carve/carve-js#fb2718493f3bcb…` | `fb271849` | 🔴 not a release | 857 past 0.1.17, 599 behind main |
| `docusaurus-carve` | `carve-grammars` | `github:markup-carve/carve-grammars#5875ac2f…` | `5875ac2f` | 🔴 not a release | 51 past v0.1.24, 31 behind main |
| `echo-carve` | `carve-rs` | `https://github.com/markup-carve/carve-rs.gi…` | `8388a5a4` | 🔴 not a release | 196 past 0.1.14, 465 behind main |
| `echo-carve` | `carve-rs` | `https://github.com/markup-carve/carve-rs.gi…` | `68e75bda` | 🔴 not a release (pending echo-carve#13) | 24 BEHIND 0.1.14, 685 behind main |
| `eleventy-carve` | `carve-js` | `github:markup-carve/carve-js#a8357641996c7a…` | `a8357641` | 🔴 not a release | 1179 past 0.1.17, 277 behind main |
| `eleventy-carve` | `carve-grammars` | `github:markup-carve/carve-grammars#5875ac2f…` | `5875ac2f` | 🔴 not a release | 51 past v0.1.24, 31 behind main |
| `eleventy-carve` | `carve-js` | `github:markup-carve/carve-js#2003ec4327a736…` | `2003ec43` | 🔴 not a release (pending eleventy-carve#66) | 1062 past 0.1.17, 394 behind main |
| `highlightjs-carve` | `carve-grammars` | `github:markup-carve/carve-grammars#8d1923ee` | `8d1923ee` | 🔴 not a release | 62 past v0.1.24, 20 behind main |
| `highlightjs-carve` | `carve-grammars` | `github:markup-carve/carve-grammars#31215996` | `31215996` | 🔴 not a release (pending highlightjs-carve#64) | 16 past v0.1.24, 66 behind main |
| `intellij-carve` | `carve` | `https://github.com/markup-carve/carve` | `dbcbbe12` | 🔴 not a release | 1206 past 0.1.14, 107 behind main |
| `intellij-carve` | `carve-lsp` | `github:markup-carve/carve-lsp#5950b7a420ddb…` | `5950b7a4` | 🔴 not a release | 33 past v0.1.17, 0 behind main |
| `intellij-carve` | `carve-css` | `carve-css@ad402980774f107c239cc03afc13f8e18…` | `ad402980` | 🔴 not a release | vendored in src/main/resources/css/contrast.css, 8 past 0.1.10, 6 behind main |
| `intellij-carve` | `carve-js` | `carve-js@1d178d19b6171150dc1156c9dd92cbfca3…` | `1d178d19` | 🔴 not a release | vendored in src/main/resources/js/carve.iife.js, 1249 past 0.1.17, 207 behind main |
| `intellij-carve` | `carve-grammars` | `carve-grammars@558680dd08616f3bb30a83d069e1…` | `558680dd` | 🔴 not a release | vendored in tools/vendor-preview-assets.sh, 34 past v0.1.24, 48 behind main |
| `obsidian-carve` | `carve-js` | `github:markup-carve/carve-js#fb2718493f3bcb…` | `fb271849` | 🔴 not a release | 857 past 0.1.17, 599 behind main |
| `obsidian-carve` | `carve-grammars` | `github:markup-carve/carve-grammars#31215996…` | `31215996` | 🔴 not a release | 16 past v0.1.24, 66 behind main |
| `obsidian-carve` | `carve-lsp` | `github:markup-carve/carve-lsp#9bdefb1ec81fa…` | `9bdefb1e` | 🔴 not a release | 10 past v0.1.17, 25 behind main |
| `pandoc-carve` | `carve-js` | `github:markup-carve/carve-js#fb2718493f3bcb…` | `fb271849` | 🔴 not a release | 857 past 0.1.17, 599 behind main |
| `pygments-carve` | `carve` | `https://github.com/markup-carve/carve.git` | `eb8ffcdb` | 🔴 not a release | 963 past 0.1.14, 350 behind main |
| `pygments-carve` | `carve-grammars` | `https://github.com/markup-carve/carve-gramm…` | `5875ac2f` | 🔴 not a release | 51 past v0.1.24, 31 behind main |
| `reveal-carve` | `carve-grammars` | `github:markup-carve/carve-grammars#31215996…` | `31215996` | 🔴 not a release | 16 past v0.1.24, 66 behind main |
| `reveal-carve` | `carve-js` | `github:markup-carve/carve-js#f60995a9b75963…` | `f60995a9` | 🔴 not a release | 1070 past 0.1.17, 386 behind main |
| `sublime-carve-lsp` | `carve-lsp` | `github:markup-carve/carve-lsp#9bdefb1ec81fa…` | `9bdefb1e` | 🔴 not a release | 10 past v0.1.17, 25 behind main |
| `unified-carve` | `carve-js` | `github:markup-carve/carve-js#078dcb39c6e2c5…` | `078dcb39` | 🔴 not a release | 1063 past 0.1.17, 393 behind main |
| `vite-plugin-carve` | `carve-js` | `github:markup-carve/carve-js#1d178d19b61711…` | `1d178d19` | 🔴 not a release | 1249 past 0.1.17, 207 behind main |
| `vite-plugin-carve` | `carve-js` | `github:markup-carve/carve-js#edd6e00a76729c…` | `edd6e00a` | 🔴 not a release (pending vite-plugin-carve#50) | 853 past 0.1.17, 603 behind main |
| `vscode-carve` | `carve` | `https://github.com/markup-carve/carve` | `1c8d5679` | 🔴 not a release | 1101 past 0.1.14, 212 behind main |
| `vscode-carve` | `carve-js` | `github:markup-carve/carve-js#a5a7bbd2c47487…` | `a5a7bbd2` | 🔴 not a release | 1139 past 0.1.17, 317 behind main |
| `vscode-carve` | `carve-lsp` | `github:markup-carve/carve-lsp#5d1cb4f1ff8ef…` | `5d1cb4f1` | 🔴 not a release | 15 past v0.1.17, 20 behind main |
| `vscode-carve` | `carve-css` | `github:markup-carve/carve-css#ad402980774f1…` | `ad402980` | 🔴 not a release | 8 past 0.1.10, 6 behind main |
| `vscode-carve` | `carve-grammars` | `github:markup-carve/carve-grammars#558680dd…` | `558680dd` | 🔴 not a release | 34 past v0.1.24, 48 behind main |
| `webpack-loader-carve` | `carve-js` | `github:markup-carve/carve-js#2003ec4327a736…` | `2003ec43` | 🔴 not a release | 1062 past 0.1.17, 394 behind main |
| `wp-carve` | `carve-js` | `github:markup-carve/carve-js#a5a7bbd2c47487…` | `a5a7bbd2` | 🔴 not a release | 1139 past 0.1.17, 317 behind main |
| `wp-carve` | `carve-grammars` | `github:markup-carve/carve-grammars#cd7f05fa…` | `cd7f05fa` | 🔴 not a release | 52 past v0.1.24, 30 behind main |
| `obsidian-carve` | `carve-grammars` | `carve-grammars` | - | 🟠 unpinned-vendor | vendored in scripts/no-git-dependencies.mjs, header names no commit |
| `zed-carve` | `tree-sitter-carve` | `https://github.com/markup-carve/tree-sitter…` | - | 🟠 unpinned | no ref: tracks the default branch |
| `carve-ast2-lab` | `carve-js` | `0.1.14` | `0.1.14` | 🟡 older release | latest release is 0.1.17 |
| `carve-conformance` | `carve-js` | `github:markup-carve/carve-js#130a0423658b74…` | `0.1.16` | 🟡 older release | the 0.1.16 tag; latest is 0.1.17 |
| `cakephp-carve` | `carve-php` | `dev-main#e8bca22808e43a2ca75b3bf46006b716db…` | `dev-main#e8bca22808e43a2ca75b3bf46006b716db3f7f34` | 🟦 range | a range floats to whatever the registry serves |
| `carve` | `carve-rs` | `{ package = "carve-lang", path = "../../eng…` | `{ package = "carve-lang", path = "../../engines/carve-rs" }` | 🟦 range | a range floats to whatever the registry serves |
| `carve` | `carve-php` | `-` | - | 🔗 undeclared | named in .github/workflows/conformance-numbers.yml, not in any manifest |
| `carve-bench` | `carve-rs` | `{ package = "carve-lang", path = "../../.en…` | `{ package = "carve-lang", path = "../../.engines/carve-rs" }` | 🟦 range | a range floats to whatever the registry serves |
| `carve-bench` | `carve-js` | `-` | - | 🔗 undeclared | named in .github/workflows/perf-nightly.yml, not in any manifest |
| `carve-bench` | `carve-php` | `-` | - | 🔗 undeclared | named in .github/workflows/perf-nightly.yml, not in any manifest |
| `carve-css` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `carve-go` | `carve-rs` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `carve-go` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `carve-hexapdf` | `carve-rb` | `>= 0.1.1` | `>= 0.1.1` | 🟦 range | a range floats to whatever the registry serves |
| `carve-hexapdf` | `carve-rb` | `>= 0.2.0` | `>= 0.2.0` | 🟦 range (pending carve-hexapdf#85) | a range floats to whatever the registry serves |
| `carve-php-chat` | `carve-php` | `dev-main#6ceebc52181efc1f5dfe6f5e7964b75c43…` | `dev-main#6ceebc52181efc1f5dfe6f5e7964b75c43f13a90` | 🟦 range | a range floats to whatever the registry serves |
| `carve-php-media-embed` | `carve-php` | `dev-main#440e3274753acc37b621014ce1e3bf06c8…` | `dev-main#440e3274753acc37b621014ce1e3bf06c864b6d9` | 🟦 range | a range floats to whatever the registry serves |
| `carve-press` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `carve-py` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `carve-rb` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/binding-parity.yml, not in any manifest |
| `carve-rs` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/engine.yml, not in any manifest |
| `carve-wasm` | `carve-rb` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `carve-wasm` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `eleventy-carve` | `carve-grammars` | `^0.1.23` | `^0.1.23` | 🟦 range | a range floats to whatever the registry serves |
| `eleventy-carve` | `carve-grammars` | `^0.2` | `^0.2` | 🟦 range (pending eleventy-carve#66) | a range floats to whatever the registry serves |
| `emacs-carve` | `carve-grammars` | `-` | - | 🔗 undeclared | declared by hand: tests/lib/block-battery.json is carve-grammars' block battery, copied with no provenance header and no CI check; only a code comment records where it came from |
| `helix-carve` | `tree-sitter-carve` | `-` | - | 🔗 undeclared | named in .github/workflows/grammar-drift.yml, not in any manifest |
| `hugo-carve` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `hugo-carve` | `carve-go` | `-` | - | 🔗 undeclared | named in .github/workflows/engine-drift.yml, not in any manifest |
| `hugo-carve` | `carve-rs` | `-` | - | 🔗 undeclared | named in .github/workflows/engine-drift.yml, not in any manifest |
| `jekyll-carve` | `carve-rb` | `>= 0.1.11` | `>= 0.1.11` | 🟦 range | a range floats to whatever the registry serves |
| `jekyll-carve` | `carve-rb` | `>= 0.2.0` | `>= 0.2.0` | 🟦 range (pending jekyll-carve#51) | a range floats to whatever the registry serves |
| `laravel-carve` | `carve-php` | `dev-main#e8bca22808e43a2ca75b3bf46006b716db…` | `dev-main#e8bca22808e43a2ca75b3bf46006b716db3f7f34` | 🟦 range | a range floats to whatever the registry serves |
| `laravel-carve` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/engine-drift.yml, not in any manifest |
| `laravel-carve-demo` | `carve-php` | `dev-main#193e3a327c8da535cd5319271ba9ccdd92…` | `dev-main#193e3a327c8da535cd5319271ba9ccdd928d54bf` | 🟦 range | a range floats to whatever the registry serves |
| `laravel-carve-demo` | `laravel-carve` | `dev-main` | `dev-main` | 🟦 range | a range floats to whatever the registry serves |
| `mkdocs-carve` | `carve-py` | `@ git+https://github.com/markup-carve/carve…` | `@ git+https://github.com/markup-carve/carve-py@8444f42cb4c2a73517be9781144f57d8fff5960d` | 🟦 range | a range floats to whatever the registry serves |
| `pdf-to-carve` | `carve-py` | `@ git+https://github.com/markup-carve/carve…` | `@ git+https://github.com/markup-carve/carve-py@8444f42cb4c2a73517be9781144f57d8fff5960d` | 🟦 range | a range floats to whatever the registry serves |
| `reveal-carve` | `carve-js` | `>=0.2.0-0` | `>=0.2.0-0` | 🟦 range | a range floats to whatever the registry serves |
| `reveal-carve` | `carve-js` | `^0.2` | `^0.2` | 🟦 range (pending reveal-carve#71) | a range floats to whatever the registry serves |
| `rouge-carve` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `shopware-carve` | `carve-php` | `dev-next2#0f547121adf666fda67828ab37a6d9e2f…` | `dev-next2#0f547121adf666fda67828ab37a6d9e2fd70d418` | 🟦 range | a range floats to whatever the registry serves |
| `shopware-carve` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/engine-drift.yml, not in any manifest |
| `sublime-carve-lsp` | `carve-js` | `-` | - | 🔗 undeclared | named in .github/workflows/engine-drift.yml, not in any manifest |
| `symfony-carve` | `carve-php` | `dev-main#e8bca22808e43a2ca75b3bf46006b716db…` | `dev-main#e8bca22808e43a2ca75b3bf46006b716db3f7f34` | 🟦 range | a range floats to whatever the registry serves |
| `symfony-carve` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/engine-drift.yml, not in any manifest |
| `symfony-carve-demo` | `carve-php` | `dev-main#193e3a327c8da535cd5319271ba9ccdd92…` | `dev-main#193e3a327c8da535cd5319271ba9ccdd928d54bf` | 🟦 range | a range floats to whatever the registry serves |
| `symfony-carve-demo` | `symfony-carve` | `dev-main` | `dev-main` | 🟦 range | a range floats to whatever the registry serves |
| `tempest-carve` | `carve-php` | `dev-main#e8bca22808e43a2ca75b3bf46006b716db…` | `dev-main#e8bca22808e43a2ca75b3bf46006b716db3f7f34` | 🟦 range | a range floats to whatever the registry serves |
| `tempest-carve-demo` | `carve-php` | `dev-main#193e3a327c8da535cd5319271ba9ccdd92…` | `dev-main#193e3a327c8da535cd5319271ba9ccdd928d54bf` | 🟦 range | a range floats to whatever the registry serves |
| `wp-carve` | `carve-php` | `dev-main#c82c14f20e85479a5f44da1f5bc281ccd2…` | `dev-main#c82c14f20e85479a5f44da1f5bc281ccd20e8236` | 🟦 range | a range floats to whatever the registry serves |
| `wp-carve` | `carve-php-media-embed` | `dev-main#27498d470f6c4dd8bffd6cee271ef9af58…` | `dev-main#27498d470f6c4dd8bffd6cee271ef9af5811dca7` | 🟦 range | a range floats to whatever the registry serves |
| `wp-carve` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `zensical-carve` | `carve-py` | `@ git+https://github.com/markup-carve/carve…` | `@ git+https://github.com/markup-carve/carve-py@8444f42cb4c2a73517be9781144f57d8fff5960d` | 🟦 range | a range floats to whatever the registry serves |
| `zensical-carve` | `pygments-carve` | `>=0.1.3,<0.2.0` | `>=0.1.3,<0.2.0` | 🟦 range | a range floats to whatever the registry serves |
| `zensical-carve` | `pygments-carve` | `>=0.2,<0.3` | `>=0.2,<0.3` | 🟦 range (pending zensical-carve#60) | a range floats to whatever the registry serves |
| `carve-bench` | `carve-rs` | `=0.1.14` | `0.1.14` | ✅ released | pinned at the latest release |
| `carve-mcp` | `carve-rs` | `=0.1.14` | `0.1.14` | ✅ released | pinned at the latest release |
| `carve-press` | `carve-grammars` | `0.1.24` | `0.1.24` | ✅ released | pinned at the latest release |
| `homebrew-carve` | `carve-rs` | `carve-rs@0.1.14` | `0.1.14` | ✅ released | pinned to a tag |
| `homebrew-carve` | `carve-js` | `0.1.17` | `0.1.17` | ✅ released | pinned at the latest release |
| `pandoc-carve` | `carve` | `https://github.com/markup-carve/carve` | `0.1.14` | ✅ released | the tag itself |

## No org dependency DECLARED

These declare nothing in a manifest. Several still depend on the org - a vendored grammar, an embedded wasm build, a copied query file - and that kind of dependency is invisible here by construction. Absence from the table above is not independence.

`.github`, `awesome-carve`, `carve-php`, `tree-sitter-carve`, `vim-carve`, `sublime-carve`, `carve-sile`, `pandoc-format-fidelity`, `zensical-carve-demo`, `tempest-highlight-carve`

