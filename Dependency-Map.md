# Dependency Map

Every dependency one `markup-carve` repo declares on another, read from the manifests rather than from prose, with what the pin actually resolves to.

**Generated - do not edit by hand.** `node tools/dependency-map.mjs` in the `carve` repo. The narrative half of the ecosystem lives on [Home](Home), which is hand-written on purpose; this page is only the part a machine can re-derive.

Read 72 repositories, 198 edges, from each repository's default branch.

## Release order

The graphs further down show every edge, which is what makes them complete and what makes them hard to read as an ORDER. This is the same data layered: a repo may be released once everything it depends on has been.

Within a stage there is no order - those repos do not depend on each other, so they go in parallel or not at all. Across stages the order binds: releasing against an unreleased dependency ships a build no release names. The trailing count is commits past that repo's own latest tag, so it says a release is possible, not that one is warranted - the CHANGELOG says that.

```text
STAGE 0  the spec - everything downstream verifies against it
  carve                    0.1.14     +1395

STAGE 1  everything that pins only the spec
  cakephp-carve            0.1.4      +15
  carve-js                 0.1.17     +1508
  carve-php-chat           0.1.5      +10  <- carve-php (carve-php-chat#41 pending)
  carve-php-media-embed    0.1.7      +11
  carve-py                 v0.1.13    +20  <- carve-rs (carve-py#154 pending)  ~ carve
  carve-rb                 v0.1.14    +31  <- carve-rs (carve-rb#297 pending)  ~ carve
  carve-wasm               v0.1.12    +17  <- carve-rs (carve-wasm#216 pending)  ~ carve, carve-rb
  docling-carve            0.1.2      +8  <- carve-rs (docling-carve#31 pending)
  echo-carve               UNRELEASED
  laravel-carve            0.1.10     +23  ~ carve
  shopware-carve           0.1.10     +13  <- carve-php (shopware-carve#122 pending)  ~ carve
  symfony-carve            0.1.7      +17  ~ carve
  tempest-carve            0.1.3      +15
  zed-carve                v0.1.9     +19

STAGE 2
  from carve-js
    ├── carve-compat             UNRELEASED
    ├── carve-components         0.1.4      +9  <- carve-js (carve-components#53 pending), carve-js (carve-components#48 pending)
    ├── carve-css                0.1.10     +17  <- carve-js (carve-css#87 pending), carve-js (carve-css#83 pending)  ~ carve
    ├── carve-latex              0.1.4      +8  <- carve-js (carve-latex#52 pending)
    ├── carve-lsp                v0.1.17    +34  <- carve-js (carve-lsp#691 pending)
    ├── carve-mcp                0.1.13     +16  <- carve-js (carve-mcp#147 pending), carve-rs (carve-mcp#147 pending)
    ├── carve-okf                0.1.2      +6  <- carve-js (carve-okf#33 pending)
    ├── homebrew-carve           0.1.7      +2
    ├── unified-carve            UNRELEASED   <- carve-js (unified-carve#13 pending)
    ├── vite-plugin-carve        0.1.4      +11  <- carve-js (vite-plugin-carve#56 pending), carve-js (vite-plugin-carve#50 pending)
    └── webpack-loader-carve     0.1.4      +9  <- carve-js (webpack-loader-carve#43 pending), carve-js (webpack-loader-carve#40 pending)
  several hubs
    ├── carve-hexapdf            v0.1.7     +12  <- carve-rb (carve-hexapdf#85 pending)  <- carve-rb
    ├── jekyll-carve             v0.1.5     +10  <- carve-rb (jekyll-carve#51 pending)  <- carve-rb
    ├── mkdocs-carve             0.1.6      +15  <- carve-py (mkdocs-carve#62 pending), carve-py (mkdocs-carve#58 pending)  <- carve-py
    └── pdf-to-carve             v0.1.10    +11  <- carve-py (pdf-to-carve#63 pending)  <- carve-py

STAGE 3
  carve                    0.1.14     +1395  <- carve-lsp, carve-rs  ~ carve-php
  sublime-carve-lsp        0.1.8      +17  <- carve-lsp (sublime-carve-lsp#44 pending)  <- carve-lsp  ~ carve-js

STAGE 4
  carve-ast2-lab           UNRELEASED  <- carve, carve-js
  carve-conformance        UNRELEASED   <- carve-js (carve-conformance#54 pending), carve-js (carve-conformance#53 pending)  <- carve, carve-js
  carve-grammars           v0.1.24    +85  <- carve-js (carve-grammars#1049 pending)  <- carve, carve-js
  carve-proofs             UNRELEASED  <- carve, carve-js
  carve-skill              0.1.9      +25  <- carve-js (carve-skill#247 pending)  <- carve, carve-js
  pandoc-carve             0.1.13     +71  <- carve-js (pandoc-carve#312 pending)  <- carve, carve-js

STAGE 5
  astro-carve              0.1.5      +11  <- carve-js (astro-carve#64 pending), carve-grammars (astro-carve#64 pending), carve-js (astro-carve#60 pending), carve-grammars (astro-carve#60 pending)  <- carve-grammars, carve-js
  carve-press              v0.1.10    +9  <- carve-js (carve-press#132 pending), carve-js (carve-press#127 pending)  <- carve-grammars, carve-js  ~ carve
  carve-wysiwyg            UNRELEASED  <- carve-css, carve-grammars, carve-js
  docusaurus-carve         0.1.6      +18  <- carve-js (docusaurus-carve#63 pending), carve-grammars (docusaurus-carve#63 pending), carve-js (docusaurus-carve#60 pending), carve-grammars (docusaurus-carve#60 pending)  <- carve-grammars, carve-js
  eleventy-carve           0.1.5      +18  <- carve-js (eleventy-carve#70 pending), carve-grammars (eleventy-carve#70 pending), carve-js (eleventy-carve#66 pending), carve-grammars (eleventy-carve#66 pending), carve-grammars (eleventy-carve#66 pending)  <- carve-grammars, carve-js
  emacs-carve              0.1.11     +13  <- carve-grammars
  highlightjs-carve        0.1.9      +10  <- carve-grammars (highlightjs-carve#68 pending), carve-grammars (highlightjs-carve#64 pending)  <- carve-grammars
  intellij-carve           0.1.20     +23  <- carve, carve-css, carve-grammars, carve-js, carve-lsp
  obsidian-carve           0.1.7      +15  <- carve-js (obsidian-carve#122 pending), carve-grammars (obsidian-carve#122 pending), carve-lsp (obsidian-carve#122 pending)  <- carve-grammars, carve-js, carve-lsp
  orca-carve               UNRELEASED   <- carve-js (.carve-deps.json), carve-css (.carve-deps.json), carve-grammars (.carve-deps.json)  <- carve-css, carve-grammars, carve-js
  pygments-carve           0.1.5      +22  <- carve, carve-grammars
  reveal-carve             0.1.6      +22  <- carve-js (reveal-carve#75 pending), carve-grammars (reveal-carve#71 pending), carve-js (reveal-carve#71 pending), carve-js (reveal-carve#71 pending)  <- carve-grammars, carve-js
  vscode-carve             v0.1.19    +29  <- carve-js (vscode-carve#488 pending), carve-lsp (vscode-carve#488 pending), carve-css (vscode-carve#488 pending), carve-grammars (vscode-carve#488 pending)  <- carve, carve-css, carve-grammars, carve-js, carve-lsp
  wp-carve                 0.1.14     +24  <- carve-js (wp-carve#242 pending), carve-grammars (wp-carve#242 pending)  <- carve-grammars, carve-js, carve-php, carve-php-media-embed  ~ carve

STAGE 6
  carve-pdf                0.1.6      +13  <- carve-css, pygments-carve
  zensical-carve           0.1.7      +13  <- carve-py (zensical-carve#65 pending), carve-py (zensical-carve#60 pending), pygments-carve (zensical-carve#60 pending)  <- carve-py, pygments-carve

NOTHING DECLARED, BUT CI NAMES ONE  coupling rather than containment
  carve-go                 v0.1.11    +17  ~ carve, carve-rs
  carve-rs                 0.1.15     +718  ~ carve
  helix-carve              0.1.10     +22  ~ tree-sitter-carve
  hugo-carve               v0.1.7     +16  ~ carve, carve-go, carve-rs
  rouge-carve              0.1.5      +8  ~ carve

NOTHING FOUND EITHER WAY  release whenever, in any order
  carve-php                0.1.18     +852
  carve-sile               UNRELEASED
  sublime-carve            0.1.13     +18
  tempest-highlight-carve  0.1.4      +8
  tree-sitter-carve        0.1.14     +53
  vim-carve                0.1.9      +18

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

🔴 not a release 126 · 🟠 unpinned 1 · 🟠 unpinned-vendor 1 · 🟡 older release 4 · 🟦 range 36 · 🔗 undeclared 26 · ✅ released 4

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
  carve_js -->|"72629c52"| carve
  carve_grammars -->|"e70587fd"| carve
  carve_rs -->|"package = carve…"| carve
  carve_php -->|"?"| carve
  carve -->|"197a42ca"| carve_js
  carve -->|"?"| carve_rs
  carve_rs -->|"d943d36d"| carve_wasm
  carve_rb -->|"?"| carve_wasm
  carve -->|"?"| carve_wasm
  carve_rs -->|"pending #216"| carve_wasm
  carve -->|"1c8d5679"| carve_lsp
  carve_js -->|"5e42377b"| carve_lsp
  carve_js -->|"pending #691"| carve_lsp
  carve -->|"1c8d5679"| carve_grammars
  carve_js -->|"a5a7bbd2"| carve_grammars
  carve_js -->|"pending #1049"| carve_grammars
  carve_js -->|"f920e344"| carve_components
  carve_js -->|"pending #53"| carve_components
  carve_js -->|"pending #48"| carve_components
  carve_rs -->|"d943d36d"| carve_py
  carve -->|"?"| carve_py
  carve_rs -->|"pending #154"| carve_py
  carve_rs -->|"?"| carve_go
  carve -->|"?"| carve_go
  carve_rs -->|"d943d36d"| carve_rb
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
    carve_js__vite_plugin_carve["vite-plugin-carve"]
    carve_js__vscode_carve["vscode-carve"]
    carve_js__vscode_carve["vscode-carve"]
    carve_js__wp_carve["wp-carve"]
    carve_js__wp_carve["wp-carve"]
    carve_js__intellij_carve["intellij-carve"]
    carve_js__carve_wysiwyg["carve-wysiwyg"]
    carve_js__eleventy_carve["eleventy-carve"]
    carve_js__eleventy_carve["eleventy-carve"]
    carve_js__eleventy_carve["eleventy-carve"]
    carve_js__astro_carve["astro-carve"]
    carve_js__astro_carve["astro-carve"]
    carve_js__astro_carve["astro-carve"]
    carve_js__carve_bench["carve-bench"]
    carve_js__carve_skill["carve-skill"]
    carve_js__carve_skill["carve-skill"]
    carve_js__pandoc_carve["pandoc-carve"]
    carve_js__pandoc_carve["pandoc-carve"]
    carve_js__sublime_carve_lsp["sublime-carve-lsp"]
    carve_js__carve_press["carve-press"]
    carve_js__carve_press["carve-press"]
    carve_js__carve_press["carve-press"]
    carve_js__homebrew_carve["homebrew-carve"]
    carve_js__webpack_loader_carve["webpack-loader-carve"]
    carve_js__webpack_loader_carve["webpack-loader-carve"]
    carve_js__webpack_loader_carve["webpack-loader-carve"]
    carve_js__docusaurus_carve["docusaurus-carve"]
    carve_js__docusaurus_carve["docusaurus-carve"]
    carve_js__docusaurus_carve["docusaurus-carve"]
    carve_js__obsidian_carve["obsidian-carve"]
    carve_js__obsidian_carve["obsidian-carve"]
    carve_js__carve_css["carve-css"]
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
    carve_js__carve_conformance["carve-conformance"]
    carve_js__carve_conformance["carve-conformance"]
    carve_js__carve_conformance["carve-conformance"]
    carve_js__carve_ast2_lab["carve-ast2-lab"]
    carve_js__unified_carve["unified-carve"]
    carve_js__unified_carve["unified-carve"]
    carve_js__orca_carve["orca-carve"]
  end
  carve_js -->|"f920e344"| carve_js__vite_plugin_carve
  carve_js -->|"pending #56"| carve_js__vite_plugin_carve
  carve_js -->|"pending #50"| carve_js__vite_plugin_carve
  carve_js -->|"a5a7bbd2"| carve_js__vscode_carve
  carve_js -->|"pending #488"| carve_js__vscode_carve
  carve_js -->|"33741feb"| carve_js__wp_carve
  carve_js -->|"pending #242"| carve_js__wp_carve
  carve_js -->|"f920e344"| carve_js__intellij_carve
  carve_js -->|"9c637827"| carve_js__carve_wysiwyg
  carve_js -->|"f920e344"| carve_js__eleventy_carve
  carve_js -->|"pending #70"| carve_js__eleventy_carve
  carve_js -->|"pending #66"| carve_js__eleventy_carve
  carve_js -->|"f920e344"| carve_js__astro_carve
  carve_js -->|"pending #64"| carve_js__astro_carve
  carve_js -->|"pending #60"| carve_js__astro_carve
  carve_js -->|"?"| carve_js__carve_bench
  carve_js -->|"41bd873c"| carve_js__carve_skill
  carve_js -->|"pending #247"| carve_js__carve_skill
  carve_js -->|"33741feb"| carve_js__pandoc_carve
  carve_js -->|"pending #312"| carve_js__pandoc_carve
  carve_js -->|"?"| carve_js__sublime_carve_lsp
  carve_js -->|"f920e344"| carve_js__carve_press
  carve_js -->|"pending #132"| carve_js__carve_press
  carve_js -->|"pending #127"| carve_js__carve_press
  carve_js -->|"0.1.17"| carve_js__homebrew_carve
  carve_js -->|"f920e344"| carve_js__webpack_loader_carve
  carve_js -->|"pending #43"| carve_js__webpack_loader_carve
  carve_js -->|"pending #40"| carve_js__webpack_loader_carve
  carve_js -->|"f920e344"| carve_js__docusaurus_carve
  carve_js -->|"pending #63"| carve_js__docusaurus_carve
  carve_js -->|"pending #60"| carve_js__docusaurus_carve
  carve_js -->|"fb271849"| carve_js__obsidian_carve
  carve_js -->|"pending #122"| carve_js__obsidian_carve
  carve_js -->|"f920e344"| carve_js__carve_css
  carve_js -->|"pending #87"| carve_js__carve_css
  carve_js -->|"pending #83"| carve_js__carve_css
  carve_js -->|"07666d85"| carve_js__carve_mcp
  carve_js -->|"pending #147"| carve_js__carve_mcp
  carve_js -->|"33741feb"| carve_js__carve_latex
  carve_js -->|"pending #52"| carve_js__carve_latex
  carve_js -->|"33741feb"| carve_js__carve_okf
  carve_js -->|"pending #33"| carve_js__carve_okf
  carve_js -->|"f920e344"| carve_js__reveal_carve
  carve_js -->|"=0.2.0-0"| carve_js__reveal_carve
  carve_js -->|"pending #75"| carve_js__reveal_carve
  carve_js -->|"pending #71"| carve_js__reveal_carve
  carve_js -->|"pending #71"| carve_js__reveal_carve
  carve_js -->|"c5df77f6"| carve_js__carve_proofs
  carve_js -->|"6d02fa70"| carve_js__carve_proofs
  carve_js -->|"8fe00fd6"| carve_js__carve_proofs
  carve_js -->|"5001ebb0"| carve_js__carve_proofs
  carve_js -->|"00fed5fe"| carve_js__carve_compat
  carve_js -->|"0.1.16"| carve_js__carve_conformance
  carve_js -->|"33741feb"| carve_js__carve_conformance
  carve_js -->|"c5df77f6"| carve_js__carve_conformance
  carve_js -->|"6d02fa70"| carve_js__carve_conformance
  carve_js -->|"8847f60f"| carve_js__carve_conformance
  carve_js -->|"a01cf96a"| carve_js__carve_conformance
  carve_js -->|"5001ebb0"| carve_js__carve_conformance
  carve_js -->|"pending #54"| carve_js__carve_conformance
  carve_js -->|"pending #53"| carve_js__carve_conformance
  carve_js -->|"0.1.14"| carve_js__carve_ast2_lab
  carve_js -->|"f920e344"| carve_js__unified_carve
  carve_js -->|"pending #13"| carve_js__unified_carve
  carve_js -->|"vendored"| carve_js__orca_carve
  subgraph fan_carve_grammars["uses carve-grammars"]
    carve_grammars(["carve-grammars"])
    carve_grammars__vscode_carve["vscode-carve"]
    carve_grammars__vscode_carve["vscode-carve"]
    carve_grammars__wp_carve["wp-carve"]
    carve_grammars__wp_carve["wp-carve"]
    carve_grammars__intellij_carve["intellij-carve"]
    carve_grammars__carve_wysiwyg["carve-wysiwyg"]
    carve_grammars__eleventy_carve["eleventy-carve"]
    carve_grammars__eleventy_carve["eleventy-carve"]
    carve_grammars__eleventy_carve["eleventy-carve"]
    carve_grammars__eleventy_carve["eleventy-carve"]
    carve_grammars__eleventy_carve["eleventy-carve"]
    carve_grammars__astro_carve["astro-carve"]
    carve_grammars__astro_carve["astro-carve"]
    carve_grammars__astro_carve["astro-carve"]
    carve_grammars__carve_press["carve-press"]
    carve_grammars__docusaurus_carve["docusaurus-carve"]
    carve_grammars__docusaurus_carve["docusaurus-carve"]
    carve_grammars__docusaurus_carve["docusaurus-carve"]
    carve_grammars__obsidian_carve["obsidian-carve"]
    carve_grammars__obsidian_carve["obsidian-carve"]
    carve_grammars__obsidian_carve["obsidian-carve"]
    carve_grammars__highlightjs_carve["highlightjs-carve"]
    carve_grammars__highlightjs_carve["highlightjs-carve"]
    carve_grammars__highlightjs_carve["highlightjs-carve"]
    carve_grammars__pygments_carve["pygments-carve"]
    carve_grammars__reveal_carve["reveal-carve"]
    carve_grammars__reveal_carve["reveal-carve"]
    carve_grammars__orca_carve["orca-carve"]
    carve_grammars__emacs_carve["emacs-carve"]
  end
  carve_grammars -->|"558680dd"| carve_grammars__vscode_carve
  carve_grammars -->|"pending #488"| carve_grammars__vscode_carve
  carve_grammars -->|"89b0aeef"| carve_grammars__wp_carve
  carve_grammars -->|"pending #242"| carve_grammars__wp_carve
  carve_grammars -->|"558680dd"| carve_grammars__intellij_carve
  carve_grammars -->|"cec44a41"| carve_grammars__carve_wysiwyg
  carve_grammars -->|"f94d2607"| carve_grammars__eleventy_carve
  carve_grammars -->|"^0.1.23"| carve_grammars__eleventy_carve
  carve_grammars -->|"pending #70"| carve_grammars__eleventy_carve
  carve_grammars -->|"pending #66"| carve_grammars__eleventy_carve
  carve_grammars -->|"pending #66"| carve_grammars__eleventy_carve
  carve_grammars -->|"f94d2607"| carve_grammars__astro_carve
  carve_grammars -->|"pending #64"| carve_grammars__astro_carve
  carve_grammars -->|"pending #60"| carve_grammars__astro_carve
  carve_grammars -->|"0.1.24"| carve_grammars__carve_press
  carve_grammars -->|"f94d2607"| carve_grammars__docusaurus_carve
  carve_grammars -->|"pending #63"| carve_grammars__docusaurus_carve
  carve_grammars -->|"pending #60"| carve_grammars__docusaurus_carve
  carve_grammars -->|"31215996"| carve_grammars__obsidian_carve
  carve_grammars -->|"carve-grammars"| carve_grammars__obsidian_carve
  carve_grammars -->|"pending #122"| carve_grammars__obsidian_carve
  carve_grammars -->|"f94d2607"| carve_grammars__highlightjs_carve
  carve_grammars -->|"pending #68"| carve_grammars__highlightjs_carve
  carve_grammars -->|"pending #64"| carve_grammars__highlightjs_carve
  carve_grammars -->|"5875ac2f"| carve_grammars__pygments_carve
  carve_grammars -->|"89b0aeef"| carve_grammars__reveal_carve
  carve_grammars -->|"pending #71"| carve_grammars__reveal_carve
  carve_grammars -->|"vendored"| carve_grammars__orca_carve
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
  carve -->|"197a42ca"| carve__intellij_carve
  carve -->|"?"| carve__symfony_carve
  carve -->|"?"| carve__hugo_carve
  carve -->|"?"| carve__shopware_carve
  carve -->|"?"| carve__laravel_carve
  carve -->|"16cb99e1"| carve__carve_skill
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
    carve_php__shopware_carve["shopware-carve"]
    carve_php__carve_bench["carve-bench"]
    carve_php__carve_php_media_embed["carve-php-media-embed"]
    carve_php__laravel_carve["laravel-carve"]
    carve_php__laravel_carve_demo["laravel-carve-demo"]
    carve_php__carve_php_chat["carve-php-chat"]
    carve_php__carve_php_chat["carve-php-chat"]
    carve_php__tempest_carve["tempest-carve"]
    carve_php__tempest_carve_demo["tempest-carve-demo"]
    carve_php__cakephp_carve["cakephp-carve"]
  end
  carve_php -->|"dev-main#16069d…"| carve_php__wp_carve
  carve_php -->|"dev-main#16069d…"| carve_php__symfony_carve
  carve_php -->|"dev-main#eef7a3…"| carve_php__symfony_carve_demo
  carve_php -->|"dev-main#16069d…"| carve_php__shopware_carve
  carve_php -->|"pending #122"| carve_php__shopware_carve
  carve_php -->|"?"| carve_php__carve_bench
  carve_php -->|"dev-main#16069d…"| carve_php__carve_php_media_embed
  carve_php -->|"dev-main#16069d…"| carve_php__laravel_carve
  carve_php -->|"dev-main#eef7a3…"| carve_php__laravel_carve_demo
  carve_php -->|"dev-main#16069d…"| carve_php__carve_php_chat
  carve_php -->|"pending #41"| carve_php__carve_php_chat
  carve_php -->|"dev-main#16069d…"| carve_php__tempest_carve
  carve_php -->|"dev-main#eef7a3…"| carve_php__tempest_carve_demo
  carve_php -->|"dev-main#16069d…"| carve_php__cakephp_carve
  subgraph fan_carve_rs["uses carve-rs"]
    carve_rs(["carve-rs"])
    carve_rs__hugo_carve["hugo-carve"]
    carve_rs__carve_bench["carve-bench"]
    carve_rs__carve_bench["carve-bench"]
    carve_rs__homebrew_carve["homebrew-carve"]
    carve_rs__carve_mcp["carve-mcp"]
    carve_rs__carve_mcp["carve-mcp"]
    carve_rs__carve_mcp["carve-mcp"]
    carve_rs__echo_carve["echo-carve"]
    carve_rs__docling_carve["docling-carve"]
    carve_rs__docling_carve["docling-carve"]
  end
  carve_rs -->|"?"| carve_rs__hugo_carve
  carve_rs -->|"0.1.14"| carve_rs__carve_bench
  carve_rs -->|"package = carve…"| carve_rs__carve_bench
  carve_rs -->|"0.1.15"| carve_rs__homebrew_carve
  carve_rs -->|"4bf25c8a"| carve_rs__carve_mcp
  carve_rs -->|"0.1.14"| carve_rs__carve_mcp
  carve_rs -->|"pending #147"| carve_rs__carve_mcp
  carve_rs -->|"d943d36d"| carve_rs__echo_carve
  carve_rs -->|"d943d36d"| carve_rs__docling_carve
  carve_rs -->|"pending #31"| carve_rs__docling_carve
  subgraph fan_carve_py["uses carve-py"]
    carve_py(["carve-py"])
    carve_py__mkdocs_carve["mkdocs-carve"]
    carve_py__mkdocs_carve["mkdocs-carve"]
    carve_py__mkdocs_carve["mkdocs-carve"]
    carve_py__pdf_to_carve["pdf-to-carve"]
    carve_py__pdf_to_carve["pdf-to-carve"]
    carve_py__zensical_carve["zensical-carve"]
    carve_py__zensical_carve["zensical-carve"]
    carve_py__zensical_carve["zensical-carve"]
  end
  carve_py -->|"@ git+https://g…"| carve_py__mkdocs_carve
  carve_py -->|"pending #62"| carve_py__mkdocs_carve
  carve_py -->|"pending #58"| carve_py__mkdocs_carve
  carve_py -->|"@ git+https://g…"| carve_py__pdf_to_carve
  carve_py -->|"pending #63"| carve_py__pdf_to_carve
  carve_py -->|"@ git+https://g…"| carve_py__zensical_carve
  carve_py -->|"pending #65"| carve_py__zensical_carve
  carve_py -->|"pending #60"| carve_py__zensical_carve
  subgraph fan_carve_css["uses carve-css"]
    carve_css(["carve-css"])
    carve_css__carve["carve"]
    carve_css__vscode_carve["vscode-carve"]
    carve_css__vscode_carve["vscode-carve"]
    carve_css__intellij_carve["intellij-carve"]
    carve_css__carve_wysiwyg["carve-wysiwyg"]
    carve_css__carve_pdf["carve-pdf"]
    carve_css__orca_carve["orca-carve"]
  end
  carve_css -->|"ad402980"| carve_css__carve
  carve_css -->|"ad402980"| carve_css__vscode_carve
  carve_css -->|"pending #488"| carve_css__vscode_carve
  carve_css -->|"ad402980"| carve_css__intellij_carve
  carve_css -->|"5c3547fe"| carve_css__carve_wysiwyg
  carve_css -->|"f96a5e9"| carve_css__carve_pdf
  carve_css -->|"vendored"| carve_css__orca_carve
  subgraph fan_carve_lsp["uses carve-lsp"]
    carve_lsp(["carve-lsp"])
    carve_lsp__vscode_carve["vscode-carve"]
    carve_lsp__vscode_carve["vscode-carve"]
    carve_lsp__intellij_carve["intellij-carve"]
    carve_lsp__sublime_carve_lsp["sublime-carve-lsp"]
    carve_lsp__sublime_carve_lsp["sublime-carve-lsp"]
    carve_lsp__obsidian_carve["obsidian-carve"]
    carve_lsp__obsidian_carve["obsidian-carve"]
  end
  carve_lsp -->|"5d1cb4f1"| carve_lsp__vscode_carve
  carve_lsp -->|"pending #488"| carve_lsp__vscode_carve
  carve_lsp -->|"5950b7a4"| carve_lsp__intellij_carve
  carve_lsp -->|"9bdefb1e"| carve_lsp__sublime_carve_lsp
  carve_lsp -->|"pending #44"| carve_lsp__sublime_carve_lsp
  carve_lsp -->|"9bdefb1e"| carve_lsp__obsidian_carve
  carve_lsp -->|"pending #122"| carve_lsp__obsidian_carve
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
  subgraph fan_pygments_carve["uses pygments-carve"]
    pygments_carve(["pygments-carve"])
    pygments_carve__carve_pdf["carve-pdf"]
    pygments_carve__zensical_carve["zensical-carve"]
    pygments_carve__zensical_carve["zensical-carve"]
  end
  pygments_carve -->|"686d11d5"| pygments_carve__carve_pdf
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
  carve_php_media_embed -->|"dev-main#b4b9ac…"| carve_php_media_embed__wp_carve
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
  class carve_js__orca_carve undefined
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
  class carve_grammars__orca_carve undefined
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
  class carve_rs__carve_bench old
  class carve_rs__homebrew_carve ok
  class carve_rs__carve_mcp bad
  class carve_rs__echo_carve bad
  class carve_rs__docling_carve bad
  class carve_py__mkdocs_carve range
  class carve_py__pdf_to_carve range
  class carve_py__zensical_carve range
  class carve_css__carve bad
  class carve_css__vscode_carve bad
  class carve_css__intellij_carve bad
  class carve_css__carve_wysiwyg bad
  class carve_css__carve_pdf bad
  class carve_css__orca_carve undefined
  class carve_lsp__vscode_carve bad
  class carve_lsp__intellij_carve bad
  class carve_lsp__sublime_carve_lsp bad
  class carve_lsp__obsidian_carve bad
  class carve_rb__jekyll_carve range
  class carve_rb__carve_hexapdf range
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
| `astro-carve` | `carve-js` | `github:markup-carve/carve-js#f920e3444d2c35…` | `f920e344` | 🔴 not a release | 1488 past 0.1.17, 20 behind main |
| `astro-carve` | `carve-grammars` | `github:markup-carve/carve-grammars#f94d2607…` | `f94d2607` | 🔴 not a release | 83 past v0.1.24, 2 behind main |
| `astro-carve` | `carve-js` | `github:markup-carve/carve-js#33741febd8dfae…` | `33741feb` | 🔴 not a release (pending astro-carve#64) | 1499 past 0.1.17, 9 behind main |
| `astro-carve` | `carve-grammars` | `github:markup-carve/carve-grammars#89b0aeef…` | `89b0aeef` | 🔴 not a release (pending astro-carve#64) | 84 past v0.1.24, 1 behind main |
| `astro-carve` | `carve-js` | `github:markup-carve/carve-js#2003ec4327a736…` | `2003ec43` | 🔴 not a release (pending astro-carve#60) | 1062 past 0.1.17, 446 behind main |
| `astro-carve` | `carve-grammars` | `github:markup-carve/carve-grammars#5875ac2f…` | `5875ac2f` | 🔴 not a release (pending astro-carve#60) | 51 past v0.1.24, 34 behind main |
| `carve` | `carve-lsp` | `github:markup-carve/carve-lsp#d0875ced05f1c…` | `d0875ced` | 🔴 not a release | 14 past v0.1.17, 22 behind main |
| `carve` | `carve-js` | `github:markup-carve/carve-js#72629c520a4f81…` | `72629c52` | 🔴 not a release | 1458 past 0.1.17, 50 behind main |
| `carve` | `carve-css` | `github:markup-carve/carve-css#ad402980774f1…` | `ad402980` | 🔴 not a release | 8 past 0.1.10, 9 behind main |
| `carve` | `carve-grammars` | `github:markup-carve/carve-grammars#e70587fd…` | `e70587fd` | 🔴 not a release | 46 past v0.1.24, 39 behind main |
| `carve` | `vite-plugin-carve` | `git+https://github.com/markup-carve/vite-pl…` | `ac9ff163` | 🔴 not a release | 6 past 0.1.4, 5 behind main |
| `carve-ast2-lab` | `carve` | `https://github.com/markup-carve/carve.git` | `2d8e545e` | 🔴 not a release | 956 BEHIND 0.1.14, 2351 behind main |
| `carve-compat` | `carve-js` | `git+https://github.com/markup-carve/carve-j…` | `00fed5fe` | 🔴 not a release | 1889 BEHIND 0.1.17, 3397 behind main |
| `carve-components` | `carve-js` | `git+https://github.com/markup-carve/carve-j…` | `f920e344` | 🔴 not a release | 1488 past 0.1.17, 20 behind main |
| `carve-components` | `carve-js` | `git+https://github.com/markup-carve/carve-j…` | `33741feb` | 🔴 not a release (pending carve-components#53) | 1499 past 0.1.17, 9 behind main |
| `carve-components` | `carve-js` | `git+https://github.com/markup-carve/carve-j…` | `edd6e00a` | 🔴 not a release (pending carve-components#48) | 853 past 0.1.17, 655 behind main |
| `carve-conformance` | `carve` | `https://github.com/markup-carve/carve.git` | `d20ebd94` | 🔴 not a release | 1866 BEHIND 0.1.14, 3261 behind main |
| `carve-conformance` | `carve-js` | `github:markup-carve/carve-js#33741febd8dfae…` | `33741feb` | 🔴 not a release | 1499 past 0.1.17, 9 behind main |
| `carve-conformance` | `carve-js` | `github:markup-carve/carve-js#c5df77f658c80a…` | `c5df77f6` | 🔴 not a release | 2073 BEHIND 0.1.17, 3581 behind main |
| `carve-conformance` | `carve-js` | `github:markup-carve/carve-js#6d02fa7062dd03…` | `6d02fa70` | 🔴 not a release | 1933 BEHIND 0.1.17, 3441 behind main |
| `carve-conformance` | `carve-js` | `github:markup-carve/carve-js#8847f60fd045c5…` | `8847f60f` | 🔴 not a release | 1505 past 0.1.17, 3 behind main |
| `carve-conformance` | `carve-js` | `github:markup-carve/carve-js#a01cf96a2555e6…` | `a01cf96a` | 🔴 not a release | 1961 BEHIND 0.1.17, 3469 behind main |
| `carve-conformance` | `carve-js` | `github:markup-carve/carve-js#5001ebb049eda7…` | `5001ebb0` | 🔴 not a release | 1957 BEHIND 0.1.17, 3465 behind main |
| `carve-conformance` | `carve-js` | `github:markup-carve/carve-js#8847f60fd045c5…` | `8847f60f` | 🔴 not a release (pending carve-conformance#54) | 1505 past 0.1.17, 3 behind main |
| `carve-conformance` | `carve-js` | `github:markup-carve/carve-js#8847f60fd045c5…` | `8847f60f` | 🔴 not a release (pending carve-conformance#53) | 1505 past 0.1.17, 3 behind main |
| `carve-css` | `carve-js` | `github:markup-carve/carve-js#f920e3444d2c35…` | `f920e344` | 🔴 not a release | 1488 past 0.1.17, 20 behind main |
| `carve-css` | `carve-js` | `github:markup-carve/carve-js#33741febd8dfae…` | `33741feb` | 🔴 not a release (pending carve-css#87) | 1499 past 0.1.17, 9 behind main |
| `carve-css` | `carve-js` | `github:markup-carve/carve-js#edd6e00a76729c…` | `edd6e00a` | 🔴 not a release (pending carve-css#83) | 853 past 0.1.17, 655 behind main |
| `carve-grammars` | `carve` | `https://github.com/markup-carve/carve` | `1c8d5679` | 🔴 not a release | 1101 past 0.1.14, 294 behind main |
| `carve-grammars` | `carve-js` | `github:markup-carve/carve-js#a5a7bbd2c47487…` | `a5a7bbd2` | 🔴 not a release | 1139 past 0.1.17, 369 behind main |
| `carve-grammars` | `carve-js` | `github:markup-carve/carve-js#33741febd8dfae…` | `33741feb` | 🔴 not a release (pending carve-grammars#1049) | 1499 past 0.1.17, 9 behind main |
| `carve-js` | `carve` | `https://github.com/markup-carve/carve.git` | `197a42ca` | 🔴 not a release | 1352 past 0.1.14, 43 behind main |
| `carve-latex` | `carve-js` | `github:markup-carve/carve-js#33741febd8dfae…` | `33741feb` | 🔴 not a release | 1499 past 0.1.17, 9 behind main |
| `carve-latex` | `carve-js` | `github:markup-carve/carve-js#edd6e00a76729c…` | `edd6e00a` | 🔴 not a release (pending carve-latex#52) | 853 past 0.1.17, 655 behind main |
| `carve-lsp` | `carve` | `https://github.com/markup-carve/carve.git` | `1c8d5679` | 🔴 not a release | 1101 past 0.1.14, 294 behind main |
| `carve-lsp` | `carve-js` | `github:markup-carve/carve-js#5e42377b25432f…` | `5e42377b` | 🔴 not a release | 1218 past 0.1.17, 290 behind main |
| `carve-lsp` | `carve-js` | `github:markup-carve/carve-js#33741febd8dfae…` | `33741feb` | 🔴 not a release (pending carve-lsp#691) | 1499 past 0.1.17, 9 behind main |
| `carve-mcp` | `carve-js` | `github:markup-carve/carve-js#07666d856e70fa…` | `07666d85` | 🔴 not a release | 1493 past 0.1.17, 15 behind main |
| `carve-mcp` | `carve-rs` | `https://github.com/markup-carve/carve-rs#4b…` | `4bf25c8a` | 🔴 not a release | 703 past 0.1.15, 15 behind main |
| `carve-mcp` | `carve-js` | `github:markup-carve/carve-js#edd6e00a76729c…` | `edd6e00a` | 🔴 not a release (pending carve-mcp#147) | 853 past 0.1.17, 655 behind main |
| `carve-mcp` | `carve-rs` | `https://github.com/markup-carve/carve-rs#83…` | `8388a5a4` | 🔴 not a release (pending carve-mcp#147) | 192 past 0.1.15, 528 behind main |
| `carve-okf` | `carve-js` | `github:markup-carve/carve-js#33741febd8dfae…` | `33741feb` | 🔴 not a release | 1499 past 0.1.17, 9 behind main |
| `carve-okf` | `carve-js` | `github:markup-carve/carve-js#edd6e00a76729c…` | `edd6e00a` | 🔴 not a release (pending carve-okf#33) | 853 past 0.1.17, 655 behind main |
| `carve-pdf` | `pygments-carve` | `pygments-carve@686d11d5767ecd1591a89e37818e…` | `686d11d5` | 🔴 not a release | vendored in lib/carve_lexer.py, 20 past 0.1.5, 2 behind main |
| `carve-pdf` | `carve-css` | `carve-css@f96a5e9` | `f96a5e9` | 🔴 not a release | vendored in themes/carve-css/UPSTREAM.md, 0 past 0.1.10, 33 behind main |
| `carve-press` | `carve-js` | `github:markup-carve/carve-js#f920e3444d2c35…` | `f920e344` | 🔴 not a release | 1488 past 0.1.17, 20 behind main |
| `carve-press` | `carve-js` | `github:markup-carve/carve-js#33741febd8dfae…` | `33741feb` | 🔴 not a release (pending carve-press#132) | 1499 past 0.1.17, 9 behind main |
| `carve-press` | `carve-js` | `github:markup-carve/carve-js#2003ec4327a736…` | `2003ec43` | 🔴 not a release (pending carve-press#127) | 1062 past 0.1.17, 446 behind main |
| `carve-proofs` | `carve` | `https://github.com/markup-carve/carve.git` | `d20ebd94` | 🔴 not a release | 1866 BEHIND 0.1.14, 3261 behind main |
| `carve-proofs` | `carve-js` | `github:markup-carve/carve-js#c5df77f658c80a…` | `c5df77f6` | 🔴 not a release | 2073 BEHIND 0.1.17, 3581 behind main |
| `carve-proofs` | `carve-js` | `github:markup-carve/carve-js#6d02fa7062dd03…` | `6d02fa70` | 🔴 not a release | 1933 BEHIND 0.1.17, 3441 behind main |
| `carve-proofs` | `carve-js` | `github:markup-carve/carve-js#8fe00fd672e1d9…` | `8fe00fd6` | 🔴 not a release | 1 past 0.1.17, 3470 behind main |
| `carve-proofs` | `carve-js` | `github:markup-carve/carve-js#5001ebb049eda7…` | `5001ebb0` | 🔴 not a release | 1957 BEHIND 0.1.17, 3465 behind main |
| `carve-py` | `carve-rs` | `https://github.com/markup-carve/carve-rs#d9…` | `d943d36d` | 🔴 not a release | 710 past 0.1.15, 8 behind main |
| `carve-py` | `carve-rs` | `https://github.com/markup-carve/carve-rs#ef…` | `efbd280c` | 🔴 not a release (pending carve-py#154) | 333 past 0.1.15, 387 behind main |
| `carve-rb` | `carve-rs` | `https://github.com/markup-carve/carve-rs#d9…` | `d943d36d` | 🔴 not a release | 710 past 0.1.15, 8 behind main |
| `carve-rb` | `carve-rs` | `https://github.com/markup-carve/carve-rs#41…` | `41596a52` | 🔴 not a release (pending carve-rb#297) | 462 past 0.1.15, 256 behind main |
| `carve-skill` | `carve` | `https://github.com/markup-carve/carve.git` | `16cb99e1` | 🔴 not a release | 1378 past 0.1.14, 17 behind main |
| `carve-skill` | `carve-js` | `github:markup-carve/carve-js#41bd873c70f0ab…` | `41bd873c` | 🔴 not a release | 1494 past 0.1.17, 14 behind main |
| `carve-skill` | `carve-js` | `github:markup-carve/carve-js#42644b716ea55e…` | `42644b71` | 🔴 not a release (pending carve-skill#247) | 1099 past 0.1.17, 409 behind main |
| `carve-wasm` | `carve-rs` | `https://github.com/markup-carve/carve-rs#d9…` | `d943d36d` | 🔴 not a release | 710 past 0.1.15, 8 behind main |
| `carve-wasm` | `carve-rs` | `https://github.com/markup-carve/carve-rs#88…` | `8809210e` | 🔴 not a release (pending carve-wasm#216) | 411 past 0.1.15, 309 behind main |
| `carve-wysiwyg` | `carve-js` | `github:markup-carve/carve-js#9c637827b7762f…` | `9c637827` | 🔴 not a release | 1479 past 0.1.17, 29 behind main |
| `carve-wysiwyg` | `carve-css` | `github:markup-carve/carve-css#5c3547fe489ea…` | `5c3547fe` | 🔴 not a release | 14 past 0.1.10, 3 behind main |
| `carve-wysiwyg` | `carve-grammars` | `github:markup-carve/carve-grammars#cec44a41…` | `cec44a41` | 🔴 not a release | 82 past v0.1.24, 3 behind main |
| `docling-carve` | `carve-rs` | `https://github.com/markup-carve/carve-rs#d9…` | `d943d36d` | 🔴 not a release | 710 past 0.1.15, 8 behind main |
| `docling-carve` | `carve-rs` | `https://github.com/markup-carve/carve-rs#28…` | `284c05f3` | 🔴 not a release (pending docling-carve#31) | 191 past 0.1.15, 529 behind main |
| `docusaurus-carve` | `carve-js` | `github:markup-carve/carve-js#f920e3444d2c35…` | `f920e344` | 🔴 not a release | 1488 past 0.1.17, 20 behind main |
| `docusaurus-carve` | `carve-grammars` | `github:markup-carve/carve-grammars#f94d2607…` | `f94d2607` | 🔴 not a release | 83 past v0.1.24, 2 behind main |
| `docusaurus-carve` | `carve-js` | `github:markup-carve/carve-js#33741febd8dfae…` | `33741feb` | 🔴 not a release (pending docusaurus-carve#63) | 1499 past 0.1.17, 9 behind main |
| `docusaurus-carve` | `carve-grammars` | `github:markup-carve/carve-grammars#89b0aeef…` | `89b0aeef` | 🔴 not a release (pending docusaurus-carve#63) | 84 past v0.1.24, 1 behind main |
| `docusaurus-carve` | `carve-js` | `github:markup-carve/carve-js#fb2718493f3bcb…` | `fb271849` | 🔴 not a release (pending docusaurus-carve#60) | 857 past 0.1.17, 651 behind main |
| `docusaurus-carve` | `carve-grammars` | `github:markup-carve/carve-grammars#5875ac2f…` | `5875ac2f` | 🔴 not a release (pending docusaurus-carve#60) | 51 past v0.1.24, 34 behind main |
| `echo-carve` | `carve-rs` | `https://github.com/markup-carve/carve-rs.gi…` | `d943d36d` | 🔴 not a release | 710 past 0.1.15, 8 behind main |
| `eleventy-carve` | `carve-js` | `github:markup-carve/carve-js#f920e3444d2c35…` | `f920e344` | 🔴 not a release | 1488 past 0.1.17, 20 behind main |
| `eleventy-carve` | `carve-grammars` | `github:markup-carve/carve-grammars#f94d2607…` | `f94d2607` | 🔴 not a release | 83 past v0.1.24, 2 behind main |
| `eleventy-carve` | `carve-js` | `github:markup-carve/carve-js#33741febd8dfae…` | `33741feb` | 🔴 not a release (pending eleventy-carve#70) | 1499 past 0.1.17, 9 behind main |
| `eleventy-carve` | `carve-grammars` | `github:markup-carve/carve-grammars#89b0aeef…` | `89b0aeef` | 🔴 not a release (pending eleventy-carve#70) | 84 past v0.1.24, 1 behind main |
| `eleventy-carve` | `carve-js` | `github:markup-carve/carve-js#2003ec4327a736…` | `2003ec43` | 🔴 not a release (pending eleventy-carve#66) | 1062 past 0.1.17, 446 behind main |
| `eleventy-carve` | `carve-grammars` | `github:markup-carve/carve-grammars#5875ac2f…` | `5875ac2f` | 🔴 not a release (pending eleventy-carve#66) | 51 past v0.1.24, 34 behind main |
| `highlightjs-carve` | `carve-grammars` | `github:markup-carve/carve-grammars#f94d2607` | `f94d2607` | 🔴 not a release | 83 past v0.1.24, 2 behind main |
| `highlightjs-carve` | `carve-grammars` | `github:markup-carve/carve-grammars#89b0aeef` | `89b0aeef` | 🔴 not a release (pending highlightjs-carve#68) | 84 past v0.1.24, 1 behind main |
| `highlightjs-carve` | `carve-grammars` | `github:markup-carve/carve-grammars#31215996` | `31215996` | 🔴 not a release (pending highlightjs-carve#64) | 16 past v0.1.24, 69 behind main |
| `intellij-carve` | `carve` | `https://github.com/markup-carve/carve` | `197a42ca` | 🔴 not a release | 1352 past 0.1.14, 43 behind main |
| `intellij-carve` | `carve-lsp` | `github:markup-carve/carve-lsp#5950b7a420ddb…` | `5950b7a4` | 🔴 not a release | 33 past v0.1.17, 1 behind main |
| `intellij-carve` | `carve-css` | `carve-css@ad402980774f107c239cc03afc13f8e18…` | `ad402980` | 🔴 not a release | vendored in src/main/resources/css/contrast.css, 8 past 0.1.10, 9 behind main |
| `intellij-carve` | `carve-js` | `carve-js@f920e3444d2c35a5570659c60be33b5091…` | `f920e344` | 🔴 not a release | vendored in src/main/resources/js/carve.iife.js, 1488 past 0.1.17, 20 behind main |
| `intellij-carve` | `carve-grammars` | `carve-grammars@558680dd08616f3bb30a83d069e1…` | `558680dd` | 🔴 not a release | vendored in tools/vendor-preview-assets.sh, 34 past v0.1.24, 51 behind main |
| `obsidian-carve` | `carve-js` | `github:markup-carve/carve-js#fb2718493f3bcb…` | `fb271849` | 🔴 not a release | 857 past 0.1.17, 651 behind main |
| `obsidian-carve` | `carve-grammars` | `github:markup-carve/carve-grammars#31215996…` | `31215996` | 🔴 not a release | 16 past v0.1.24, 69 behind main |
| `obsidian-carve` | `carve-lsp` | `github:markup-carve/carve-lsp#9bdefb1ec81fa…` | `9bdefb1e` | 🔴 not a release | 10 past v0.1.17, 26 behind main |
| `obsidian-carve` | `carve-js` | `github:markup-carve/carve-js#33741febd8dfae…` | `33741feb` | 🔴 not a release (pending obsidian-carve#122) | 1499 past 0.1.17, 9 behind main |
| `obsidian-carve` | `carve-grammars` | `github:markup-carve/carve-grammars#89b0aeef…` | `89b0aeef` | 🔴 not a release (pending obsidian-carve#122) | 84 past v0.1.24, 1 behind main |
| `obsidian-carve` | `carve-lsp` | `github:markup-carve/carve-lsp#5950b7a420ddb…` | `5950b7a4` | 🔴 not a release (pending obsidian-carve#122) | 33 past v0.1.17, 1 behind main |
| `pandoc-carve` | `carve-js` | `github:markup-carve/carve-js#33741febd8dfae…` | `33741feb` | 🔴 not a release | 1499 past 0.1.17, 9 behind main |
| `pandoc-carve` | `carve-js` | `github:markup-carve/carve-js#fb2718493f3bcb…` | `fb271849` | 🔴 not a release (pending pandoc-carve#312) | 857 past 0.1.17, 651 behind main |
| `pygments-carve` | `carve` | `https://github.com/markup-carve/carve.git` | `eb8ffcdb` | 🔴 not a release | 963 past 0.1.14, 432 behind main |
| `pygments-carve` | `carve-grammars` | `https://github.com/markup-carve/carve-gramm…` | `5875ac2f` | 🔴 not a release | 51 past v0.1.24, 34 behind main |
| `reveal-carve` | `carve-grammars` | `github:markup-carve/carve-grammars#89b0aeef…` | `89b0aeef` | 🔴 not a release | 84 past v0.1.24, 1 behind main |
| `reveal-carve` | `carve-js` | `github:markup-carve/carve-js#f920e3444d2c35…` | `f920e344` | 🔴 not a release | 1488 past 0.1.17, 20 behind main |
| `reveal-carve` | `carve-js` | `github:markup-carve/carve-js#33741febd8dfae…` | `33741feb` | 🔴 not a release (pending reveal-carve#75) | 1499 past 0.1.17, 9 behind main |
| `reveal-carve` | `carve-grammars` | `github:markup-carve/carve-grammars#31215996…` | `31215996` | 🔴 not a release (pending reveal-carve#71) | 16 past v0.1.24, 69 behind main |
| `reveal-carve` | `carve-js` | `github:markup-carve/carve-js#f60995a9b75963…` | `f60995a9` | 🔴 not a release (pending reveal-carve#71) | 1070 past 0.1.17, 438 behind main |
| `sublime-carve-lsp` | `carve-lsp` | `github:markup-carve/carve-lsp#9bdefb1ec81fa…` | `9bdefb1e` | 🔴 not a release | 10 past v0.1.17, 26 behind main |
| `sublime-carve-lsp` | `carve-lsp` | `github:markup-carve/carve-lsp#5950b7a420ddb…` | `5950b7a4` | 🔴 not a release (pending sublime-carve-lsp#44) | 33 past v0.1.17, 1 behind main |
| `unified-carve` | `carve-js` | `github:markup-carve/carve-js#f920e3444d2c35…` | `f920e344` | 🔴 not a release | 1488 past 0.1.17, 20 behind main |
| `unified-carve` | `carve-js` | `github:markup-carve/carve-js#33741febd8dfae…` | `33741feb` | 🔴 not a release (pending unified-carve#13) | 1499 past 0.1.17, 9 behind main |
| `vite-plugin-carve` | `carve-js` | `github:markup-carve/carve-js#f920e3444d2c35…` | `f920e344` | 🔴 not a release | 1488 past 0.1.17, 20 behind main |
| `vite-plugin-carve` | `carve-js` | `github:markup-carve/carve-js#33741febd8dfae…` | `33741feb` | 🔴 not a release (pending vite-plugin-carve#56) | 1499 past 0.1.17, 9 behind main |
| `vite-plugin-carve` | `carve-js` | `github:markup-carve/carve-js#edd6e00a76729c…` | `edd6e00a` | 🔴 not a release (pending vite-plugin-carve#50) | 853 past 0.1.17, 655 behind main |
| `vscode-carve` | `carve` | `https://github.com/markup-carve/carve` | `1c8d5679` | 🔴 not a release | 1101 past 0.1.14, 294 behind main |
| `vscode-carve` | `carve-js` | `github:markup-carve/carve-js#a5a7bbd2c47487…` | `a5a7bbd2` | 🔴 not a release | 1139 past 0.1.17, 369 behind main |
| `vscode-carve` | `carve-lsp` | `github:markup-carve/carve-lsp#5d1cb4f1ff8ef…` | `5d1cb4f1` | 🔴 not a release | 15 past v0.1.17, 21 behind main |
| `vscode-carve` | `carve-css` | `github:markup-carve/carve-css#ad402980774f1…` | `ad402980` | 🔴 not a release | 8 past 0.1.10, 9 behind main |
| `vscode-carve` | `carve-grammars` | `github:markup-carve/carve-grammars#558680dd…` | `558680dd` | 🔴 not a release | 34 past v0.1.24, 51 behind main |
| `vscode-carve` | `carve-js` | `github:markup-carve/carve-js#33741febd8dfae…` | `33741feb` | 🔴 not a release (pending vscode-carve#488) | 1499 past 0.1.17, 9 behind main |
| `vscode-carve` | `carve-lsp` | `github:markup-carve/carve-lsp#5950b7a420ddb…` | `5950b7a4` | 🔴 not a release (pending vscode-carve#488) | 33 past v0.1.17, 1 behind main |
| `vscode-carve` | `carve-css` | `github:markup-carve/carve-css#97be10d15c453…` | `97be10d1` | 🔴 not a release (pending vscode-carve#488) | 16 past 0.1.10, 1 behind main |
| `vscode-carve` | `carve-grammars` | `github:markup-carve/carve-grammars#89b0aeef…` | `89b0aeef` | 🔴 not a release (pending vscode-carve#488) | 84 past v0.1.24, 1 behind main |
| `webpack-loader-carve` | `carve-js` | `github:markup-carve/carve-js#f920e3444d2c35…` | `f920e344` | 🔴 not a release | 1488 past 0.1.17, 20 behind main |
| `webpack-loader-carve` | `carve-js` | `github:markup-carve/carve-js#33741febd8dfae…` | `33741feb` | 🔴 not a release (pending webpack-loader-carve#43) | 1499 past 0.1.17, 9 behind main |
| `webpack-loader-carve` | `carve-js` | `github:markup-carve/carve-js#2003ec4327a736…` | `2003ec43` | 🔴 not a release (pending webpack-loader-carve#40) | 1062 past 0.1.17, 446 behind main |
| `wp-carve` | `carve-js` | `github:markup-carve/carve-js#33741febd8dfae…` | `33741feb` | 🔴 not a release | 1499 past 0.1.17, 9 behind main |
| `wp-carve` | `carve-grammars` | `github:markup-carve/carve-grammars#89b0aeef…` | `89b0aeef` | 🔴 not a release | 84 past v0.1.24, 1 behind main |
| `wp-carve` | `carve-js` | `github:markup-carve/carve-js#a5a7bbd2c47487…` | `a5a7bbd2` | 🔴 not a release (pending wp-carve#242) | 1139 past 0.1.17, 369 behind main |
| `wp-carve` | `carve-grammars` | `github:markup-carve/carve-grammars#cd7f05fa…` | `cd7f05fa` | 🔴 not a release (pending wp-carve#242) | 52 past v0.1.24, 33 behind main |
| `obsidian-carve` | `carve-grammars` | `carve-grammars` | - | 🟠 unpinned-vendor | vendored in scripts/no-git-dependencies.mjs, header names no commit |
| `zed-carve` | `tree-sitter-carve` | `https://github.com/markup-carve/tree-sitter…` | - | 🟠 unpinned | no ref: tracks the default branch |
| `carve-ast2-lab` | `carve-js` | `0.1.14` | `0.1.14` | 🟡 older release | latest release is 0.1.17 |
| `carve-bench` | `carve-rs` | `=0.1.14` | `0.1.14` | 🟡 older release | latest release is 0.1.15 |
| `carve-conformance` | `carve-js` | `github:markup-carve/carve-js#130a0423658b74…` | `0.1.16` | 🟡 older release | the 0.1.16 tag; latest is 0.1.17 |
| `carve-mcp` | `carve-rs` | `=0.1.14` | `0.1.14` | 🟡 older release | latest release is 0.1.15 |
| `cakephp-carve` | `carve-php` | `dev-main#16069d2b7542f95483946bfe14ccdf2e45…` | `dev-main#16069d2b7542f95483946bfe14ccdf2e45ee85d6` | 🟦 range | a range floats to whatever the registry serves |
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
| `carve-php-chat` | `carve-php` | `dev-main#16069d2b7542f95483946bfe14ccdf2e45…` | `dev-main#16069d2b7542f95483946bfe14ccdf2e45ee85d6` | 🟦 range | a range floats to whatever the registry serves |
| `carve-php-chat` | `carve-php` | `dev-main#6ceebc52181efc1f5dfe6f5e7964b75c43…` | `dev-main#6ceebc52181efc1f5dfe6f5e7964b75c43f13a90` | 🟦 range (pending carve-php-chat#41) | a range floats to whatever the registry serves |
| `carve-php-media-embed` | `carve-php` | `dev-main#16069d2b7542f95483946bfe14ccdf2e45…` | `dev-main#16069d2b7542f95483946bfe14ccdf2e45ee85d6` | 🟦 range | a range floats to whatever the registry serves |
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
| `laravel-carve` | `carve-php` | `dev-main#16069d2b7542f95483946bfe14ccdf2e45…` | `dev-main#16069d2b7542f95483946bfe14ccdf2e45ee85d6` | 🟦 range | a range floats to whatever the registry serves |
| `laravel-carve` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/engine-drift.yml, not in any manifest |
| `laravel-carve-demo` | `carve-php` | `dev-main#eef7a32857f5308b73c9ff724feae9969a…` | `dev-main#eef7a32857f5308b73c9ff724feae9969a18f746` | 🟦 range | a range floats to whatever the registry serves |
| `laravel-carve-demo` | `laravel-carve` | `dev-main` | `dev-main` | 🟦 range | a range floats to whatever the registry serves |
| `mkdocs-carve` | `carve-py` | `@ git+https://github.com/markup-carve/carve…` | `@ git+https://github.com/markup-carve/carve-py@4ed69884a23ab673d6dfaa736e170c3fa1520c06` | 🟦 range | a range floats to whatever the registry serves |
| `mkdocs-carve` | `carve-py` | `>=0.2.0,<0.3.0` | `>=0.2.0,<0.3.0` | 🟦 range (pending mkdocs-carve#62) | a range floats to whatever the registry serves |
| `mkdocs-carve` | `carve-py` | `@ git+https://github.com/markup-carve/carve…` | `@ git+https://github.com/markup-carve/carve-py@8444f42cb4c2a73517be9781144f57d8fff5960d` | 🟦 range (pending mkdocs-carve#58) | a range floats to whatever the registry serves |
| `orca-carve` | `carve-js` | `vendored` | - | 🔗 undeclared | .carve-deps.json (vendored): vendor/carve-preview.js is an esbuild bundle of carve-js; vendor/SOURCES.json records the commit |
| `orca-carve` | `carve-css` | `vendored` | - | 🔗 undeclared | .carve-deps.json (vendored): vendor/carve.css is built from carve-css src; vendor/SOURCES.json records the commit |
| `orca-carve` | `carve-grammars` | `vendored` | - | 🔗 undeclared | .carve-deps.json (vendored): syntaxes/carve.tmLanguage.json and vendor/hljs come from carve-grammars; vendor/SOURCES.json records the commit |
| `pdf-to-carve` | `carve-py` | `@ git+https://github.com/markup-carve/carve…` | `@ git+https://github.com/markup-carve/carve-py@8207e1b02b602343d74399c9336e1a46bc1411b4` | 🟦 range | a range floats to whatever the registry serves |
| `pdf-to-carve` | `carve-py` | `@ git+https://github.com/markup-carve/carve…` | `@ git+https://github.com/markup-carve/carve-py@8444f42cb4c2a73517be9781144f57d8fff5960d` | 🟦 range (pending pdf-to-carve#63) | a range floats to whatever the registry serves |
| `reveal-carve` | `carve-js` | `>=0.2.0-0` | `>=0.2.0-0` | 🟦 range | a range floats to whatever the registry serves |
| `reveal-carve` | `carve-js` | `^0.2` | `^0.2` | 🟦 range (pending reveal-carve#71) | a range floats to whatever the registry serves |
| `rouge-carve` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `shopware-carve` | `carve-php` | `dev-main#16069d2b7542f95483946bfe14ccdf2e45…` | `dev-main#16069d2b7542f95483946bfe14ccdf2e45ee85d6 || 9999999-dev` | 🟦 range | a range floats to whatever the registry serves |
| `shopware-carve` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/engine-drift.yml, not in any manifest |
| `shopware-carve` | `carve-php` | `dev-next2#0f547121adf666fda67828ab37a6d9e2f…` | `dev-next2#0f547121adf666fda67828ab37a6d9e2fd70d418` | 🟦 range (pending shopware-carve#122) | a range floats to whatever the registry serves |
| `sublime-carve-lsp` | `carve-js` | `-` | - | 🔗 undeclared | named in .github/workflows/engine-drift.yml, not in any manifest |
| `symfony-carve` | `carve-php` | `dev-main#16069d2b7542f95483946bfe14ccdf2e45…` | `dev-main#16069d2b7542f95483946bfe14ccdf2e45ee85d6` | 🟦 range | a range floats to whatever the registry serves |
| `symfony-carve` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/engine-drift.yml, not in any manifest |
| `symfony-carve-demo` | `carve-php` | `dev-main#eef7a32857f5308b73c9ff724feae9969a…` | `dev-main#eef7a32857f5308b73c9ff724feae9969a18f746` | 🟦 range | a range floats to whatever the registry serves |
| `symfony-carve-demo` | `symfony-carve` | `dev-main` | `dev-main` | 🟦 range | a range floats to whatever the registry serves |
| `tempest-carve` | `carve-php` | `dev-main#16069d2b7542f95483946bfe14ccdf2e45…` | `dev-main#16069d2b7542f95483946bfe14ccdf2e45ee85d6` | 🟦 range | a range floats to whatever the registry serves |
| `tempest-carve-demo` | `carve-php` | `dev-main#eef7a32857f5308b73c9ff724feae9969a…` | `dev-main#eef7a32857f5308b73c9ff724feae9969a18f746` | 🟦 range | a range floats to whatever the registry serves |
| `wp-carve` | `carve-php` | `dev-main#16069d2b7542f95483946bfe14ccdf2e45…` | `dev-main#16069d2b7542f95483946bfe14ccdf2e45ee85d6` | 🟦 range | a range floats to whatever the registry serves |
| `wp-carve` | `carve-php-media-embed` | `dev-main#b4b9ac1d2343e32391f9616edc09e3e74f…` | `dev-main#b4b9ac1d2343e32391f9616edc09e3e74f22928f` | 🟦 range | a range floats to whatever the registry serves |
| `wp-carve` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `zensical-carve` | `carve-py` | `@ git+https://github.com/markup-carve/carve…` | `@ git+https://github.com/markup-carve/carve-py@4ed69884a23ab673d6dfaa736e170c3fa1520c06` | 🟦 range | a range floats to whatever the registry serves |
| `zensical-carve` | `pygments-carve` | `>=0.1.3,<0.2.0` | `>=0.1.3,<0.2.0` | 🟦 range | a range floats to whatever the registry serves |
| `zensical-carve` | `carve-py` | `>=0.2.0,<0.3.0` | `>=0.2.0,<0.3.0` | 🟦 range (pending zensical-carve#65) | a range floats to whatever the registry serves |
| `zensical-carve` | `carve-py` | `@ git+https://github.com/markup-carve/carve…` | `@ git+https://github.com/markup-carve/carve-py@8444f42cb4c2a73517be9781144f57d8fff5960d` | 🟦 range (pending zensical-carve#60) | a range floats to whatever the registry serves |
| `zensical-carve` | `pygments-carve` | `>=0.2,<0.3` | `>=0.2,<0.3` | 🟦 range (pending zensical-carve#60) | a range floats to whatever the registry serves |
| `carve-press` | `carve-grammars` | `0.1.24` | `0.1.24` | ✅ released | pinned at the latest release |
| `homebrew-carve` | `carve-rs` | `carve-rs@0.1.15` | `0.1.15` | ✅ released | pinned to a tag |
| `homebrew-carve` | `carve-js` | `0.1.17` | `0.1.17` | ✅ released | pinned at the latest release |
| `pandoc-carve` | `carve` | `https://github.com/markup-carve/carve` | `0.1.14` | ✅ released | the tag itself |

## No org dependency DECLARED

These declare nothing in a manifest. Several still depend on the org - a vendored grammar, an embedded wasm build, a copied query file - and that kind of dependency is invisible here by construction. Absence from the table above is not independence.

`.github`, `awesome-carve`, `carve-php`, `tree-sitter-carve`, `vim-carve`, `sublime-carve`, `carve-sile`, `pandoc-format-fidelity`, `zensical-carve-demo`, `tempest-highlight-carve`

