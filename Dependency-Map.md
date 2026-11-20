# Dependency Map

Every dependency one `markup-carve` repo declares on another, read from the manifests rather than from prose, with what the pin actually resolves to.

**Generated - do not edit by hand.** `node tools/dependency-map.mjs` in the `carve` repo. The narrative half of the ecosystem lives on [Home](Home), which is hand-written on purpose; this page is only the part a machine can re-derive.

Read 71 repositories, 207 edges, from each repository's default branch.

## Release order

The graphs further down show every edge, which is what makes them complete and what makes them hard to read as an ORDER. This is the same data layered: a repo may be released once everything it depends on has been.

Within a stage there is no order - those repos do not depend on each other, so they go in parallel or not at all. Across stages the order binds: releasing against an unreleased dependency ships a build no release names. The trailing count is commits past that repo's own latest tag, so it says a release is possible, not that one is warranted - the CHANGELOG says that.

```text
STAGE 0  the spec - everything downstream verifies against it
  carve                    0.1.14     +7  <- carve-js (carve#6087 pending), carve-grammars (carve#6087 pending)

STAGE 1  everything that pins only the spec
  carve-js                 0.1.17     +2

STAGE 2
  from carve-js
    ├── carve-compat             UNRELEASED
    ├── carve-components         0.1.4        <- carve-js (carve-components#44 pending)
    ├── carve-css                0.1.10       <- carve-js (carve-css#75 pending)  ~ carve
    ├── carve-latex              0.1.4        <- carve-js (carve-latex#46 pending)
    ├── carve-lsp                v0.1.16      <- carve-js (carve-lsp#653 pending)
    ├── carve-okf                0.1.2        <- carve-js (carve-okf#29 pending)
    ├── unified-carve            UNRELEASED   <- carve-js (unified-carve#3 pending)
    ├── vite-plugin-carve        0.1.4        <- carve-js (vite-plugin-carve#44 pending)
    └── webpack-loader-carve     0.1.4        <- carve-js (webpack-loader-carve#34 pending)

STAGE 3
  carve                    0.1.14     +7  <- carve-js (carve#6087 pending), carve-grammars (carve#6087 pending)  <- carve-lsp  ~ carve-php, carve-rb, carve-rs
  sublime-carve-lsp        0.1.7        <- carve-lsp (sublime-carve-lsp#25 pending)  <- carve-lsp  ~ carve-js

STAGE 4
  carve-ast2-lab           UNRELEASED  <- carve, carve-js
  carve-conformance        UNRELEASED  <- carve, carve-js
  carve-grammars           v0.1.24      <- carve-js (carve-grammars#904 pending)  <- carve, carve-js
  carve-php                0.1.17     +2  <- carve  ~ carve-grammars
  carve-proofs             UNRELEASED  <- carve, carve-js
  carve-rs                 0.1.14     +4  <- carve  ~ carve-grammars
  carve-skill              0.1.9        <- carve-js (carve-skill#227 pending)  <- carve, carve-js
  pandoc-carve             0.1.13     +1  <- carve-js (pandoc-carve#295 pending), carve-js (pandoc-carve#278 pending)  <- carve, carve-js
  tree-sitter-carve        0.1.14     +2  <- carve, carve-js

STAGE 5
  astro-carve              0.1.5        <- carve-js (astro-carve#51 pending), carve-grammars (astro-carve#51 pending)  <- carve-grammars, carve-js
  cakephp-carve            0.1.4        <- carve-php (cakephp-carve#11 pending)  <- carve-php
  carve-mcp                0.1.13       <- carve-js (carve-mcp#134 pending), carve-rs (carve-mcp#134 pending)  <- carve, carve-js, carve-rs
  carve-php-chat           0.1.5        <- carve-php (carve-php-chat#32 pending)  <- carve-php
  carve-php-media-embed    0.1.7        <- carve-php (carve-php-media-embed#25 pending)  <- carve-php
  carve-press              v0.1.10      <- carve-js (carve-press#123 pending)  <- carve-grammars, carve-js  ~ carve
  carve-py                 v0.1.13      <- carve-rs (carve-py#132 pending)  <- carve-rs  ~ carve, carve-rb
  carve-rb                 v0.1.14      <- carve-rs (carve-rb#265 pending)  <- carve-rs  ~ carve
  carve-wasm               v0.1.12      <- carve-rs (carve-wasm#202 pending)  <- carve-rs  ~ carve, carve-rb
  carve-wysiwyg            UNRELEASED   <- carve-js (carve-wysiwyg#86 pending), carve-css (carve-wysiwyg#86 pending), carve-grammars (carve-wysiwyg#86 pending)  <- carve-css, carve-grammars, carve-js
  docling-carve            0.1.2        <- carve-rs (docling-carve#25 pending)  <- carve-rs
  docusaurus-carve         0.1.6        <- carve-js (docusaurus-carve#45 pending), carve-grammars (docusaurus-carve#45 pending)  <- carve-grammars, carve-js
  echo-carve               UNRELEASED   <- carve-rs (echo-carve#17 pending), carve-rs (echo-carve#13 pending)  <- carve-rs
  eleventy-carve           0.1.5        <- carve-js (eleventy-carve#51 pending), carve-grammars (eleventy-carve#51 pending)  <- carve-grammars, carve-js
  emacs-carve              0.1.11  <- carve-grammars
  highlightjs-carve        0.1.9        <- carve-grammars (highlightjs-carve#58 pending)  <- carve-grammars
  homebrew-carve           0.1.7  <- carve-js, carve-rs
  intellij-carve           0.1.19       <- carve-css (intellij-carve#308 pending), carve-js (intellij-carve#308 pending), carve-lsp (intellij-carve#308 pending)  <- carve, carve-css, carve-grammars, carve-js, carve-lsp
  laravel-carve            0.1.10       <- carve-php (laravel-carve#56 pending)  <- carve-php  ~ carve
  obsidian-carve           0.1.7        <- carve-js (obsidian-carve#106 pending), carve-grammars (obsidian-carve#106 pending), carve-lsp (obsidian-carve#106 pending)  <- carve-grammars, carve-js, carve-lsp
  pygments-carve           0.1.5  <- carve, carve-grammars
  reveal-carve             0.1.6        <- carve-grammars (reveal-carve#51 pending), carve-js (reveal-carve#51 pending), carve-js (reveal-carve#51 pending)  <- carve-grammars, carve-js
  shopware-carve           0.1.10       <- carve-php (shopware-carve#120 pending), carve-php (shopware-carve#113 pending)  <- carve-php  ~ carve
  symfony-carve            0.1.7        <- carve-php (symfony-carve#36 pending)  <- carve-php  ~ carve
  tempest-carve            0.1.3        <- carve-php (tempest-carve#26 pending)  <- carve-php
  vscode-carve             v0.1.18      <- carve-js (vscode-carve#450 pending), carve-lsp (vscode-carve#450 pending), carve-css (vscode-carve#450 pending), carve-grammars (vscode-carve#450 pending)  <- carve, carve-css, carve-grammars, carve-js, carve-lsp
  zed-carve                v0.1.9     +1  <- tree-sitter-carve

STAGE 6
  carve-hexapdf            v0.1.7  <- carve-rb
  carve-pdf                0.1.6        <- pygments-carve (carve-pdf#67 pending)  <- carve-css, pygments-carve  ~ carve
  jekyll-carve             v0.1.5  <- carve-rb
  mkdocs-carve             0.1.6        <- carve-py (mkdocs-carve#47 pending)  <- carve-py
  pdf-to-carve             v0.1.10      <- carve-py (pdf-to-carve#54 pending)  <- carve-py
  wp-carve                 0.1.13       <- carve-php (wp-carve#221 pending), carve-php-media-embed (wp-carve#221 pending), carve-js (wp-carve#221 pending), carve-grammars (wp-carve#221 pending)  <- carve-grammars, carve-js, carve-php, carve-php-media-embed  ~ carve
  zensical-carve           0.1.7        <- carve-py (zensical-carve#51 pending)  <- carve-py, pygments-carve

NOTHING DECLARED, BUT CI NAMES ONE  coupling rather than containment
  carve-go                 v0.1.11  ~ carve, carve-rs
  helix-carve              0.1.10     +1  ~ tree-sitter-carve
  hugo-carve               v0.1.7  ~ carve, carve-go, carve-rs
  rouge-carve              0.1.5  ~ carve

NOTHING FOUND EITHER WAY  release whenever, in any order
  carve-sile               UNRELEASED
  sublime-carve            0.1.13
  tempest-highlight-carve  0.1.4
  vim-carve                0.1.9      +1

NOT A RELEASE ARTIFACT  listed so an omission cannot pass for a broken query
  .github, awesome-carve, carve-bench <- carve-rs (carve-bench#116 pending), laravel-carve-demo <- carve-php (laravel-carve-demo#26 pending), laravel-carve (laravel-carve-demo#26 pending), pandoc-format-fidelity, symfony-carve-demo <- carve-php (symfony-carve-demo#31 pending), symfony-carve (symfony-carve-demo#31 pending), tempest-carve-demo <- carve-php (tempest-carve-demo#19 pending), zensical-carve-demo <- carve-py (zensical-carve-demo#9 pending), zensical-carve (zensical-carve-demo#9 pending), pygments-carve (zensical-carve-demo#9 pending)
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

🔴 not a release 68 · 🟠 unpinned 1 · 🟠 unpinned-vendor 1 · 🟡 older release 15 · 🟦 range 61 · 🔗 undeclared 26 · ✅ released 35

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
  carve_js -->|"dbde2f02"| carve
  carve_grammars -->|"v0.1.24"| carve
  carve_rs -->|"?"| carve
  carve_php -->|"?"| carve
  carve_rb -->|"?"| carve
  carve_js -->|"pending #6087"| carve
  carve_grammars -->|"pending #6087"| carve
  carve -->|"0.1.14"| carve_js
  carve -->|"0.1.14"| carve_php
  carve_grammars -->|"?"| carve_php
  carve -->|"0.1.14"| carve_rs
  carve_grammars -->|"?"| carve_rs
  carve_rs -->|"0.1.14"| carve_wasm
  carve_rb -->|"?"| carve_wasm
  carve -->|"?"| carve_wasm
  carve_rs -->|"pending #202"| carve_wasm
  carve -->|"0.1.14"| carve_lsp
  carve_js -->|"^0.1.16"| carve_lsp
  carve_js -->|"pending #653"| carve_lsp
  carve -->|"0.1.14"| carve_grammars
  carve_js -->|"0.1.17"| carve_grammars
  carve_js -->|"pending #904"| carve_grammars
  carve_js -->|"^0.1.16"| carve_components
  carve_js -->|"pending #44"| carve_components
  carve_rs -->|"0.1.14"| carve_py
  carve_rb -->|"?"| carve_py
  carve -->|"?"| carve_py
  carve_rs -->|"pending #132"| carve_py
  carve_rs -->|"?"| carve_go
  carve -->|"?"| carve_go
  carve_rs -->|"0.1.14"| carve_rb
  carve -->|"?"| carve_rb
  carve_rs -->|"pending #265"| carve_rb
  classDef ok fill:#d7f5dd,stroke:#2a7d4f,color:#0b3d22
  classDef old fill:#fdf3c8,stroke:#a07c17,color:#4a3a06
  classDef range fill:#e6eefc,stroke:#3b6ea5,color:#12304f
  classDef loose fill:#fde6cf,stroke:#a35d17,color:#4a2906
  classDef bad fill:#fbdcdc,stroke:#a72020,color:#4a0d0d
  class carve bad
  class carve_js ok
  class carve_php undefined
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
    carve_js__tree_sitter_carve["tree-sitter-carve"]
    carve_js__vite_plugin_carve["vite-plugin-carve"]
    carve_js__vite_plugin_carve["vite-plugin-carve"]
    carve_js__vscode_carve["vscode-carve"]
    carve_js__vscode_carve["vscode-carve"]
    carve_js__wp_carve["wp-carve"]
    carve_js__wp_carve["wp-carve"]
    carve_js__intellij_carve["intellij-carve"]
    carve_js__intellij_carve["intellij-carve"]
    carve_js__carve_wysiwyg["carve-wysiwyg"]
    carve_js__carve_wysiwyg["carve-wysiwyg"]
    carve_js__eleventy_carve["eleventy-carve"]
    carve_js__eleventy_carve["eleventy-carve"]
    carve_js__astro_carve["astro-carve"]
    carve_js__astro_carve["astro-carve"]
    carve_js__carve_bench["carve-bench"]
    carve_js__carve_skill["carve-skill"]
    carve_js__carve_skill["carve-skill"]
    carve_js__pandoc_carve["pandoc-carve"]
    carve_js__pandoc_carve["pandoc-carve"]
    carve_js__pandoc_carve["pandoc-carve"]
    carve_js__sublime_carve_lsp["sublime-carve-lsp"]
    carve_js__carve_press["carve-press"]
    carve_js__carve_press["carve-press"]
    carve_js__homebrew_carve["homebrew-carve"]
    carve_js__webpack_loader_carve["webpack-loader-carve"]
    carve_js__webpack_loader_carve["webpack-loader-carve"]
    carve_js__docusaurus_carve["docusaurus-carve"]
    carve_js__docusaurus_carve["docusaurus-carve"]
    carve_js__obsidian_carve["obsidian-carve"]
    carve_js__obsidian_carve["obsidian-carve"]
    carve_js__carve_css["carve-css"]
    carve_js__carve_css["carve-css"]
    carve_js__carve_mcp["carve-mcp"]
    carve_js__carve_mcp["carve-mcp"]
    carve_js__carve_latex["carve-latex"]
    carve_js__carve_latex["carve-latex"]
    carve_js__carve_okf["carve-okf"]
    carve_js__carve_okf["carve-okf"]
    carve_js__reveal_carve["reveal-carve"]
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
    carve_js__carve_ast2_lab["carve-ast2-lab"]
    carve_js__unified_carve["unified-carve"]
    carve_js__unified_carve["unified-carve"]
  end
  carve_js -->|"0.1.16"| carve_js__tree_sitter_carve
  carve_js -->|"^0.1.16"| carve_js__vite_plugin_carve
  carve_js -->|"pending #44"| carve_js__vite_plugin_carve
  carve_js -->|"0.1.17"| carve_js__vscode_carve
  carve_js -->|"pending #450"| carve_js__vscode_carve
  carve_js -->|"^0.1.17"| carve_js__wp_carve
  carve_js -->|"pending #221"| carve_js__wp_carve
  carve_js -->|"794d9642"| carve_js__intellij_carve
  carve_js -->|"pending #308"| carve_js__intellij_carve
  carve_js -->|"^0.1.17"| carve_js__carve_wysiwyg
  carve_js -->|"pending #86"| carve_js__carve_wysiwyg
  carve_js -->|"^0.1.17"| carve_js__eleventy_carve
  carve_js -->|"pending #51"| carve_js__eleventy_carve
  carve_js -->|"^0.1.17"| carve_js__astro_carve
  carve_js -->|"pending #51"| carve_js__astro_carve
  carve_js -->|"0.1.16"| carve_js__carve_bench
  carve_js -->|"0.1.16"| carve_js__carve_skill
  carve_js -->|"pending #227"| carve_js__carve_skill
  carve_js -->|"^0.1.17"| carve_js__pandoc_carve
  carve_js -->|"pending #295"| carve_js__pandoc_carve
  carve_js -->|"pending #278"| carve_js__pandoc_carve
  carve_js -->|"?"| carve_js__sublime_carve_lsp
  carve_js -->|"0.1.17"| carve_js__carve_press
  carve_js -->|"pending #123"| carve_js__carve_press
  carve_js -->|"0.1.17"| carve_js__homebrew_carve
  carve_js -->|"^0.1.16"| carve_js__webpack_loader_carve
  carve_js -->|"pending #34"| carve_js__webpack_loader_carve
  carve_js -->|"^0.1.17"| carve_js__docusaurus_carve
  carve_js -->|"pending #45"| carve_js__docusaurus_carve
  carve_js -->|"0.1.17"| carve_js__obsidian_carve
  carve_js -->|"pending #106"| carve_js__obsidian_carve
  carve_js -->|"0.1.16"| carve_js__carve_css
  carve_js -->|"pending #75"| carve_js__carve_css
  carve_js -->|"^0.1.16"| carve_js__carve_mcp
  carve_js -->|"pending #134"| carve_js__carve_mcp
  carve_js -->|"^0.1.16"| carve_js__carve_latex
  carve_js -->|"pending #46"| carve_js__carve_latex
  carve_js -->|"^0.1.16"| carve_js__carve_okf
  carve_js -->|"pending #29"| carve_js__carve_okf
  carve_js -->|"0.1.17"| carve_js__reveal_carve
  carve_js -->|"=0.1.16 0.2.0"| carve_js__reveal_carve
  carve_js -->|"pending #51"| carve_js__reveal_carve
  carve_js -->|"pending #51"| carve_js__reveal_carve
  carve_js -->|"c5df77f6"| carve_js__carve_proofs
  carve_js -->|"6d02fa70"| carve_js__carve_proofs
  carve_js -->|"8fe00fd6"| carve_js__carve_proofs
  carve_js -->|"5001ebb0"| carve_js__carve_proofs
  carve_js -->|"00fed5fe"| carve_js__carve_compat
  carve_js -->|"0.1.16"| carve_js__carve_conformance
  carve_js -->|"c5df77f6"| carve_js__carve_conformance
  carve_js -->|"6d02fa70"| carve_js__carve_conformance
  carve_js -->|"8fe00fd6"| carve_js__carve_conformance
  carve_js -->|"5001ebb0"| carve_js__carve_conformance
  carve_js -->|"0.1.14"| carve_js__carve_ast2_lab
  carve_js -->|"^0.1.15"| carve_js__unified_carve
  carve_js -->|"pending #3"| carve_js__unified_carve
  subgraph fan_carve_grammars["uses carve-grammars"]
    carve_grammars(["carve-grammars"])
    carve_grammars__vscode_carve["vscode-carve"]
    carve_grammars__vscode_carve["vscode-carve"]
    carve_grammars__wp_carve["wp-carve"]
    carve_grammars__wp_carve["wp-carve"]
    carve_grammars__intellij_carve["intellij-carve"]
    carve_grammars__carve_wysiwyg["carve-wysiwyg"]
    carve_grammars__carve_wysiwyg["carve-wysiwyg"]
    carve_grammars__eleventy_carve["eleventy-carve"]
    carve_grammars__eleventy_carve["eleventy-carve"]
    carve_grammars__astro_carve["astro-carve"]
    carve_grammars__astro_carve["astro-carve"]
    carve_grammars__carve_press["carve-press"]
    carve_grammars__docusaurus_carve["docusaurus-carve"]
    carve_grammars__docusaurus_carve["docusaurus-carve"]
    carve_grammars__obsidian_carve["obsidian-carve"]
    carve_grammars__obsidian_carve["obsidian-carve"]
    carve_grammars__obsidian_carve["obsidian-carve"]
    carve_grammars__highlightjs_carve["highlightjs-carve"]
    carve_grammars__highlightjs_carve["highlightjs-carve"]
    carve_grammars__pygments_carve["pygments-carve"]
    carve_grammars__reveal_carve["reveal-carve"]
    carve_grammars__reveal_carve["reveal-carve"]
    carve_grammars__emacs_carve["emacs-carve"]
  end
  carve_grammars -->|"b4f8c285"| carve_grammars__vscode_carve
  carve_grammars -->|"pending #450"| carve_grammars__vscode_carve
  carve_grammars -->|"^0.1.24"| carve_grammars__wp_carve
  carve_grammars -->|"pending #221"| carve_grammars__wp_carve
  carve_grammars -->|"32341bc7"| carve_grammars__intellij_carve
  carve_grammars -->|"^0.1.23"| carve_grammars__carve_wysiwyg
  carve_grammars -->|"pending #86"| carve_grammars__carve_wysiwyg
  carve_grammars -->|"^0.1.23"| carve_grammars__eleventy_carve
  carve_grammars -->|"pending #51"| carve_grammars__eleventy_carve
  carve_grammars -->|"^0.1.23"| carve_grammars__astro_carve
  carve_grammars -->|"pending #51"| carve_grammars__astro_carve
  carve_grammars -->|"0.1.24"| carve_grammars__carve_press
  carve_grammars -->|"^0.1.23"| carve_grammars__docusaurus_carve
  carve_grammars -->|"pending #45"| carve_grammars__docusaurus_carve
  carve_grammars -->|"0.1.23"| carve_grammars__obsidian_carve
  carve_grammars -->|"carve-grammars"| carve_grammars__obsidian_carve
  carve_grammars -->|"pending #106"| carve_grammars__obsidian_carve
  carve_grammars -->|"^0.1.24"| carve_grammars__highlightjs_carve
  carve_grammars -->|"pending #58"| carve_grammars__highlightjs_carve
  carve_grammars -->|"v0.1.23"| carve_grammars__pygments_carve
  carve_grammars -->|"^0.1.23"| carve_grammars__reveal_carve
  carve_grammars -->|"pending #51"| carve_grammars__reveal_carve
  carve_grammars -->|"?"| carve_grammars__emacs_carve
  subgraph fan_carve_php["uses carve-php"]
    carve_php(["carve-php"])
    carve_php__wp_carve["wp-carve"]
    carve_php__wp_carve["wp-carve"]
    carve_php__symfony_carve["symfony-carve"]
    carve_php__symfony_carve["symfony-carve"]
    carve_php__symfony_carve_demo["symfony-carve-demo"]
    carve_php__symfony_carve_demo["symfony-carve-demo"]
    carve_php__shopware_carve["shopware-carve"]
    carve_php__shopware_carve["shopware-carve"]
    carve_php__shopware_carve["shopware-carve"]
    carve_php__carve_bench["carve-bench"]
    carve_php__carve_php_media_embed["carve-php-media-embed"]
    carve_php__carve_php_media_embed["carve-php-media-embed"]
    carve_php__laravel_carve["laravel-carve"]
    carve_php__laravel_carve["laravel-carve"]
    carve_php__laravel_carve_demo["laravel-carve-demo"]
    carve_php__carve_php_chat["carve-php-chat"]
    carve_php__carve_php_chat["carve-php-chat"]
    carve_php__tempest_carve["tempest-carve"]
    carve_php__tempest_carve["tempest-carve"]
    carve_php__tempest_carve_demo["tempest-carve-demo"]
    carve_php__tempest_carve_demo["tempest-carve-demo"]
    carve_php__cakephp_carve["cakephp-carve"]
    carve_php__cakephp_carve["cakephp-carve"]
  end
  carve_php -->|"^0.1.17"| carve_php__wp_carve
  carve_php -->|"pending #221"| carve_php__wp_carve
  carve_php -->|"^0.1.17"| carve_php__symfony_carve
  carve_php -->|"pending #36"| carve_php__symfony_carve
  carve_php -->|"^0.1.17"| carve_php__symfony_carve_demo
  carve_php -->|"pending #31"| carve_php__symfony_carve_demo
  carve_php -->|"^0.1.17"| carve_php__shopware_carve
  carve_php -->|"pending #120"| carve_php__shopware_carve
  carve_php -->|"pending #113"| carve_php__shopware_carve
  carve_php -->|"0.1.17"| carve_php__carve_bench
  carve_php -->|"^0.1.17"| carve_php__carve_php_media_embed
  carve_php -->|"pending #25"| carve_php__carve_php_media_embed
  carve_php -->|"^0.1.17"| carve_php__laravel_carve
  carve_php -->|"pending #56"| carve_php__laravel_carve
  carve_php -->|"pending #26"| carve_php__laravel_carve_demo
  carve_php -->|"^0.1.17"| carve_php__carve_php_chat
  carve_php -->|"pending #32"| carve_php__carve_php_chat
  carve_php -->|"^0.1.17"| carve_php__tempest_carve
  carve_php -->|"pending #26"| carve_php__tempest_carve
  carve_php -->|"^0.1.17"| carve_php__tempest_carve_demo
  carve_php -->|"pending #19"| carve_php__tempest_carve_demo
  carve_php -->|"^0.1.17"| carve_php__cakephp_carve
  carve_php -->|"pending #11"| carve_php__cakephp_carve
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
  carve -->|"0.1.14"| carve__tree_sitter_carve
  carve -->|"0.1.14"| carve__vscode_carve
  carve -->|"?"| carve__wp_carve
  carve -->|"0.1.14"| carve__intellij_carve
  carve -->|"?"| carve__symfony_carve
  carve -->|"?"| carve__hugo_carve
  carve -->|"?"| carve__shopware_carve
  carve -->|"?"| carve__laravel_carve
  carve -->|"?"| carve__carve_pdf
  carve -->|"0.1.14"| carve__carve_skill
  carve -->|"0.1.14"| carve__pandoc_carve
  carve -->|"?"| carve__carve_press
  carve -->|"?"| carve__carve_css
  carve -->|"0.1.14"| carve__pygments_carve
  carve -->|"?"| carve__rouge_carve
  carve -->|"51c56315"| carve__carve_mcp
  carve -->|"d20ebd94"| carve__carve_proofs
  carve -->|"d20ebd94"| carve__carve_conformance
  carve -->|"2d8e545e"| carve__carve_ast2_lab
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
    carve_rs__echo_carve["echo-carve"]
    carve_rs__docling_carve["docling-carve"]
    carve_rs__docling_carve["docling-carve"]
  end
  carve_rs -->|"?"| carve_rs__hugo_carve
  carve_rs -->|"0.1.14"| carve_rs__carve_bench
  carve_rs -->|"pending #116"| carve_rs__carve_bench
  carve_rs -->|"0.1.14"| carve_rs__homebrew_carve
  carve_rs -->|"0.1.14"| carve_rs__carve_mcp
  carve_rs -->|"pending #134"| carve_rs__carve_mcp
  carve_rs -->|"0.1.11"| carve_rs__echo_carve
  carve_rs -->|"pending #17"| carve_rs__echo_carve
  carve_rs -->|"pending #13"| carve_rs__echo_carve
  carve_rs -->|"0.1.14"| carve_rs__docling_carve
  carve_rs -->|"pending #25"| carve_rs__docling_carve
  subgraph fan_carve_lsp["uses carve-lsp"]
    carve_lsp(["carve-lsp"])
    carve_lsp__vscode_carve["vscode-carve"]
    carve_lsp__vscode_carve["vscode-carve"]
    carve_lsp__intellij_carve["intellij-carve"]
    carve_lsp__intellij_carve["intellij-carve"]
    carve_lsp__intellij_carve["intellij-carve"]
    carve_lsp__sublime_carve_lsp["sublime-carve-lsp"]
    carve_lsp__sublime_carve_lsp["sublime-carve-lsp"]
    carve_lsp__obsidian_carve["obsidian-carve"]
    carve_lsp__obsidian_carve["obsidian-carve"]
  end
  carve_lsp -->|"0.1.16"| carve_lsp__vscode_carve
  carve_lsp -->|"pending #450"| carve_lsp__vscode_carve
  carve_lsp -->|"0.1.16"| carve_lsp__intellij_carve
  carve_lsp -->|"d2bf8641"| carve_lsp__intellij_carve
  carve_lsp -->|"pending #308"| carve_lsp__intellij_carve
  carve_lsp -->|"0.1.16"| carve_lsp__sublime_carve_lsp
  carve_lsp -->|"pending #25"| carve_lsp__sublime_carve_lsp
  carve_lsp -->|"0.1.16"| carve_lsp__obsidian_carve
  carve_lsp -->|"pending #106"| carve_lsp__obsidian_carve
  subgraph fan_carve_py["uses carve-py"]
    carve_py(["carve-py"])
    carve_py__mkdocs_carve["mkdocs-carve"]
    carve_py__mkdocs_carve["mkdocs-carve"]
    carve_py__pdf_to_carve["pdf-to-carve"]
    carve_py__pdf_to_carve["pdf-to-carve"]
    carve_py__zensical_carve["zensical-carve"]
    carve_py__zensical_carve["zensical-carve"]
    carve_py__zensical_carve_demo["zensical-carve-demo"]
    carve_py__zensical_carve_demo["zensical-carve-demo"]
  end
  carve_py -->|"=0.1.11,0.2.0"| carve_py__mkdocs_carve
  carve_py -->|"pending #47"| carve_py__mkdocs_carve
  carve_py -->|"0.1.13"| carve_py__pdf_to_carve
  carve_py -->|"pending #54"| carve_py__pdf_to_carve
  carve_py -->|"=0.1.13,0.2.0"| carve_py__zensical_carve
  carve_py -->|"pending #51"| carve_py__zensical_carve
  carve_py -->|"0.1.10"| carve_py__zensical_carve_demo
  carve_py -->|"pending #9"| carve_py__zensical_carve_demo
  subgraph fan_carve_css["uses carve-css"]
    carve_css(["carve-css"])
    carve_css__vscode_carve["vscode-carve"]
    carve_css__intellij_carve["intellij-carve"]
    carve_css__intellij_carve["intellij-carve"]
    carve_css__carve_wysiwyg["carve-wysiwyg"]
    carve_css__carve_pdf["carve-pdf"]
  end
  carve_css -->|"pending #450"| carve_css__vscode_carve
  carve_css -->|"6370272"| carve_css__intellij_carve
  carve_css -->|"pending #308"| carve_css__intellij_carve
  carve_css -->|"pending #86"| carve_css__carve_wysiwyg
  carve_css -->|"f96a5e9"| carve_css__carve_pdf
  subgraph fan_pygments_carve["uses pygments-carve"]
    pygments_carve(["pygments-carve"])
    pygments_carve__carve_pdf["carve-pdf"]
    pygments_carve__carve_pdf["carve-pdf"]
    pygments_carve__zensical_carve["zensical-carve"]
    pygments_carve__zensical_carve_demo["zensical-carve-demo"]
    pygments_carve__zensical_carve_demo["zensical-carve-demo"]
  end
  pygments_carve -->|"248ed02c"| pygments_carve__carve_pdf
  pygments_carve -->|"pending #67"| pygments_carve__carve_pdf
  pygments_carve -->|"=0.1.3,0.2.0"| pygments_carve__zensical_carve
  pygments_carve -->|"0.1.3"| pygments_carve__zensical_carve_demo
  pygments_carve -->|"pending #9"| pygments_carve__zensical_carve_demo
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
  carve_php_media_embed -->|"^0.1.7"| carve_php_media_embed__wp_carve
  carve_php_media_embed -->|"pending #221"| carve_php_media_embed__wp_carve
  subgraph fan_symfony_carve["uses symfony-carve"]
    symfony_carve(["symfony-carve"])
    symfony_carve__symfony_carve_demo["symfony-carve-demo"]
    symfony_carve__symfony_carve_demo["symfony-carve-demo"]
  end
  symfony_carve -->|"^0.1.7"| symfony_carve__symfony_carve_demo
  symfony_carve -->|"pending #31"| symfony_carve__symfony_carve_demo
  subgraph fan_carve_rb["uses carve-rb"]
    carve_rb(["carve-rb"])
    carve_rb__jekyll_carve["jekyll-carve"]
    carve_rb__carve_hexapdf["carve-hexapdf"]
  end
  carve_rb -->|"= 0.1.11"| carve_rb__jekyll_carve
  carve_rb -->|"= 0.1.1"| carve_rb__carve_hexapdf
  subgraph fan_laravel_carve["uses laravel-carve"]
    laravel_carve(["laravel-carve"])
    laravel_carve__laravel_carve_demo["laravel-carve-demo"]
    laravel_carve__laravel_carve_demo["laravel-carve-demo"]
  end
  laravel_carve -->|"^0.1.10"| laravel_carve__laravel_carve_demo
  laravel_carve -->|"pending #26"| laravel_carve__laravel_carve_demo
  subgraph fan_zensical_carve["uses zensical-carve"]
    zensical_carve(["zensical-carve"])
    zensical_carve__zensical_carve_demo["zensical-carve-demo"]
    zensical_carve__zensical_carve_demo["zensical-carve-demo"]
  end
  zensical_carve -->|"0.1.5"| zensical_carve__zensical_carve_demo
  zensical_carve -->|"pending #9"| zensical_carve__zensical_carve_demo
  subgraph fan_vite_plugin_carve["uses vite-plugin-carve"]
    vite_plugin_carve(["vite-plugin-carve"])
    vite_plugin_carve__carve["carve"]
  end
  vite_plugin_carve -->|"0b355241"| vite_plugin_carve__carve
  subgraph fan_carve_go["uses carve-go"]
    carve_go(["carve-go"])
    carve_go__hugo_carve["hugo-carve"]
  end
  carve_go -->|"?"| carve_go__hugo_carve
  classDef ok fill:#d7f5dd,stroke:#2a7d4f,color:#0b3d22
  classDef old fill:#fdf3c8,stroke:#a07c17,color:#4a3a06
  classDef range fill:#e6eefc,stroke:#3b6ea5,color:#12304f
  classDef loose fill:#fde6cf,stroke:#a35d17,color:#4a2906
  classDef bad fill:#fbdcdc,stroke:#a72020,color:#4a0d0d
  class carve_js__tree_sitter_carve old
  class carve_js__vite_plugin_carve bad
  class carve_js__vscode_carve bad
  class carve_js__wp_carve bad
  class carve_js__intellij_carve bad
  class carve_js__carve_wysiwyg bad
  class carve_js__eleventy_carve bad
  class carve_js__astro_carve bad
  class carve_js__carve_bench old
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
  class carve_grammars__pygments_carve old
  class carve_grammars__reveal_carve bad
  class carve_grammars__emacs_carve undefined
  class carve_php__wp_carve range
  class carve_php__symfony_carve range
  class carve_php__symfony_carve_demo range
  class carve_php__shopware_carve range
  class carve_php__carve_bench ok
  class carve_php__carve_php_media_embed range
  class carve_php__laravel_carve range
  class carve_php__laravel_carve_demo range
  class carve_php__carve_php_chat range
  class carve_php__tempest_carve range
  class carve_php__tempest_carve_demo range
  class carve_php__cakephp_carve range
  class carve__tree_sitter_carve ok
  class carve__vscode_carve ok
  class carve__wp_carve undefined
  class carve__intellij_carve ok
  class carve__symfony_carve undefined
  class carve__hugo_carve undefined
  class carve__shopware_carve undefined
  class carve__laravel_carve undefined
  class carve__carve_pdf undefined
  class carve__carve_skill ok
  class carve__pandoc_carve ok
  class carve__carve_press undefined
  class carve__carve_css undefined
  class carve__pygments_carve ok
  class carve__rouge_carve undefined
  class carve__carve_mcp ok
  class carve__carve_proofs bad
  class carve__carve_conformance bad
  class carve__carve_ast2_lab bad
  class carve_rs__hugo_carve undefined
  class carve_rs__carve_bench range
  class carve_rs__homebrew_carve ok
  class carve_rs__carve_mcp bad
  class carve_rs__echo_carve bad
  class carve_rs__docling_carve bad
  class carve_lsp__vscode_carve bad
  class carve_lsp__intellij_carve bad
  class carve_lsp__sublime_carve_lsp bad
  class carve_lsp__obsidian_carve bad
  class carve_py__mkdocs_carve range
  class carve_py__pdf_to_carve range
  class carve_py__zensical_carve range
  class carve_py__zensical_carve_demo old
  class carve_css__vscode_carve bad
  class carve_css__intellij_carve bad
  class carve_css__carve_wysiwyg bad
  class carve_css__carve_pdf bad
  class pygments_carve__carve_pdf bad
  class pygments_carve__zensical_carve range
  class pygments_carve__zensical_carve_demo old
  class tree_sitter_carve__zed_carve loose
  class tree_sitter_carve__helix_carve undefined
  class carve_php_media_embed__wp_carve range
  class symfony_carve__symfony_carve_demo range
  class carve_rb__jekyll_carve range
  class carve_rb__carve_hexapdf range
  class laravel_carve__laravel_carve_demo range
  class zensical_carve__zensical_carve_demo old
  class vite_plugin_carve__carve bad
  class carve_go__hugo_carve undefined
```

## Every edge, worst first

| Consumer | Depends on | Declared | Resolves to | Verdict | Note |
|---|---|---|---|---|---|
| `astro-carve` | `carve-js` | `github:markup-carve/carve-js#edd6e00a76729c…` | `edd6e00a` | 🔴 not a release (pending astro-carve#51) | 853 past 0.1.17, 1 behind main |
| `astro-carve` | `carve-grammars` | `github:markup-carve/carve-grammars#6621ad19…` | `6621ad19` | 🔴 not a release (pending astro-carve#51) | 14 past v0.1.24, 0 behind main |
| `carve` | `carve-js` | `github:markup-carve/carve-js#dbde2f02310c63…` | `dbde2f02` | 🔴 not a release | 1 past 0.1.17, 1 behind main |
| `carve` | `vite-plugin-carve` | `git+https://github.com/markup-carve/vite-pl…` | `0b355241` | 🔴 not a release | 29 BEHIND 0.1.4, 29 behind main |
| `carve` | `carve-js` | `github:markup-carve/carve-js#3a66afc3a0e550…` | `3a66afc3` | 🔴 not a release (pending carve#6087) | 759 past 0.1.17, 1 behind main |
| `carve` | `carve-grammars` | `github:markup-carve/carve-grammars#86e3c3d7…` | `86e3c3d7` | 🔴 not a release (pending carve#6087) | 8 past v0.1.24, 0 behind main |
| `carve-ast2-lab` | `carve` | `https://github.com/markup-carve/carve.git` | `2d8e545e` | 🔴 not a release | 956 BEHIND 0.1.14, 963 behind main |
| `carve-compat` | `carve-js` | `git+https://github.com/markup-carve/carve-j…` | `00fed5fe` | 🔴 not a release | 1889 BEHIND 0.1.17, 1891 behind main |
| `carve-components` | `carve-js` | `git+https://github.com/markup-carve/carve-j…` | `edd6e00a` | 🔴 not a release (pending carve-components#44) | 853 past 0.1.17, 1 behind main |
| `carve-conformance` | `carve` | `https://github.com/markup-carve/carve.git` | `d20ebd94` | 🔴 not a release | 1866 BEHIND 0.1.14, 1873 behind main |
| `carve-conformance` | `carve-js` | `github:markup-carve/carve-js#c5df77f658c80a…` | `c5df77f6` | 🔴 not a release | 2073 BEHIND 0.1.17, 2075 behind main |
| `carve-conformance` | `carve-js` | `github:markup-carve/carve-js#6d02fa7062dd03…` | `6d02fa70` | 🔴 not a release | 1933 BEHIND 0.1.17, 1935 behind main |
| `carve-conformance` | `carve-js` | `github:markup-carve/carve-js#8fe00fd672e1d9…` | `8fe00fd6` | 🔴 not a release | 1 past 0.1.17, 1964 behind main |
| `carve-conformance` | `carve-js` | `github:markup-carve/carve-js#5001ebb049eda7…` | `5001ebb0` | 🔴 not a release | 1957 BEHIND 0.1.17, 1959 behind main |
| `carve-css` | `carve-js` | `github:markup-carve/carve-js#edd6e00a76729c…` | `edd6e00a` | 🔴 not a release (pending carve-css#75) | 853 past 0.1.17, 1 behind main |
| `carve-grammars` | `carve-js` | `github:markup-carve/carve-js#edd6e00a76729c…` | `edd6e00a` | 🔴 not a release (pending carve-grammars#904) | 853 past 0.1.17, 1 behind main |
| `carve-latex` | `carve-js` | `github:markup-carve/carve-js#edd6e00a76729c…` | `edd6e00a` | 🔴 not a release (pending carve-latex#46) | 853 past 0.1.17, 1 behind main |
| `carve-lsp` | `carve-js` | `github:markup-carve/carve-js#edd6e00a76729c…` | `edd6e00a` | 🔴 not a release (pending carve-lsp#653) | 853 past 0.1.17, 1 behind main |
| `carve-mcp` | `carve-js` | `github:markup-carve/carve-js#edd6e00a76729c…` | `edd6e00a` | 🔴 not a release (pending carve-mcp#134) | 853 past 0.1.17, 1 behind main |
| `carve-mcp` | `carve-rs` | `https://github.com/markup-carve/carve-rs#83…` | `8388a5a4` | 🔴 not a release (pending carve-mcp#134) | 196 past 0.1.14, 0 behind main |
| `carve-okf` | `carve-js` | `github:markup-carve/carve-js#edd6e00a76729c…` | `edd6e00a` | 🔴 not a release (pending carve-okf#29) | 853 past 0.1.17, 1 behind main |
| `carve-pdf` | `pygments-carve` | `pygments-carve@248ed02c55b00464dd46e6fae9f5…` | `248ed02c` | 🔴 not a release | vendored in lib/carve_lexer.py, 0 past 0.1.5, 1 behind main |
| `carve-pdf` | `carve-css` | `carve-css@f96a5e9` | `f96a5e9` | 🔴 not a release | vendored in themes/carve-css/UPSTREAM.md, 0 past 0.1.10, 16 behind main |
| `carve-pdf` | `pygments-carve` | `pygments-carve@12843183ed7cc2293294cdf6eb55…` | `12843183` | 🔴 not a release (pending carve-pdf#67) | vendored in lib/carve_lexer.py, 5 past 0.1.5, 0 behind main |
| `carve-press` | `carve-js` | `github:markup-carve/carve-js#a7aa6c32048dbc…` | `a7aa6c32` | 🔴 not a release (pending carve-press#123) | 856 past 0.1.17, 1 behind main |
| `carve-proofs` | `carve` | `https://github.com/markup-carve/carve.git` | `d20ebd94` | 🔴 not a release | 1866 BEHIND 0.1.14, 1873 behind main |
| `carve-proofs` | `carve-js` | `github:markup-carve/carve-js#c5df77f658c80a…` | `c5df77f6` | 🔴 not a release | 2073 BEHIND 0.1.17, 2075 behind main |
| `carve-proofs` | `carve-js` | `github:markup-carve/carve-js#6d02fa7062dd03…` | `6d02fa70` | 🔴 not a release | 1933 BEHIND 0.1.17, 1935 behind main |
| `carve-proofs` | `carve-js` | `github:markup-carve/carve-js#8fe00fd672e1d9…` | `8fe00fd6` | 🔴 not a release | 1 past 0.1.17, 1964 behind main |
| `carve-proofs` | `carve-js` | `github:markup-carve/carve-js#5001ebb049eda7…` | `5001ebb0` | 🔴 not a release | 1957 BEHIND 0.1.17, 1959 behind main |
| `carve-py` | `carve-rs` | `https://github.com/markup-carve/carve-rs#28…` | `284c05f3` | 🔴 not a release (pending carve-py#132) | 195 past 0.1.14, 0 behind main |
| `carve-rb` | `carve-rs` | `https://github.com/markup-carve/carve-rs#28…` | `284c05f3` | 🔴 not a release (pending carve-rb#265) | 195 past 0.1.14, 0 behind main |
| `carve-skill` | `carve-js` | `github:markup-carve/carve-js#fb2718493f3bcb…` | `fb271849` | 🔴 not a release (pending carve-skill#227) | 857 past 0.1.17, 1 behind main |
| `carve-wasm` | `carve-rs` | `https://github.com/markup-carve/carve-rs#28…` | `284c05f3` | 🔴 not a release (pending carve-wasm#202) | 195 past 0.1.14, 0 behind main |
| `carve-wysiwyg` | `carve-js` | `github:markup-carve/carve-js#edd6e00a76729c…` | `edd6e00a` | 🔴 not a release (pending carve-wysiwyg#86) | 853 past 0.1.17, 1 behind main |
| `carve-wysiwyg` | `carve-css` | `github:markup-carve/carve-css#ad402980774f1…` | `ad402980` | 🔴 not a release (pending carve-wysiwyg#86) | 8 past 0.1.10, 0 behind main |
| `carve-wysiwyg` | `carve-grammars` | `github:markup-carve/carve-grammars#6621ad19…` | `6621ad19` | 🔴 not a release (pending carve-wysiwyg#86) | 14 past v0.1.24, 0 behind main |
| `docling-carve` | `carve-rs` | `https://github.com/markup-carve/carve-rs#28…` | `284c05f3` | 🔴 not a release (pending docling-carve#25) | 195 past 0.1.14, 0 behind main |
| `docusaurus-carve` | `carve-js` | `github:markup-carve/carve-js#fb2718493f3bcb…` | `fb271849` | 🔴 not a release (pending docusaurus-carve#45) | 857 past 0.1.17, 1 behind main |
| `docusaurus-carve` | `carve-grammars` | `github:markup-carve/carve-grammars#31215996…` | `31215996` | 🔴 not a release (pending docusaurus-carve#45) | 16 past v0.1.24, 0 behind main |
| `echo-carve` | `carve-rs` | `https://github.com/markup-carve/carve-rs.gi…` | `8388a5a4` | 🔴 not a release (pending echo-carve#17) | 196 past 0.1.14, 0 behind main |
| `echo-carve` | `carve-rs` | `https://github.com/markup-carve/carve-rs.gi…` | `68e75bda` | 🔴 not a release (pending echo-carve#13) | 24 BEHIND 0.1.14, 28 behind main |
| `eleventy-carve` | `carve-js` | `github:markup-carve/carve-js#fb2718493f3bcb…` | `fb271849` | 🔴 not a release (pending eleventy-carve#51) | 857 past 0.1.17, 1 behind main |
| `eleventy-carve` | `carve-grammars` | `github:markup-carve/carve-grammars#31215996…` | `31215996` | 🔴 not a release (pending eleventy-carve#51) | 16 past v0.1.24, 0 behind main |
| `highlightjs-carve` | `carve-grammars` | `github:markup-carve/carve-grammars#31215996` | `31215996` | 🔴 not a release (pending highlightjs-carve#58) | 16 past v0.1.24, 0 behind main |
| `intellij-carve` | `carve-css` | `carve-css@6370272` | `6370272` | 🔴 not a release | vendored in src/main/resources/css/contrast.css, 0 past 0.1.10, 0 behind main |
| `intellij-carve` | `carve-grammars` | `carve-grammars@32341bc7cdc88dc02a55c9171853…` | `32341bc7` | 🔴 not a release | vendored in tools/vendor-preview-assets.sh, 0 past v0.1.24, 22 behind main |
| `intellij-carve` | `carve-css` | `carve-css@ad402980774f107c239cc03afc13f8e18…` | `ad402980` | 🔴 not a release (pending intellij-carve#308) | vendored in src/main/resources/css/contrast.css, 8 past 0.1.10, 0 behind main |
| `intellij-carve` | `carve-js` | `carve-js@fb2718493f3bcb70b4a26d05ae2ee084ec…` | `fb271849` | 🔴 not a release (pending intellij-carve#308) | vendored in src/main/resources/js/carve.iife.js, 857 past 0.1.17, 1 behind main |
| `intellij-carve` | `carve-lsp` | `carve-lsp@9bdefb1ec81fa38d708d8f56f0938997f…` | `9bdefb1e` | 🔴 not a release (pending intellij-carve#308) | vendored in src/main/resources/lsp/server.js, 10 past v0.1.16, 0 behind main |
| `obsidian-carve` | `carve-js` | `github:markup-carve/carve-js#fb2718493f3bcb…` | `fb271849` | 🔴 not a release (pending obsidian-carve#106) | 857 past 0.1.17, 1 behind main |
| `obsidian-carve` | `carve-grammars` | `github:markup-carve/carve-grammars#31215996…` | `31215996` | 🔴 not a release (pending obsidian-carve#106) | 16 past v0.1.24, 0 behind main |
| `obsidian-carve` | `carve-lsp` | `github:markup-carve/carve-lsp#9bdefb1ec81fa…` | `9bdefb1e` | 🔴 not a release (pending obsidian-carve#106) | 10 past v0.1.16, 0 behind main |
| `pandoc-carve` | `carve-js` | `github:markup-carve/carve-js#fb2718493f3bcb…` | `fb271849` | 🔴 not a release (pending pandoc-carve#295) | 857 past 0.1.17, 1 behind main |
| `pandoc-carve` | `carve-js` | `github:markup-carve/carve-js#ba11cba1853d84…` | `ba11cba1` | 🔴 not a release (pending pandoc-carve#278) | 4 past 0.1.17, 867 behind main |
| `reveal-carve` | `carve-grammars` | `github:markup-carve/carve-grammars#31215996…` | `31215996` | 🔴 not a release (pending reveal-carve#51) | 16 past v0.1.24, 0 behind main |
| `reveal-carve` | `carve-js` | `github:markup-carve/carve-js#fb2718493f3bcb…` | `fb271849` | 🔴 not a release (pending reveal-carve#51) | 857 past 0.1.17, 1 behind main |
| `sublime-carve-lsp` | `carve-lsp` | `github:markup-carve/carve-lsp#9bdefb1ec81fa…` | `9bdefb1e` | 🔴 not a release (pending sublime-carve-lsp#25) | 10 past v0.1.16, 0 behind main |
| `unified-carve` | `carve-js` | `github:markup-carve/carve-js#edd6e00a76729c…` | `edd6e00a` | 🔴 not a release (pending unified-carve#3) | 853 past 0.1.17, 1 behind main |
| `vite-plugin-carve` | `carve-js` | `github:markup-carve/carve-js#edd6e00a76729c…` | `edd6e00a` | 🔴 not a release (pending vite-plugin-carve#44) | 853 past 0.1.17, 1 behind main |
| `vscode-carve` | `carve-grammars` | `github:markup-carve/carve-grammars#b4f8c285…` | `b4f8c285` | 🔴 not a release | 5 BEHIND v0.1.24, 5 behind main |
| `vscode-carve` | `carve-js` | `github:markup-carve/carve-js#fb2718493f3bcb…` | `fb271849` | 🔴 not a release (pending vscode-carve#450) | 857 past 0.1.17, 1 behind main |
| `vscode-carve` | `carve-lsp` | `github:markup-carve/carve-lsp#9bdefb1ec81fa…` | `9bdefb1e` | 🔴 not a release (pending vscode-carve#450) | 10 past v0.1.16, 0 behind main |
| `vscode-carve` | `carve-css` | `github:markup-carve/carve-css#ad402980774f1…` | `ad402980` | 🔴 not a release (pending vscode-carve#450) | 8 past 0.1.10, 0 behind main |
| `vscode-carve` | `carve-grammars` | `github:markup-carve/carve-grammars#31215996…` | `31215996` | 🔴 not a release (pending vscode-carve#450) | 16 past v0.1.24, 0 behind main |
| `webpack-loader-carve` | `carve-js` | `github:markup-carve/carve-js#edd6e00a76729c…` | `edd6e00a` | 🔴 not a release (pending webpack-loader-carve#34) | 853 past 0.1.17, 1 behind main |
| `wp-carve` | `carve-js` | `github:markup-carve/carve-js#fb2718493f3bcb…` | `fb271849` | 🔴 not a release (pending wp-carve#221) | 857 past 0.1.17, 1 behind main |
| `wp-carve` | `carve-grammars` | `github:markup-carve/carve-grammars#31215996…` | `31215996` | 🔴 not a release (pending wp-carve#221) | 16 past v0.1.24, 0 behind main |
| `obsidian-carve` | `carve-grammars` | `carve-grammars` | - | 🟠 unpinned-vendor | vendored in scripts/no-git-dependencies.mjs, header names no commit |
| `zed-carve` | `tree-sitter-carve` | `https://github.com/markup-carve/tree-sitter…` | - | 🟠 unpinned | no ref: tracks the default branch |
| `carve-ast2-lab` | `carve-js` | `0.1.14` | `0.1.14` | 🟡 older release | latest release is 0.1.17 |
| `carve-bench` | `carve-js` | `0.1.16` | `0.1.16` | 🟡 older release | latest release is 0.1.17 |
| `carve-conformance` | `carve-js` | `github:markup-carve/carve-js#130a0423658b74…` | `0.1.16` | 🟡 older release | the 0.1.16 tag; latest is 0.1.17 |
| `carve-css` | `carve-js` | `0.1.16` | `0.1.16` | 🟡 older release | latest release is 0.1.17 |
| `carve-skill` | `carve-js` | `0.1.16` | `0.1.16` | 🟡 older release | latest release is 0.1.17 |
| `echo-carve` | `carve-rs` | `https://github.com/markup-carve/carve-rs.gi…` | `0.1.11` | 🟡 older release | the 0.1.11 tag; latest is 0.1.14 |
| `obsidian-carve` | `carve-grammars` | `0.1.23` | `0.1.23` | 🟡 older release | latest release is v0.1.24 |
| `pygments-carve` | `carve-grammars` | `https://github.com/markup-carve/carve-gramm…` | `v0.1.23` | 🟡 older release | the v0.1.23 tag; latest is v0.1.24 |
| `tree-sitter-carve` | `carve-js` | `0.1.16` | `0.1.16` | 🟡 older release | latest release is 0.1.17 |
| `zensical-carve-demo` | `carve-py` | `==0.1.10` | `0.1.10` | 🟡 older release | latest release is v0.1.13 |
| `zensical-carve-demo` | `zensical-carve` | `==0.1.5` | `0.1.5` | 🟡 older release | latest release is 0.1.7 |
| `zensical-carve-demo` | `pygments-carve` | `==0.1.3` | `0.1.3` | 🟡 older release | latest release is 0.1.5 |
| `zensical-carve-demo` | `carve-py` | `==0.1.12` | `0.1.12` | 🟡 older release (pending zensical-carve-demo#9) | latest release is v0.1.13 |
| `zensical-carve-demo` | `zensical-carve` | `==0.1.6` | `0.1.6` | 🟡 older release (pending zensical-carve-demo#9) | latest release is 0.1.7 |
| `zensical-carve-demo` | `pygments-carve` | `==0.1.4` | `0.1.4` | 🟡 older release (pending zensical-carve-demo#9) | latest release is 0.1.5 |
| `astro-carve` | `carve-js` | `^0.1.17` | `^0.1.17` | 🟦 range | a range floats to whatever the registry serves |
| `astro-carve` | `carve-grammars` | `^0.1.23` | `^0.1.23` | 🟦 range | a range floats to whatever the registry serves |
| `cakephp-carve` | `carve-php` | `^0.1.17` | `^0.1.17` | 🟦 range | a range floats to whatever the registry serves |
| `cakephp-carve` | `carve-php` | `dev-next2#6ceebc52181efc1f5dfe6f5e7964b75c4…` | `dev-next2#6ceebc52181efc1f5dfe6f5e7964b75c43f13a90` | 🟦 range (pending cakephp-carve#11) | a range floats to whatever the registry serves |
| `carve` | `carve-lsp` | `^0.1.15` | `^0.1.15` | 🟦 range | a range floats to whatever the registry serves |
| `carve` | `carve-rs` | `-` | - | 🔗 undeclared | named in .github/workflows/ast-conformance.yml, not in any manifest |
| `carve` | `carve-php` | `-` | - | 🔗 undeclared | named in .github/workflows/ast-conformance.yml, not in any manifest |
| `carve` | `carve-rb` | `-` | - | 🔗 undeclared | named in .github/workflows/ast-conformance.yml, not in any manifest |
| `carve-bench` | `carve-rs` | `{ package = "carve-lang", path = "../../.en…` | `{ package = "carve-lang", path = "../../.engines/carve-rs" }` | 🟦 range (pending carve-bench#116) | a range floats to whatever the registry serves |
| `carve-components` | `carve-js` | `^0.1.16` | `^0.1.16` | 🟦 range | a range floats to whatever the registry serves |
| `carve-css` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `carve-go` | `carve-rs` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `carve-go` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `carve-hexapdf` | `carve-rb` | `>= 0.1.1` | `>= 0.1.1` | 🟦 range | a range floats to whatever the registry serves |
| `carve-latex` | `carve-js` | `^0.1.16` | `^0.1.16` | 🟦 range | a range floats to whatever the registry serves |
| `carve-lsp` | `carve-js` | `^0.1.16` | `^0.1.16` | 🟦 range | a range floats to whatever the registry serves |
| `carve-mcp` | `carve-js` | `^0.1.16` | `^0.1.16` | 🟦 range | a range floats to whatever the registry serves |
| `carve-okf` | `carve-js` | `^0.1.16` | `^0.1.16` | 🟦 range | a range floats to whatever the registry serves |
| `carve-pdf` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `carve-php` | `carve-grammars` | `-` | - | 🔗 undeclared | named in .github/workflows/schema-map-drift.yml, not in any manifest |
| `carve-php-chat` | `carve-php` | `^0.1.17` | `^0.1.17` | 🟦 range | a range floats to whatever the registry serves |
| `carve-php-chat` | `carve-php` | `dev-next2#6ceebc52181efc1f5dfe6f5e7964b75c4…` | `dev-next2#6ceebc52181efc1f5dfe6f5e7964b75c43f13a90` | 🟦 range (pending carve-php-chat#32) | a range floats to whatever the registry serves |
| `carve-php-media-embed` | `carve-php` | `^0.1.17` | `^0.1.17` | 🟦 range | a range floats to whatever the registry serves |
| `carve-php-media-embed` | `carve-php` | `dev-next2#6ceebc52181efc1f5dfe6f5e7964b75c4…` | `dev-next2#6ceebc52181efc1f5dfe6f5e7964b75c43f13a90` | 🟦 range (pending carve-php-media-embed#25) | a range floats to whatever the registry serves |
| `carve-press` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `carve-py` | `carve-rb` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `carve-py` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `carve-rb` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/binding-parity.yml, not in any manifest |
| `carve-rs` | `carve-grammars` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `carve-wasm` | `carve-rb` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `carve-wasm` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `carve-wysiwyg` | `carve-js` | `^0.1.17` | `^0.1.17` | 🟦 range | a range floats to whatever the registry serves |
| `carve-wysiwyg` | `carve-grammars` | `^0.1.23` | `^0.1.23` | 🟦 range | a range floats to whatever the registry serves |
| `docusaurus-carve` | `carve-js` | `^0.1.17` | `^0.1.17` | 🟦 range | a range floats to whatever the registry serves |
| `docusaurus-carve` | `carve-grammars` | `^0.1.23` | `^0.1.23` | 🟦 range | a range floats to whatever the registry serves |
| `eleventy-carve` | `carve-js` | `^0.1.17` | `^0.1.17` | 🟦 range | a range floats to whatever the registry serves |
| `eleventy-carve` | `carve-grammars` | `^0.1.23` | `^0.1.23` | 🟦 range | a range floats to whatever the registry serves |
| `emacs-carve` | `carve-grammars` | `-` | - | 🔗 undeclared | declared by hand: tests/lib/block-battery.json is carve-grammars' block battery, copied with no provenance header and no CI check; only a code comment records where it came from |
| `helix-carve` | `tree-sitter-carve` | `-` | - | 🔗 undeclared | named in .github/workflows/grammar-drift.yml, not in any manifest |
| `highlightjs-carve` | `carve-grammars` | `^0.1.24` | `^0.1.24` | 🟦 range | a range floats to whatever the registry serves |
| `hugo-carve` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `hugo-carve` | `carve-go` | `-` | - | 🔗 undeclared | named in .github/workflows/engine-drift.yml, not in any manifest |
| `hugo-carve` | `carve-rs` | `-` | - | 🔗 undeclared | named in .github/workflows/engine-drift.yml, not in any manifest |
| `jekyll-carve` | `carve-rb` | `>= 0.1.11` | `>= 0.1.11` | 🟦 range | a range floats to whatever the registry serves |
| `laravel-carve` | `carve-php` | `^0.1.17` | `^0.1.17` | 🟦 range | a range floats to whatever the registry serves |
| `laravel-carve` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/engine-drift.yml, not in any manifest |
| `laravel-carve` | `carve-php` | `dev-next2#6ceebc52181efc1f5dfe6f5e7964b75c4…` | `dev-next2#6ceebc52181efc1f5dfe6f5e7964b75c43f13a90` | 🟦 range (pending laravel-carve#56) | a range floats to whatever the registry serves |
| `laravel-carve-demo` | `laravel-carve` | `^0.1.10` | `^0.1.10` | 🟦 range | a range floats to whatever the registry serves |
| `laravel-carve-demo` | `carve-php` | `dev-next2#6ceebc52181efc1f5dfe6f5e7964b75c4…` | `dev-next2#6ceebc52181efc1f5dfe6f5e7964b75c43f13a90` | 🟦 range (pending laravel-carve-demo#26) | a range floats to whatever the registry serves |
| `laravel-carve-demo` | `laravel-carve` | `dev-next2` | `dev-next2` | 🟦 range (pending laravel-carve-demo#26) | a range floats to whatever the registry serves |
| `mkdocs-carve` | `carve-py` | `>=0.1.11,<0.2.0` | `>=0.1.11,<0.2.0` | 🟦 range | a range floats to whatever the registry serves |
| `mkdocs-carve` | `carve-py` | `@ git+https://github.com/markup-carve/carve…` | `@ git+https://github.com/markup-carve/carve-py@8444f42cb4c2a73517be9781144f57d8fff5960d` | 🟦 range (pending mkdocs-carve#47) | a range floats to whatever the registry serves |
| `pandoc-carve` | `carve-js` | `^0.1.17` | `^0.1.17` | 🟦 range | a range floats to whatever the registry serves |
| `pdf-to-carve` | `carve-py` | `@ git+https://github.com/markup-carve/carve…` | `@ git+https://github.com/markup-carve/carve-py@8444f42cb4c2a73517be9781144f57d8fff5960d` | 🟦 range (pending pdf-to-carve#54) | a range floats to whatever the registry serves |
| `reveal-carve` | `carve-grammars` | `^0.1.23` | `^0.1.23` | 🟦 range | a range floats to whatever the registry serves |
| `reveal-carve` | `carve-js` | `>=0.1.16 <0.2.0` | `>=0.1.16 <0.2.0` | 🟦 range | a range floats to whatever the registry serves |
| `reveal-carve` | `carve-js` | `>=0.2.0-0` | `>=0.2.0-0` | 🟦 range (pending reveal-carve#51) | a range floats to whatever the registry serves |
| `rouge-carve` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `shopware-carve` | `carve-php` | `^0.1.17` | `^0.1.17` | 🟦 range | a range floats to whatever the registry serves |
| `shopware-carve` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/engine-drift.yml, not in any manifest |
| `shopware-carve` | `carve-php` | `dev-next2#0f547121adf666fda67828ab37a6d9e2f…` | `dev-next2#0f547121adf666fda67828ab37a6d9e2fd70d418` | 🟦 range (pending shopware-carve#120) | a range floats to whatever the registry serves |
| `shopware-carve` | `carve-php` | `dev-next2#fd4a883ce2d543f6ab555bb08322bc7c6…` | `dev-next2#fd4a883ce2d543f6ab555bb08322bc7c616ecb17` | 🟦 range (pending shopware-carve#113) | a range floats to whatever the registry serves |
| `sublime-carve-lsp` | `carve-js` | `-` | - | 🔗 undeclared | named in .github/workflows/engine-drift.yml, not in any manifest |
| `symfony-carve` | `carve-php` | `^0.1.17` | `^0.1.17` | 🟦 range | a range floats to whatever the registry serves |
| `symfony-carve` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/engine-drift.yml, not in any manifest |
| `symfony-carve` | `carve-php` | `dev-next2#6ceebc52181efc1f5dfe6f5e7964b75c4…` | `dev-next2#6ceebc52181efc1f5dfe6f5e7964b75c43f13a90` | 🟦 range (pending symfony-carve#36) | a range floats to whatever the registry serves |
| `symfony-carve-demo` | `carve-php` | `^0.1.17` | `^0.1.17` | 🟦 range | a range floats to whatever the registry serves |
| `symfony-carve-demo` | `symfony-carve` | `^0.1.7` | `^0.1.7` | 🟦 range | a range floats to whatever the registry serves |
| `symfony-carve-demo` | `carve-php` | `dev-next2#6ceebc52181efc1f5dfe6f5e7964b75c4…` | `dev-next2#6ceebc52181efc1f5dfe6f5e7964b75c43f13a90` | 🟦 range (pending symfony-carve-demo#31) | a range floats to whatever the registry serves |
| `symfony-carve-demo` | `symfony-carve` | `dev-next2` | `dev-next2` | 🟦 range (pending symfony-carve-demo#31) | a range floats to whatever the registry serves |
| `tempest-carve` | `carve-php` | `^0.1.17` | `^0.1.17` | 🟦 range | a range floats to whatever the registry serves |
| `tempest-carve` | `carve-php` | `dev-next2#6ceebc52181efc1f5dfe6f5e7964b75c4…` | `dev-next2#6ceebc52181efc1f5dfe6f5e7964b75c43f13a90` | 🟦 range (pending tempest-carve#26) | a range floats to whatever the registry serves |
| `tempest-carve-demo` | `carve-php` | `^0.1.17` | `^0.1.17` | 🟦 range | a range floats to whatever the registry serves |
| `tempest-carve-demo` | `carve-php` | `dev-next2#6ceebc52181efc1f5dfe6f5e7964b75c4…` | `dev-next2#6ceebc52181efc1f5dfe6f5e7964b75c43f13a90` | 🟦 range (pending tempest-carve-demo#19) | a range floats to whatever the registry serves |
| `unified-carve` | `carve-js` | `^0.1.15` | `^0.1.15` | 🟦 range | a range floats to whatever the registry serves |
| `vite-plugin-carve` | `carve-js` | `^0.1.16` | `^0.1.16` | 🟦 range | a range floats to whatever the registry serves |
| `webpack-loader-carve` | `carve-js` | `^0.1.16` | `^0.1.16` | 🟦 range | a range floats to whatever the registry serves |
| `wp-carve` | `carve-php` | `^0.1.17` | `^0.1.17` | 🟦 range | a range floats to whatever the registry serves |
| `wp-carve` | `carve-php-media-embed` | `^0.1.7` | `^0.1.7` | 🟦 range | a range floats to whatever the registry serves |
| `wp-carve` | `carve-js` | `^0.1.17` | `^0.1.17` | 🟦 range | a range floats to whatever the registry serves |
| `wp-carve` | `carve-grammars` | `^0.1.24` | `^0.1.24` | 🟦 range | a range floats to whatever the registry serves |
| `wp-carve` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `wp-carve` | `carve-php` | `dev-next2#0f547121adf666fda67828ab37a6d9e2f…` | `dev-next2#0f547121adf666fda67828ab37a6d9e2fd70d418` | 🟦 range (pending wp-carve#221) | a range floats to whatever the registry serves |
| `wp-carve` | `carve-php-media-embed` | `dev-next2#27498d470f6c4dd8bffd6cee271ef9af5…` | `dev-next2#27498d470f6c4dd8bffd6cee271ef9af5811dca7` | 🟦 range (pending wp-carve#221) | a range floats to whatever the registry serves |
| `zensical-carve` | `carve-py` | `>=0.1.13,<0.2.0` | `>=0.1.13,<0.2.0` | 🟦 range | a range floats to whatever the registry serves |
| `zensical-carve` | `pygments-carve` | `>=0.1.3,<0.2.0` | `>=0.1.3,<0.2.0` | 🟦 range | a range floats to whatever the registry serves |
| `zensical-carve` | `carve-py` | `@ git+https://github.com/markup-carve/carve…` | `@ git+https://github.com/markup-carve/carve-py@8444f42cb4c2a73517be9781144f57d8fff5960d` | 🟦 range (pending zensical-carve#51) | a range floats to whatever the registry serves |
| `carve` | `carve-grammars` | `github:markup-carve/carve-grammars#7049c3bd…` | `v0.1.24` | ✅ released | the tag itself |
| `carve-bench` | `carve-rs` | `=0.1.14` | `0.1.14` | ✅ released | pinned at the latest release |
| `carve-bench` | `carve-php` | `0.1.17` | `0.1.17` | ✅ released | pinned at the latest release |
| `carve-grammars` | `carve` | `https://github.com/markup-carve/carve` | `0.1.14` | ✅ released | the tag itself |
| `carve-grammars` | `carve-js` | `0.1.17` | `0.1.17` | ✅ released | pinned at the latest release |
| `carve-js` | `carve` | `https://github.com/markup-carve/carve.git` | `0.1.14` | ✅ released | the tag itself |
| `carve-lsp` | `carve` | `https://github.com/markup-carve/carve.git` | `0.1.14` | ✅ released | the tag itself |
| `carve-mcp` | `carve-rs` | `=0.1.14` | `0.1.14` | ✅ released | pinned at the latest release |
| `carve-mcp` | `carve` | `carve@51c5631541efb60faad51f81ac7dbf881150b757` | `51c56315` | ✅ released | vendored in src/rules.generated.ts, 0 past 0.1.14, 7 behind main |
| `carve-php` | `carve` | `https://github.com/markup-carve/carve.git` | `0.1.14` | ✅ released | the tag itself |
| `carve-press` | `carve-js` | `0.1.17` | `0.1.17` | ✅ released | pinned at the latest release |
| `carve-press` | `carve-grammars` | `0.1.24` | `0.1.24` | ✅ released | pinned at the latest release |
| `carve-py` | `carve-rs` | `=0.1.14` | `0.1.14` | ✅ released | pinned at the latest release |
| `carve-rb` | `carve-rs` | `=0.1.14` | `0.1.14` | ✅ released | pinned at the latest release |
| `carve-rs` | `carve` | `https://github.com/markup-carve/carve.git` | `0.1.14` | ✅ released | the tag itself |
| `carve-skill` | `carve` | `https://github.com/markup-carve/carve.git` | `0.1.14` | ✅ released | the tag itself |
| `carve-wasm` | `carve-rs` | `=0.1.14` | `0.1.14` | ✅ released | pinned at the latest release |
| `docling-carve` | `carve-rs` | `=0.1.14` | `0.1.14` | ✅ released | pinned at the latest release |
| `homebrew-carve` | `carve-rs` | `carve-rs@0.1.14` | `0.1.14` | ✅ released | pinned to a tag |
| `homebrew-carve` | `carve-js` | `0.1.17` | `0.1.17` | ✅ released | pinned at the latest release |
| `intellij-carve` | `carve` | `https://github.com/markup-carve/carve` | `0.1.14` | ✅ released | the tag itself |
| `intellij-carve` | `carve-lsp` | `0.1.16` | `0.1.16` | ✅ released | pinned at the latest release |
| `intellij-carve` | `carve-js` | `carve-js@794d96425355a309765c5ca254ee4f19b6…` | `794d9642` | ✅ released | vendored in src/main/resources/js/carve.iife.js, 0 past 0.1.17, 2 behind main |
| `intellij-carve` | `carve-lsp` | `carve-lsp@d2bf8641664cda87d98b61a0deb5c2fef…` | `d2bf8641` | ✅ released | vendored in src/main/resources/lsp/server.js, 0 past v0.1.16, 0 behind main |
| `obsidian-carve` | `carve-js` | `0.1.17` | `0.1.17` | ✅ released | pinned at the latest release |
| `obsidian-carve` | `carve-lsp` | `0.1.16` | `0.1.16` | ✅ released | pinned at the latest release |
| `pandoc-carve` | `carve` | `https://github.com/markup-carve/carve` | `0.1.14` | ✅ released | the tag itself |
| `pdf-to-carve` | `carve-py` | `==0.1.13` | `0.1.13` | ✅ released | pinned at the latest release |
| `pygments-carve` | `carve` | `https://github.com/markup-carve/carve.git` | `0.1.14` | ✅ released | the tag itself |
| `reveal-carve` | `carve-js` | `0.1.17` | `0.1.17` | ✅ released | pinned at the latest release |
| `sublime-carve-lsp` | `carve-lsp` | `0.1.16` | `0.1.16` | ✅ released | pinned at the latest release |
| `tree-sitter-carve` | `carve` | `https://github.com/markup-carve/carve` | `0.1.14` | ✅ released | the tag itself |
| `vscode-carve` | `carve` | `https://github.com/markup-carve/carve` | `0.1.14` | ✅ released | the tag itself |
| `vscode-carve` | `carve-js` | `0.1.17` | `0.1.17` | ✅ released | pinned at the latest release |
| `vscode-carve` | `carve-lsp` | `0.1.16` | `0.1.16` | ✅ released | pinned at the latest release |

## No org dependency DECLARED

These declare nothing in a manifest. Several still depend on the org - a vendored grammar, an embedded wasm build, a copied query file - and that kind of dependency is invisible here by construction. Absence from the table above is not independence.

`.github`, `awesome-carve`, `vim-carve`, `sublime-carve`, `carve-sile`, `pandoc-format-fidelity`, `tempest-highlight-carve`

