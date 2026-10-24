# Dependency Map

Every dependency one `markup-carve` repo declares on another, read from the manifests rather than from prose, with what the pin actually resolves to.

**Generated - do not edit by hand.** `node tools/dependency-map.mjs` in the `carve` repo. The narrative half of the ecosystem lives on [Home](Home), which is hand-written on purpose; this page is only the part a machine can re-derive.

Read 69 repositories, 132 edges, from each repository's default branch.

## Release order

The graphs further down show every edge, which is what makes them complete and what makes them hard to read as an ORDER. This is the same data layered: a repo may be released once everything it depends on has been.

Within a stage there is no order - those repos do not depend on each other, so they go in parallel or not at all. Across stages the order binds: releasing against an unreleased dependency ships a build no release names. The trailing count is commits past that repo's own latest tag, so it says a release is possible, not that one is warranted - the CHANGELOG says that.

```text
STAGE 0  the spec - everything downstream verifies against it
  carve                    0.1.11     +31

STAGE 1  everything that pins only the spec
  carve-js                 0.1.13     +42

STAGE 2
  from carve-js
    ├── carve-compat             UNRELEASED
    ├── carve-components         0.1.3      +1
    ├── carve-css                0.1.8      +1  ~ carve
    ├── carve-latex              0.1.3      +1
    ├── carve-lsp                v0.1.14    +4
    ├── carve-okf                0.1.0      +6
    ├── vite-plugin-carve        0.1.3      +1
    └── webpack-loader-carve     0.1.3      +1

STAGE 3
  carve                    0.1.11     +31  <- carve-lsp  ~ carve-php, carve-rb, carve-rs
  sublime-carve-lsp        0.1.5      +1  <- carve-lsp  ~ carve-js

STAGE 4
  carve-conformance        UNRELEASED  <- carve, carve-js
  carve-grammars           v0.1.19    +3  <- carve, carve-js
  carve-php                0.1.14     +80  <- carve  ~ carve-grammars
  carve-proofs             UNRELEASED  <- carve, carve-js
  carve-rs                 0.1.11     +30  <- carve  ~ carve-grammars
  carve-skill              0.1.6      +2  <- carve, carve-js
  pandoc-carve             0.1.11     +1  <- carve, carve-js
  tree-sitter-carve        0.1.11     +14  <- carve, carve-js

STAGE 5
  astro-carve              0.1.3      +2  <- carve-grammars, carve-js
  cakephp-carve            0.1.2      +3  <- carve-php
  carve-mcp                0.1.10     +2  <- carve, carve-js, carve-rs
  carve-php-chat           0.1.4      +1  <- carve-php
  carve-php-media-embed    0.1.6  <- carve-php
  carve-press              v0.1.6     +4  <- carve-grammars, carve-js  ~ carve
  carve-py                 v0.1.10    +1  <- carve-rs  ~ carve, carve-rb
  carve-rb                 v0.1.11    +1  <- carve-rs  ~ carve
  carve-wasm               v0.1.9     +1  <- carve-rs  ~ carve, carve-rb
  carve-wysiwyg            UNRELEASED  <- carve-grammars, carve-js
  docling-carve            UNRELEASED  <- carve-rs
  docusaurus-carve         0.1.3      +3  <- carve-grammars, carve-js
  echo-carve               UNRELEASED  <- carve-rs
  eleventy-carve           0.1.3      +2  <- carve-grammars, carve-js
  emacs-carve              0.1.9      +2  <- carve-grammars
  highlightjs-carve        0.1.6      +1  <- carve-grammars
  homebrew-carve           0.1.4      +1  <- carve-js, carve-rs
  intellij-carve           0.1.16     +1  <- carve, carve-css, carve-grammars, carve-js, carve-lsp
  laravel-carve            0.1.9      +2  <- carve-php  ~ carve
  obsidian-carve           0.1.4      +4  <- carve-grammars, carve-js, carve-lsp
  pygments-carve           0.1.2      +5  <- carve, carve-grammars
  reveal-carve             0.1.2      +4  <- carve-grammars, carve-js
  shopware-carve           0.1.8      +16  <- carve-php  ~ carve
  symfony-carve            0.1.6  <- carve-php  ~ carve
  tempest-carve            0.1.2  <- carve-php
  vscode-carve             v0.1.13    +6  <- carve, carve-grammars, carve-js, carve-lsp
  zed-carve                v0.1.7     +1  <- tree-sitter-carve

STAGE 6
  carve-hexapdf            v0.1.4     +2  <- carve-rb
  carve-pdf                0.1.4      +3  <- carve-css, pygments-carve  ~ carve
  jekyll-carve             v0.1.4     +1  <- carve-rb
  mkdocs-carve             0.1.4      +1  <- carve-py
  pdf-to-carve             v0.1.7     +1  <- carve-py
  wp-carve                 0.1.10     +5  <- carve-grammars, carve-js, carve-php, carve-php-media-embed  ~ carve
  zensical-carve           0.1.4      +1  <- pygments-carve (zensical-carve#36 pending)  <- carve-py, pygments-carve

NOTHING DECLARED, BUT CI NAMES ONE  coupling rather than containment
  carve-go                 v0.1.8  ~ carve, carve-rs
  helix-carve              0.1.8      +2  ~ tree-sitter-carve
  hugo-carve               v0.1.5     +1  ~ carve, carve-go, carve-rs
  rouge-carve              0.1.4      +1  ~ carve

NOTHING FOUND EITHER WAY  release whenever, in any order
  carve-sile               UNRELEASED
  sublime-carve            0.1.12     +1
  tempest-highlight-carve  0.1.2      +2
  vim-carve                0.1.8

NOT A RELEASE ARTIFACT  listed so an omission cannot pass for a broken query
  .github, awesome-carve, carve-bench, laravel-carve-demo, pandoc-format-fidelity, symfony-carve-demo, tempest-carve-demo, zensical-carve-demo <- zensical-carve (zensical-carve-demo#8 pending), pygments-carve (zensical-carve-demo#8 pending)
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

🔴 not a release 26 · 🟠 unpinned 1 · 🟡 older release 2 · 🔗 undeclared 26 · 🟦 range 40 · ✅ released 37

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
  carve_lsp -->|"6c9239c2"| carve
  carve_js -->|"4f2bb27e"| carve
  carve_grammars -->|"v0.1.19"| carve
  carve_rs -->|"?"| carve
  carve_php -->|"?"| carve
  carve_rb -->|"?"| carve
  carve -->|"bdb102a1"| carve_js
  carve -->|"973c4f7a"| carve_php
  carve_grammars -->|"?"| carve_php
  carve -->|"bdb102a1"| carve_rs
  carve_grammars -->|"?"| carve_rs
  carve_rs -->|"0.1.11"| carve_wasm
  carve_rb -->|"?"| carve_wasm
  carve -->|"?"| carve_wasm
  carve -->|"52f84afb"| carve_lsp
  carve_js -->|"^0.1.13"| carve_lsp
  carve -->|"0.1.11"| carve_grammars
  carve_js -->|"^0.1.13"| carve_grammars
  carve_js -->|"^0.1.13"| carve_components
  carve_rs -->|"0.1.11"| carve_py
  carve_rb -->|"?"| carve_py
  carve -->|"?"| carve_py
  carve_rs -->|"?"| carve_go
  carve -->|"?"| carve_go
  carve_rs -->|"0.1.11"| carve_rb
  carve -->|"?"| carve_rb
  classDef ok fill:#d7f5dd,stroke:#2a7d4f,color:#0b3d22
  classDef old fill:#fdf3c8,stroke:#a07c17,color:#4a3a06
  classDef range fill:#e6eefc,stroke:#3b6ea5,color:#12304f
  classDef loose fill:#fde6cf,stroke:#a35d17,color:#4a2906
  classDef bad fill:#fbdcdc,stroke:#a72020,color:#4a0d0d
  class carve bad
  class carve_js bad
  class carve_php bad
  class carve_rs bad
  class carve_wasm undefined
  class carve_lsp bad
  class carve_grammars range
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
  end
  carve_js -->|"0.1.13"| carve_js__tree_sitter_carve
  carve_js -->|"^0.1.13"| carve_js__vite_plugin_carve
  carve_js -->|"0.1.13"| carve_js__vscode_carve
  carve_js -->|"^0.1.13"| carve_js__wp_carve
  carve_js -->|"6706ff83"| carve_js__intellij_carve
  carve_js -->|"0.1.13"| carve_js__carve_wysiwyg
  carve_js -->|"^0.1.13"| carve_js__eleventy_carve
  carve_js -->|"^0.1.13"| carve_js__astro_carve
  carve_js -->|"0.1.13"| carve_js__carve_bench
  carve_js -->|"0.1.13"| carve_js__carve_skill
  carve_js -->|"^0.1.13"| carve_js__pandoc_carve
  carve_js -->|"?"| carve_js__sublime_carve_lsp
  carve_js -->|"0.1.13"| carve_js__carve_press
  carve_js -->|"0.1.13"| carve_js__homebrew_carve
  carve_js -->|"^0.1.13"| carve_js__webpack_loader_carve
  carve_js -->|"^0.1.13"| carve_js__docusaurus_carve
  carve_js -->|"0.1.13"| carve_js__obsidian_carve
  carve_js -->|"^0.1.13"| carve_js__carve_css
  carve_js -->|"0.1.13"| carve_js__carve_mcp
  carve_js -->|"^0.1.13"| carve_js__carve_latex
  carve_js -->|"^0.1.6"| carve_js__carve_okf
  carve_js -->|"^0.1.13"| carve_js__reveal_carve
  carve_js -->|"=0.1.13 0.2.0"| carve_js__reveal_carve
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
  end
  carve -->|"bdb102a1"| carve__tree_sitter_carve
  carve -->|"c9b20716"| carve__vscode_carve
  carve -->|"?"| carve__wp_carve
  carve -->|"0.1.11"| carve__intellij_carve
  carve -->|"?"| carve__symfony_carve
  carve -->|"?"| carve__hugo_carve
  carve -->|"?"| carve__shopware_carve
  carve -->|"?"| carve__laravel_carve
  carve -->|"?"| carve__carve_pdf
  carve -->|"c9b20716"| carve__carve_skill
  carve -->|"973c4f7a"| carve__pandoc_carve
  carve -->|"?"| carve__carve_press
  carve -->|"?"| carve__carve_css
  carve -->|"0.1.11"| carve__pygments_carve
  carve -->|"?"| carve__rouge_carve
  carve -->|"a610f775"| carve__carve_mcp
  carve -->|"d20ebd94"| carve__carve_proofs
  carve -->|"d20ebd94"| carve__carve_conformance
  subgraph fan_carve_grammars["uses carve-grammars"]
    carve_grammars(["carve-grammars"])
    carve_grammars__vscode_carve["vscode-carve"]
    carve_grammars__wp_carve["wp-carve"]
    carve_grammars__intellij_carve["intellij-carve"]
    carve_grammars__carve_wysiwyg["carve-wysiwyg"]
    carve_grammars__eleventy_carve["eleventy-carve"]
    carve_grammars__astro_carve["astro-carve"]
    carve_grammars__carve_press["carve-press"]
    carve_grammars__docusaurus_carve["docusaurus-carve"]
    carve_grammars__obsidian_carve["obsidian-carve"]
    carve_grammars__highlightjs_carve["highlightjs-carve"]
    carve_grammars__pygments_carve["pygments-carve"]
    carve_grammars__reveal_carve["reveal-carve"]
    carve_grammars__emacs_carve["emacs-carve"]
  end
  carve_grammars -->|"^0.1.19"| carve_grammars__vscode_carve
  carve_grammars -->|"^0.1.19"| carve_grammars__wp_carve
  carve_grammars -->|"v0.1.19"| carve_grammars__intellij_carve
  carve_grammars -->|"v0.1.19"| carve_grammars__carve_wysiwyg
  carve_grammars -->|"^0.1.19"| carve_grammars__eleventy_carve
  carve_grammars -->|"^0.1.19"| carve_grammars__astro_carve
  carve_grammars -->|"0.1.19"| carve_grammars__carve_press
  carve_grammars -->|"^0.1.19"| carve_grammars__docusaurus_carve
  carve_grammars -->|"^0.1.19"| carve_grammars__obsidian_carve
  carve_grammars -->|"0.1.19"| carve_grammars__highlightjs_carve
  carve_grammars -->|"v0.1.19"| carve_grammars__pygments_carve
  carve_grammars -->|"^0.1.19"| carve_grammars__reveal_carve
  carve_grammars -->|"?"| carve_grammars__emacs_carve
  subgraph fan_carve_php["uses carve-php"]
    carve_php(["carve-php"])
    carve_php__wp_carve["wp-carve"]
    carve_php__symfony_carve["symfony-carve"]
    carve_php__shopware_carve["shopware-carve"]
    carve_php__carve_bench["carve-bench"]
    carve_php__carve_php_media_embed["carve-php-media-embed"]
    carve_php__laravel_carve["laravel-carve"]
    carve_php__carve_php_chat["carve-php-chat"]
    carve_php__tempest_carve["tempest-carve"]
    carve_php__tempest_carve_demo["tempest-carve-demo"]
    carve_php__cakephp_carve["cakephp-carve"]
  end
  carve_php -->|"dev-main as 0.1…"| carve_php__wp_carve
  carve_php -->|"^0.1.14"| carve_php__symfony_carve
  carve_php -->|"^0.1.14"| carve_php__shopware_carve
  carve_php -->|"0.1.14"| carve_php__carve_bench
  carve_php -->|"^0.1.14"| carve_php__carve_php_media_embed
  carve_php -->|"^0.1.14"| carve_php__laravel_carve
  carve_php -->|"^0.1.14"| carve_php__carve_php_chat
  carve_php -->|"^0.1.14"| carve_php__tempest_carve
  carve_php -->|"^0.1.14"| carve_php__tempest_carve_demo
  carve_php -->|"^0.1.14"| carve_php__cakephp_carve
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
  carve_rs -->|"0.1.11"| carve_rs__carve_bench
  carve_rs -->|"0.1.11"| carve_rs__carve_bench
  carve_rs -->|"0.1.11"| carve_rs__homebrew_carve
  carve_rs -->|"0.1.11"| carve_rs__carve_mcp
  carve_rs -->|"0.1.11"| carve_rs__echo_carve
  carve_rs -->|"0.1.11"| carve_rs__docling_carve
  subgraph fan_carve_lsp["uses carve-lsp"]
    carve_lsp(["carve-lsp"])
    carve_lsp__vscode_carve["vscode-carve"]
    carve_lsp__intellij_carve["intellij-carve"]
    carve_lsp__intellij_carve["intellij-carve"]
    carve_lsp__sublime_carve_lsp["sublime-carve-lsp"]
    carve_lsp__obsidian_carve["obsidian-carve"]
  end
  carve_lsp -->|"0.1.14"| carve_lsp__vscode_carve
  carve_lsp -->|"0.1.14"| carve_lsp__intellij_carve
  carve_lsp -->|"59f8ba42"| carve_lsp__intellij_carve
  carve_lsp -->|"0.1.14"| carve_lsp__sublime_carve_lsp
  carve_lsp -->|"^0.1.14"| carve_lsp__obsidian_carve
  subgraph fan_carve_py["uses carve-py"]
    carve_py(["carve-py"])
    carve_py__mkdocs_carve["mkdocs-carve"]
    carve_py__pdf_to_carve["pdf-to-carve"]
    carve_py__zensical_carve["zensical-carve"]
    carve_py__zensical_carve_demo["zensical-carve-demo"]
  end
  carve_py -->|"=0.1.10,0.2.0"| carve_py__mkdocs_carve
  carve_py -->|"0.1.10"| carve_py__pdf_to_carve
  carve_py -->|"=0.1.10,0.2.0"| carve_py__zensical_carve
  carve_py -->|"0.1.10"| carve_py__zensical_carve_demo
  subgraph fan_pygments_carve["uses pygments-carve"]
    pygments_carve(["pygments-carve"])
    pygments_carve__carve_pdf["carve-pdf"]
    pygments_carve__zensical_carve["zensical-carve"]
    pygments_carve__zensical_carve_demo["zensical-carve-demo"]
  end
  pygments_carve -->|"090f4b93"| pygments_carve__carve_pdf
  pygments_carve -->|"pending #36"| pygments_carve__zensical_carve
  pygments_carve -->|"pending #8"| pygments_carve__zensical_carve_demo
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
  carve_css -->|"baaca04"| carve_css__intellij_carve
  carve_css -->|"f96a5e9"| carve_css__carve_pdf
  subgraph fan_carve_rb["uses carve-rb"]
    carve_rb(["carve-rb"])
    carve_rb__jekyll_carve["jekyll-carve"]
    carve_rb__carve_hexapdf["carve-hexapdf"]
  end
  carve_rb -->|"= 0.1.11"| carve_rb__jekyll_carve
  carve_rb -->|"= 0.1.1"| carve_rb__carve_hexapdf
  subgraph fan_zensical_carve["uses zensical-carve"]
    zensical_carve(["zensical-carve"])
    zensical_carve__zensical_carve_demo["zensical-carve-demo"]
    zensical_carve__zensical_carve_demo["zensical-carve-demo"]
  end
  zensical_carve -->|"0.1.4"| zensical_carve__zensical_carve_demo
  zensical_carve -->|"pending #8"| zensical_carve__zensical_carve_demo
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
  subgraph fan_symfony_carve["uses symfony-carve"]
    symfony_carve(["symfony-carve"])
    symfony_carve__symfony_carve_demo["symfony-carve-demo"]
  end
  symfony_carve -->|"^0.1.6"| symfony_carve__symfony_carve_demo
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
  classDef ok fill:#d7f5dd,stroke:#2a7d4f,color:#0b3d22
  classDef old fill:#fdf3c8,stroke:#a07c17,color:#4a3a06
  classDef range fill:#e6eefc,stroke:#3b6ea5,color:#12304f
  classDef loose fill:#fde6cf,stroke:#a35d17,color:#4a2906
  classDef bad fill:#fbdcdc,stroke:#a72020,color:#4a0d0d
  class carve_js__tree_sitter_carve ok
  class carve_js__vite_plugin_carve range
  class carve_js__vscode_carve ok
  class carve_js__wp_carve range
  class carve_js__intellij_carve ok
  class carve_js__carve_wysiwyg ok
  class carve_js__eleventy_carve range
  class carve_js__astro_carve range
  class carve_js__carve_bench ok
  class carve_js__carve_skill ok
  class carve_js__pandoc_carve range
  class carve_js__sublime_carve_lsp undefined
  class carve_js__carve_press ok
  class carve_js__homebrew_carve ok
  class carve_js__webpack_loader_carve range
  class carve_js__docusaurus_carve range
  class carve_js__obsidian_carve ok
  class carve_js__carve_css range
  class carve_js__carve_mcp ok
  class carve_js__carve_latex range
  class carve_js__carve_okf range
  class carve_js__reveal_carve range
  class carve_js__carve_proofs bad
  class carve_js__carve_compat bad
  class carve_js__carve_conformance bad
  class carve__tree_sitter_carve bad
  class carve__vscode_carve bad
  class carve__wp_carve undefined
  class carve__intellij_carve ok
  class carve__symfony_carve undefined
  class carve__hugo_carve undefined
  class carve__shopware_carve undefined
  class carve__laravel_carve undefined
  class carve__carve_pdf undefined
  class carve__carve_skill bad
  class carve__pandoc_carve bad
  class carve__carve_press undefined
  class carve__carve_css undefined
  class carve__pygments_carve ok
  class carve__rouge_carve undefined
  class carve__carve_mcp ok
  class carve__carve_proofs bad
  class carve__carve_conformance bad
  class carve_grammars__vscode_carve range
  class carve_grammars__wp_carve range
  class carve_grammars__intellij_carve ok
  class carve_grammars__carve_wysiwyg ok
  class carve_grammars__eleventy_carve range
  class carve_grammars__astro_carve range
  class carve_grammars__carve_press ok
  class carve_grammars__docusaurus_carve range
  class carve_grammars__obsidian_carve range
  class carve_grammars__highlightjs_carve ok
  class carve_grammars__pygments_carve ok
  class carve_grammars__reveal_carve range
  class carve_grammars__emacs_carve undefined
  class carve_php__wp_carve range
  class carve_php__symfony_carve range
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
  class carve_rs__carve_mcp ok
  class carve_rs__echo_carve ok
  class carve_rs__docling_carve ok
  class carve_lsp__vscode_carve ok
  class carve_lsp__intellij_carve ok
  class carve_lsp__sublime_carve_lsp ok
  class carve_lsp__obsidian_carve range
  class carve_py__mkdocs_carve range
  class carve_py__pdf_to_carve ok
  class carve_py__zensical_carve range
  class carve_py__zensical_carve_demo ok
  class pygments_carve__carve_pdf bad
  class pygments_carve__zensical_carve range
  class pygments_carve__zensical_carve_demo old
  class tree_sitter_carve__zed_carve loose
  class tree_sitter_carve__helix_carve undefined
  class carve_css__intellij_carve bad
  class carve_css__carve_pdf bad
  class carve_rb__jekyll_carve range
  class carve_rb__carve_hexapdf range
  class zensical_carve__zensical_carve_demo old
  class vite_plugin_carve__carve bad
  class carve_php_media_embed__wp_carve range
  class symfony_carve__symfony_carve_demo range
  class carve_go__hugo_carve undefined
  class laravel_carve__laravel_carve_demo range
```

## Every edge, worst first

| Consumer | Depends on | Declared | Resolves to | Verdict | Note |
|---|---|---|---|---|---|
| `carve` | `carve-lsp` | `github:markup-carve/carve-lsp#6c9239c22b5ee…` | `6c9239c2` | 🔴 not a release | 53 BEHIND v0.1.14, 57 behind main |
| `carve` | `carve-js` | `github:markup-carve/carve-js#4f2bb27e29a0cc…` | `4f2bb27e` | 🔴 not a release | 42 past 0.1.13, 0 behind main |
| `carve` | `vite-plugin-carve` | `git+https://github.com/markup-carve/vite-pl…` | `0b355241` | 🔴 not a release | 24 BEHIND 0.1.3, 25 behind main |
| `carve-compat` | `carve-js` | `git+https://github.com/markup-carve/carve-j…` | `00fed5fe` | 🔴 not a release | 958 BEHIND 0.1.13, 1000 behind main |
| `carve-conformance` | `carve` | `https://github.com/markup-carve/carve.git` | `d20ebd94` | 🔴 not a release | 869 BEHIND 0.1.11, 900 behind main |
| `carve-conformance` | `carve-js` | `github:markup-carve/carve-js#9c9346578d3138…` | `9c934657` | 🔴 not a release | 267 BEHIND 0.1.13, 309 behind main |
| `carve-conformance` | `carve-js` | `github:markup-carve/carve-js#c5df77f658c80a…` | `c5df77f6` | 🔴 not a release | 1142 BEHIND 0.1.13, 1184 behind main |
| `carve-conformance` | `carve-js` | `github:markup-carve/carve-js#6d02fa7062dd03…` | `6d02fa70` | 🔴 not a release | 1002 BEHIND 0.1.13, 1044 behind main |
| `carve-conformance` | `carve-js` | `github:markup-carve/carve-js#8fe00fd672e1d9…` | `8fe00fd6` | 🔴 not a release | 1 past 0.1.13, 1073 behind main |
| `carve-conformance` | `carve-js` | `github:markup-carve/carve-js#5001ebb049eda7…` | `5001ebb0` | 🔴 not a release | 1026 BEHIND 0.1.13, 1068 behind main |
| `carve-js` | `carve` | `https://github.com/markup-carve/carve.git` | `bdb102a1` | 🔴 not a release | 13 past 0.1.11, 18 behind main |
| `carve-lsp` | `carve` | `https://github.com/markup-carve/carve.git` | `52f84afb` | 🔴 not a release | 28 past 0.1.11, 3 behind main |
| `carve-pdf` | `pygments-carve` | `pygments-carve@090f4b93f1c4bb6333099ad5bb1a…` | `090f4b93` | 🔴 not a release | vendored in lib/carve_lexer.py, 0 past 0.1.2, 6 behind main |
| `carve-pdf` | `carve-css` | `carve-css@f96a5e9` | `f96a5e9` | 🔴 not a release | vendored in themes/carve-css/UPSTREAM.md, 0 past 0.1.8, 4 behind main |
| `carve-php` | `carve` | `https://github.com/markup-carve/carve.git` | `973c4f7a` | 🔴 not a release | 4 past 0.1.11, 27 behind main |
| `carve-proofs` | `carve` | `https://github.com/markup-carve/carve.git` | `d20ebd94` | 🔴 not a release | 869 BEHIND 0.1.11, 900 behind main |
| `carve-proofs` | `carve-js` | `github:markup-carve/carve-js#c5df77f658c80a…` | `c5df77f6` | 🔴 not a release | 1142 BEHIND 0.1.13, 1184 behind main |
| `carve-proofs` | `carve-js` | `github:markup-carve/carve-js#6d02fa7062dd03…` | `6d02fa70` | 🔴 not a release | 1002 BEHIND 0.1.13, 1044 behind main |
| `carve-proofs` | `carve-js` | `github:markup-carve/carve-js#8fe00fd672e1d9…` | `8fe00fd6` | 🔴 not a release | 1 past 0.1.13, 1073 behind main |
| `carve-proofs` | `carve-js` | `github:markup-carve/carve-js#5001ebb049eda7…` | `5001ebb0` | 🔴 not a release | 1026 BEHIND 0.1.13, 1068 behind main |
| `carve-rs` | `carve` | `https://github.com/markup-carve/carve.git` | `bdb102a1` | 🔴 not a release | 13 past 0.1.11, 18 behind main |
| `carve-skill` | `carve` | `https://github.com/markup-carve/carve.git` | `c9b20716` | 🔴 not a release | 19 past 0.1.11, 12 behind main |
| `intellij-carve` | `carve-css` | `carve-css@baaca04` | `baaca04` | 🔴 not a release | vendored in src/main/resources/css/contrast.css, 0 past 0.1.8, 1 behind main |
| `pandoc-carve` | `carve` | `https://github.com/markup-carve/carve` | `973c4f7a` | 🔴 not a release | 4 past 0.1.11, 27 behind main |
| `tree-sitter-carve` | `carve` | `https://github.com/markup-carve/carve` | `bdb102a1` | 🔴 not a release | 13 past 0.1.11, 18 behind main |
| `vscode-carve` | `carve` | `https://github.com/markup-carve/carve` | `c9b20716` | 🔴 not a release | 19 past 0.1.11, 12 behind main |
| `zed-carve` | `tree-sitter-carve` | `https://github.com/markup-carve/tree-sitter…` | - | 🟠 unpinned | no ref: tracks the default branch |
| `zensical-carve-demo` | `zensical-carve` | `==0.1.5` | `0.1.5` | 🟡 older release (pending zensical-carve-demo#8) | latest release is 0.1.4 |
| `zensical-carve-demo` | `pygments-carve` | `==0.1.3` | `0.1.3` | 🟡 older release (pending zensical-carve-demo#8) | latest release is 0.1.2 |
| `astro-carve` | `carve-js` | `^0.1.13` | `^0.1.13` | 🟦 range | a range floats to whatever the registry serves |
| `astro-carve` | `carve-grammars` | `^0.1.19` | `^0.1.19` | 🟦 range | a range floats to whatever the registry serves |
| `cakephp-carve` | `carve-php` | `^0.1.14` | `^0.1.14` | 🟦 range | a range floats to whatever the registry serves |
| `carve` | `carve-rs` | `-` | - | 🔗 undeclared | named in .github/workflows/ast-conformance.yml, not in any manifest |
| `carve` | `carve-php` | `-` | - | 🔗 undeclared | named in .github/workflows/ast-conformance.yml, not in any manifest |
| `carve` | `carve-rb` | `-` | - | 🔗 undeclared | named in .github/workflows/ast-conformance.yml, not in any manifest |
| `carve-components` | `carve-js` | `^0.1.13` | `^0.1.13` | 🟦 range | a range floats to whatever the registry serves |
| `carve-css` | `carve-js` | `^0.1.13` | `^0.1.13` | 🟦 range | a range floats to whatever the registry serves |
| `carve-css` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `carve-go` | `carve-rs` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `carve-go` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `carve-grammars` | `carve-js` | `^0.1.13` | `^0.1.13` | 🟦 range | a range floats to whatever the registry serves |
| `carve-hexapdf` | `carve-rb` | `>= 0.1.1` | `>= 0.1.1` | 🟦 range | a range floats to whatever the registry serves |
| `carve-latex` | `carve-js` | `^0.1.13` | `^0.1.13` | 🟦 range | a range floats to whatever the registry serves |
| `carve-lsp` | `carve-js` | `^0.1.13` | `^0.1.13` | 🟦 range | a range floats to whatever the registry serves |
| `carve-okf` | `carve-js` | `^0.1.6` | `^0.1.6` | 🟦 range | a range floats to whatever the registry serves |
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
| `docusaurus-carve` | `carve-js` | `^0.1.13` | `^0.1.13` | 🟦 range | a range floats to whatever the registry serves |
| `docusaurus-carve` | `carve-grammars` | `^0.1.19` | `^0.1.19` | 🟦 range | a range floats to whatever the registry serves |
| `eleventy-carve` | `carve-js` | `^0.1.13` | `^0.1.13` | 🟦 range | a range floats to whatever the registry serves |
| `eleventy-carve` | `carve-grammars` | `^0.1.19` | `^0.1.19` | 🟦 range | a range floats to whatever the registry serves |
| `emacs-carve` | `carve-grammars` | `-` | - | 🔗 undeclared | declared by hand: tests/lib/block-battery.json is carve-grammars' block battery, copied with no provenance header and no CI check; only a code comment records where it came from |
| `helix-carve` | `tree-sitter-carve` | `-` | - | 🔗 undeclared | named in .github/workflows/grammar-drift.yml, not in any manifest |
| `hugo-carve` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `hugo-carve` | `carve-go` | `-` | - | 🔗 undeclared | named in .github/workflows/engine-drift.yml, not in any manifest |
| `hugo-carve` | `carve-rs` | `-` | - | 🔗 undeclared | named in .github/workflows/engine-drift.yml, not in any manifest |
| `jekyll-carve` | `carve-rb` | `>= 0.1.11` | `>= 0.1.11` | 🟦 range | a range floats to whatever the registry serves |
| `laravel-carve` | `carve-php` | `^0.1.14` | `^0.1.14` | 🟦 range | a range floats to whatever the registry serves |
| `laravel-carve` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/engine-drift.yml, not in any manifest |
| `laravel-carve-demo` | `laravel-carve` | `^0.1.9` | `^0.1.9` | 🟦 range | a range floats to whatever the registry serves |
| `mkdocs-carve` | `carve-py` | `>=0.1.10,<0.2.0` | `>=0.1.10,<0.2.0` | 🟦 range | a range floats to whatever the registry serves |
| `obsidian-carve` | `carve-grammars` | `^0.1.19` | `^0.1.19` | 🟦 range | a range floats to whatever the registry serves |
| `obsidian-carve` | `carve-lsp` | `^0.1.14` | `^0.1.14` | 🟦 range | a range floats to whatever the registry serves |
| `pandoc-carve` | `carve-js` | `^0.1.13` | `^0.1.13` | 🟦 range | a range floats to whatever the registry serves |
| `reveal-carve` | `carve-grammars` | `^0.1.19` | `^0.1.19` | 🟦 range | a range floats to whatever the registry serves |
| `reveal-carve` | `carve-js` | `^0.1.13` | `^0.1.13` | 🟦 range | a range floats to whatever the registry serves |
| `reveal-carve` | `carve-js` | `>=0.1.13 <0.2.0` | `>=0.1.13 <0.2.0` | 🟦 range | a range floats to whatever the registry serves |
| `rouge-carve` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `shopware-carve` | `carve-php` | `^0.1.14` | `^0.1.14` | 🟦 range | a range floats to whatever the registry serves |
| `shopware-carve` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/engine-drift.yml, not in any manifest |
| `sublime-carve-lsp` | `carve-js` | `-` | - | 🔗 undeclared | named in .github/workflows/engine-drift.yml, not in any manifest |
| `symfony-carve` | `carve-php` | `^0.1.14` | `^0.1.14` | 🟦 range | a range floats to whatever the registry serves |
| `symfony-carve` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/engine-drift.yml, not in any manifest |
| `symfony-carve-demo` | `symfony-carve` | `^0.1.6` | `^0.1.6` | 🟦 range | a range floats to whatever the registry serves |
| `tempest-carve` | `carve-php` | `^0.1.14` | `^0.1.14` | 🟦 range | a range floats to whatever the registry serves |
| `tempest-carve-demo` | `carve-php` | `^0.1.14` | `^0.1.14` | 🟦 range | a range floats to whatever the registry serves |
| `vite-plugin-carve` | `carve-js` | `^0.1.13` | `^0.1.13` | 🟦 range | a range floats to whatever the registry serves |
| `vscode-carve` | `carve-grammars` | `^0.1.19` | `^0.1.19` | 🟦 range | a range floats to whatever the registry serves |
| `webpack-loader-carve` | `carve-js` | `^0.1.13` | `^0.1.13` | 🟦 range | a range floats to whatever the registry serves |
| `wp-carve` | `carve-php` | `dev-main as 0.1.x-dev` | `dev-main as 0.1.x-dev` | 🟦 range | a range floats to whatever the registry serves |
| `wp-carve` | `carve-php-media-embed` | `^0.1.6` | `^0.1.6` | 🟦 range | a range floats to whatever the registry serves |
| `wp-carve` | `carve-js` | `^0.1.13` | `^0.1.13` | 🟦 range | a range floats to whatever the registry serves |
| `wp-carve` | `carve-grammars` | `^0.1.19` | `^0.1.19` | 🟦 range | a range floats to whatever the registry serves |
| `wp-carve` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `zensical-carve` | `carve-py` | `>=0.1.10,<0.2.0` | `>=0.1.10,<0.2.0` | 🟦 range | a range floats to whatever the registry serves |
| `zensical-carve` | `pygments-carve` | `>=0.1.3,<0.2.0` | `>=0.1.3,<0.2.0` | 🟦 range (pending zensical-carve#36) | a range floats to whatever the registry serves |
| `carve` | `carve-grammars` | `github:markup-carve/carve-grammars#7814b9f0…` | `v0.1.19` | ✅ released | the tag itself |
| `carve-bench` | `carve-rs` | `https://github.com/markup-carve/carve-rs#da…` | `0.1.11` | ✅ released | the tag itself |
| `carve-bench` | `carve-js` | `0.1.13` | `0.1.13` | ✅ released | pinned at the latest release |
| `carve-bench` | `carve-php` | `0.1.14` | `0.1.14` | ✅ released | pinned at the latest release |
| `carve-bench` | `carve-rs` | `=0.1.11` | `0.1.11` | ✅ released | pinned at the latest release |
| `carve-grammars` | `carve` | `https://github.com/markup-carve/carve` | `0.1.11` | ✅ released | the tag itself |
| `carve-mcp` | `carve-js` | `0.1.13` | `0.1.13` | ✅ released | pinned at the latest release |
| `carve-mcp` | `carve-rs` | `=0.1.11` | `0.1.11` | ✅ released | pinned at the latest release |
| `carve-mcp` | `carve` | `carve@a610f775af20e92fd08bf988416b91721fd2954c` | `a610f775` | ✅ released | vendored in src/rules.generated.ts, 0 past 0.1.11, 31 behind main |
| `carve-press` | `carve-js` | `0.1.13` | `0.1.13` | ✅ released | pinned at the latest release |
| `carve-press` | `carve-grammars` | `0.1.19` | `0.1.19` | ✅ released | pinned at the latest release |
| `carve-py` | `carve-rs` | `=0.1.11` | `0.1.11` | ✅ released | pinned at the latest release |
| `carve-rb` | `carve-rs` | `=0.1.11` | `0.1.11` | ✅ released | pinned at the latest release |
| `carve-skill` | `carve-js` | `0.1.13` | `0.1.13` | ✅ released | pinned at the latest release |
| `carve-wasm` | `carve-rs` | `=0.1.11` | `0.1.11` | ✅ released | pinned at the latest release |
| `carve-wysiwyg` | `carve-js` | `github:markup-carve/carve-js#6706ff83c405f3…` | `0.1.13` | ✅ released | the tag itself |
| `carve-wysiwyg` | `carve-grammars` | `github:markup-carve/carve-grammars#7814b9f0…` | `v0.1.19` | ✅ released | the tag itself |
| `docling-carve` | `carve-rs` | `=0.1.11` | `0.1.11` | ✅ released | pinned at the latest release |
| `echo-carve` | `carve-rs` | `https://github.com/markup-carve/carve-rs.gi…` | `0.1.11` | ✅ released | the tag itself |
| `highlightjs-carve` | `carve-grammars` | `0.1.19` | `0.1.19` | ✅ released | pinned at the latest release |
| `homebrew-carve` | `carve-rs` | `carve-rs@0.1.11` | `0.1.11` | ✅ released | pinned to a tag |
| `homebrew-carve` | `carve-js` | `0.1.13` | `0.1.13` | ✅ released | pinned at the latest release |
| `intellij-carve` | `carve` | `https://github.com/markup-carve/carve` | `0.1.11` | ✅ released | the tag itself |
| `intellij-carve` | `carve-lsp` | `0.1.14` | `0.1.14` | ✅ released | pinned at the latest release |
| `intellij-carve` | `carve-js` | `carve-js@6706ff83c405f354ef6412683eb3c26140…` | `6706ff83` | ✅ released | vendored in src/main/resources/js/carve.iife.js, 0 past 0.1.13, 42 behind main |
| `intellij-carve` | `carve-lsp` | `carve-lsp@59f8ba421dcf725f3d84298b5dbfa9e04…` | `59f8ba42` | ✅ released | vendored in src/main/resources/lsp/server.js, 0 past v0.1.14, 4 behind main |
| `intellij-carve` | `carve-grammars` | `carve-grammars@v0.1.19` | `v0.1.19` | ✅ released | vendored in src/main/resources/preview-assets/VENDOR.md, the v0.1.19 tag |
| `obsidian-carve` | `carve-js` | `0.1.13` | `0.1.13` | ✅ released | pinned at the latest release |
| `pdf-to-carve` | `carve-py` | `==0.1.10` | `0.1.10` | ✅ released | pinned at the latest release |
| `pygments-carve` | `carve` | `https://github.com/markup-carve/carve.git` | `0.1.11` | ✅ released | the tag itself |
| `pygments-carve` | `carve-grammars` | `https://github.com/markup-carve/carve-gramm…` | `v0.1.19` | ✅ released | the tag itself |
| `sublime-carve-lsp` | `carve-lsp` | `0.1.14` | `0.1.14` | ✅ released | pinned at the latest release |
| `tree-sitter-carve` | `carve-js` | `0.1.13` | `0.1.13` | ✅ released | pinned at the latest release |
| `vscode-carve` | `carve-js` | `0.1.13` | `0.1.13` | ✅ released | pinned at the latest release |
| `vscode-carve` | `carve-lsp` | `0.1.14` | `0.1.14` | ✅ released | pinned at the latest release |
| `zensical-carve-demo` | `carve-py` | `==0.1.10` | `0.1.10` | ✅ released | pinned at the latest release |
| `zensical-carve-demo` | `zensical-carve` | `==0.1.4` | `0.1.4` | ✅ released | pinned at the latest release |

## No org dependency DECLARED

These declare nothing in a manifest. Several still depend on the org - a vendored grammar, an embedded wasm build, a copied query file - and that kind of dependency is invisible here by construction. Absence from the table above is not independence.

`.github`, `awesome-carve`, `vim-carve`, `sublime-carve`, `carve-sile`, `pandoc-format-fidelity`, `tempest-highlight-carve`

