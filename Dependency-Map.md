# Dependency Map

Every dependency one `markup-carve` repo declares on another, read from the manifests rather than from prose, with what the pin actually resolves to.

**Generated - do not edit by hand.** `node tools/dependency-map.mjs` in the `carve` repo. The narrative half of the ecosystem lives on [Home](Home), which is hand-written on purpose; this page is only the part a machine can re-derive.

Read 62 repositories, 97 edges, from each repository's default branch.

## Release order

The graphs further down show every edge, which is what makes them complete and what makes them hard to read as an ORDER. This is the same data layered: a repo may be released once everything it depends on has been.

Within a stage there is no order - those repos do not depend on each other, so they go in parallel or not at all. Across stages the order binds: releasing against an unreleased dependency ships a build no release names. The trailing count is commits past that repo's own latest tag, so it says a release is possible, not that one is warranted - the CHANGELOG says that.

```text
STAGE 0  the spec - everything downstream verifies against it
  carve                    0.1.6

STAGE 1  everything that pins only the spec
  carve-js                 0.1.6      +119
  carve-php                0.1.8      +8
  carve-rs                 0.1.5      +114  ~ carve-grammars

STAGE 2
  from carve-js
    ├── astro-carve              0.1.0      +4
    ├── carve-components         0.1.0      +3
    ├── carve-css                0.1.1      +2
    ├── carve-grammars           v0.1.8     +54
    ├── carve-latex              UNRELEASED
    ├── carve-lsp                v0.1.6     +31
    ├── carve-mcp                0.1.4      +13
    ├── carve-okf                UNRELEASED
    ├── carve-skill              0.1.1      +10
    ├── docusaurus-carve         0.1.0      +6
    ├── eleventy-carve           0.1.0      +4
    ├── pandoc-carve             0.1.4      +10
    ├── tree-sitter-carve        0.1.5      +23
    ├── vite-plugin-carve        0.1.0      +5
    └── webpack-loader-carve     0.1.0      +5
  from carve-rs
    ├── carve-py                 v0.1.3     +2  ~ carve
    ├── carve-rb                 v0.1.3     +13  ~ carve
    ├── carve-wasm               v0.1.3     +25  ~ carve, carve-rb
    └── echo-carve               UNRELEASED
  from carve-php
    ├── carve-php-chat           0.1.0
    ├── carve-php-media-embed    0.1.3
    ├── shopware-carve           0.1.3      +2  ~ carve
    ├── symfony-carve            0.1.4      +1  ~ carve
    └── tempest-carve            UNRELEASED

STAGE 3
  carve-hexapdf            v0.1.1     +4  <- carve-rb
  carve-press              v0.1.2     +3  <- carve-grammars, carve-js  ~ carve
  carve-wysiwyg            UNRELEASED  <- carve-grammars, carve-js
  emacs-carve              0.1.3      +4  <- carve-grammars
  highlightjs-carve        0.1.0      +4  <- carve-grammars
  intellij-carve           0.1.8      +23  <- carve, carve-css, carve-js, carve-lsp
  jekyll-carve             v0.1.1     +5  <- carve-rb
  laravel-carve            0.1.5      +5  <- carve-grammars, carve-php  ~ carve
  mkdocs-carve             0.1.0      +4  <- carve-py
  obsidian-carve           0.1.0      +11  <- carve-grammars, carve-js
  pdf-to-carve             v0.1.4     +6  <- carve-py
  pygments-carve           UNRELEASED  <- carve, carve-grammars
  sublime-carve-lsp        0.1.1      +1  <- carve-lsp  ~ carve-js
  vscode-carve             v0.1.6     +32  <- carve, carve-js, carve-lsp  ~ carve-grammars
  wp-carve                 0.1.5      +8  <- carve-grammars, carve-js, carve-php, carve-php-media-embed  ~ carve
  zed-carve                v0.1.2     +4  <- tree-sitter-carve
  zensical-carve           0.1.0      +5  <- carve-py

NOTHING DECLARED, BUT CI NAMES ONE  coupling rather than containment
  carve-go                 v0.1.2     +3  ~ carve, carve-rs
  carve-pdf                UNRELEASED  ~ carve-js, carve-php
  helix-carve              0.1.3      +1  ~ tree-sitter-carve
  hugo-carve               v0.1.0     +4  ~ carve, carve-go, carve-rs
  rouge-carve              0.1.0      +6  ~ carve

NOTHING FOUND EITHER WAY  release whenever, in any order
  carve-sile               UNRELEASED
  homebrew-carve           0.1.0      +1
  sublime-carve            0.1.5      +6
  vim-carve                0.1.3      +6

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
| 🔴 not a release | A commit that was never tagged. The build ships something no release names. |
| ⬚ local | A path dependency. Pins nothing, and is fine inside one checkout. |
| 🔗 undeclared | No manifest declares it; the repo's own CI checks the target out. Coupling rather than containment, and it pins nothing by construction. |

🔴 not a release 35 · 🟠 unpinned 2 · 🟡 older release 8 · 🔗 undeclared 25 · 🟦 range 25 · ✅ released 2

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
  carve_js -->|"a87f6c53"| carve
  carve_grammars -->|"9b3a0939"| carve
  carve_rs -->|"?"| carve
  carve_php -->|"?"| carve
  carve_rb -->|"?"| carve
  carve -->|"e1223692"| carve_js
  carve -->|"e1223692"| carve_php
  carve -->|"e1223692"| carve_rs
  carve_grammars -->|"?"| carve_rs
  carve_rs -->|"1f8b1baa"| carve_wasm
  carve_rb -->|"?"| carve_wasm
  carve -->|"?"| carve_wasm
  carve -->|"9c845248"| carve_lsp
  carve_js -->|"^0.1.5"| carve_lsp
  carve -->|"7bd6577e"| carve_grammars
  carve_js -->|"^0.1.6"| carve_grammars
  carve_js -->|"^0.1.4"| carve_components
  carve_rs -->|"cc41c8ac"| carve_py
  carve -->|"?"| carve_py
  carve_rs -->|"?"| carve_go
  carve -->|"?"| carve_go
  carve_rs -->|"69d7bbcf"| carve_rb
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
  class carve_wasm bad
  class carve_lsp bad
  class carve_grammars bad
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
    carve_js__vite_plugin_carve["vite-plugin-carve"]
    carve_js__vscode_carve["vscode-carve"]
    carve_js__wp_carve["wp-carve"]
    carve_js__intellij_carve["intellij-carve"]
    carve_js__carve_wysiwyg["carve-wysiwyg"]
    carve_js__eleventy_carve["eleventy-carve"]
    carve_js__astro_carve["astro-carve"]
    carve_js__carve_bench["carve-bench"]
    carve_js__carve_pdf["carve-pdf"]
    carve_js__carve_skill["carve-skill"]
    carve_js__pandoc_carve["pandoc-carve"]
    carve_js__sublime_carve_lsp["sublime-carve-lsp"]
    carve_js__carve_press["carve-press"]
    carve_js__carve_press["carve-press"]
    carve_js__webpack_loader_carve["webpack-loader-carve"]
    carve_js__docusaurus_carve["docusaurus-carve"]
    carve_js__obsidian_carve["obsidian-carve"]
    carve_js__carve_css["carve-css"]
    carve_js__carve_mcp["carve-mcp"]
    carve_js__carve_latex["carve-latex"]
    carve_js__carve_okf["carve-okf"]
  end
  carve_js -->|"9e5319f2"| carve_js__tree_sitter_carve
  carve_js -->|"13b94895"| carve_js__vite_plugin_carve
  carve_js -->|"6ca06f8d"| carve_js__vscode_carve
  carve_js -->|"^0.1.6"| carve_js__wp_carve
  carve_js -->|"379474fb"| carve_js__intellij_carve
  carve_js -->|"8392a032"| carve_js__carve_wysiwyg
  carve_js -->|"13b94895"| carve_js__eleventy_carve
  carve_js -->|"13b94895"| carve_js__astro_carve
  carve_js -->|"0.1.4"| carve_js__carve_bench
  carve_js -->|"?"| carve_js__carve_pdf
  carve_js -->|"0.1.6"| carve_js__carve_skill
  carve_js -->|"^0.1.6"| carve_js__pandoc_carve
  carve_js -->|"?"| carve_js__sublime_carve_lsp
  carve_js -->|"e6b5b5be"| carve_js__carve_press
  carve_js -->|"=0.1.7 0.2.0"| carve_js__carve_press
  carve_js -->|"13b94895"| carve_js__webpack_loader_carve
  carve_js -->|"13b94895"| carve_js__docusaurus_carve
  carve_js -->|"7616a9ef"| carve_js__obsidian_carve
  carve_js -->|"^0.1.4"| carve_js__carve_css
  carve_js -->|"260158b4"| carve_js__carve_mcp
  carve_js -->|"260158b4"| carve_js__carve_latex
  carve_js -->|"^0.1.6"| carve_js__carve_okf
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
    carve__carve_skill["carve-skill"]
    carve__pandoc_carve["pandoc-carve"]
    carve__carve_press["carve-press"]
    carve__pygments_carve["pygments-carve"]
    carve__rouge_carve["rouge-carve"]
  end
  carve -->|"d5532136"| carve__tree_sitter_carve
  carve -->|"d5532136"| carve__vscode_carve
  carve -->|"?"| carve__wp_carve
  carve -->|"7bd6577e"| carve__intellij_carve
  carve -->|"?"| carve__symfony_carve
  carve -->|"?"| carve__hugo_carve
  carve -->|"?"| carve__shopware_carve
  carve -->|"?"| carve__laravel_carve
  carve -->|"e92319ce"| carve__carve_skill
  carve -->|"2dc81f83"| carve__pandoc_carve
  carve -->|"?"| carve__carve_press
  carve -->|"9c845248"| carve__pygments_carve
  carve -->|"?"| carve__rouge_carve
  subgraph fan_carve_php["uses carve-php"]
    carve_php(["carve-php"])
    carve_php__wp_carve["wp-carve"]
    carve_php__symfony_carve["symfony-carve"]
    carve_php__shopware_carve["shopware-carve"]
    carve_php__carve_bench["carve-bench"]
    carve_php__carve_php_media_embed["carve-php-media-embed"]
    carve_php__laravel_carve["laravel-carve"]
    carve_php__carve_pdf["carve-pdf"]
    carve_php__carve_php_chat["carve-php-chat"]
    carve_php__tempest_carve["tempest-carve"]
    carve_php__tempest_carve_demo["tempest-carve-demo"]
  end
  carve_php -->|"dev-main as 0.1…"| carve_php__wp_carve
  carve_php -->|"^0.1.5"| carve_php__symfony_carve
  carve_php -->|"^0.1.5"| carve_php__shopware_carve
  carve_php -->|"0.1.5"| carve_php__carve_bench
  carve_php -->|"^0.1.5"| carve_php__carve_php_media_embed
  carve_php -->|"^0.1.5"| carve_php__laravel_carve
  carve_php -->|"?"| carve_php__carve_pdf
  carve_php -->|"^0.1.2"| carve_php__carve_php_chat
  carve_php -->|"dev-main as 0.1…"| carve_php__tempest_carve
  carve_php -->|"dev-main as 0.1…"| carve_php__tempest_carve_demo
  subgraph fan_carve_grammars["uses carve-grammars"]
    carve_grammars(["carve-grammars"])
    carve_grammars__vscode_carve["vscode-carve"]
    carve_grammars__wp_carve["wp-carve"]
    carve_grammars__carve_wysiwyg["carve-wysiwyg"]
    carve_grammars__laravel_carve["laravel-carve"]
    carve_grammars__carve_press["carve-press"]
    carve_grammars__obsidian_carve["obsidian-carve"]
    carve_grammars__highlightjs_carve["highlightjs-carve"]
    carve_grammars__pygments_carve["pygments-carve"]
    carve_grammars__emacs_carve["emacs-carve"]
  end
  carve_grammars -->|"?"| carve_grammars__vscode_carve
  carve_grammars -->|"^0.1.8"| carve_grammars__wp_carve
  carve_grammars -->|"95d8ad00"| carve_grammars__carve_wysiwyg
  carve_grammars -->|"github:markup-c…"| carve_grammars__laravel_carve
  carve_grammars -->|"0.1.7"| carve_grammars__carve_press
  carve_grammars -->|"2566a6b5"| carve_grammars__obsidian_carve
  carve_grammars -->|"^0.1.5"| carve_grammars__highlightjs_carve
  carve_grammars -->|"848d9e42"| carve_grammars__pygments_carve
  carve_grammars -->|"?"| carve_grammars__emacs_carve
  subgraph fan_carve_rs["uses carve-rs"]
    carve_rs(["carve-rs"])
    carve_rs__hugo_carve["hugo-carve"]
    carve_rs__carve_bench["carve-bench"]
    carve_rs__carve_mcp["carve-mcp"]
    carve_rs__echo_carve["echo-carve"]
  end
  carve_rs -->|"?"| carve_rs__hugo_carve
  carve_rs -->|"0.1.3"| carve_rs__carve_bench
  carve_rs -->|"1f8b1baa"| carve_rs__carve_mcp
  carve_rs -->|"fd79f056"| carve_rs__echo_carve
  subgraph fan_carve_lsp["uses carve-lsp"]
    carve_lsp(["carve-lsp"])
    carve_lsp__vscode_carve["vscode-carve"]
    carve_lsp__intellij_carve["intellij-carve"]
    carve_lsp__sublime_carve_lsp["sublime-carve-lsp"]
  end
  carve_lsp -->|"0.1.4"| carve_lsp__vscode_carve
  carve_lsp -->|"305ebbd8"| carve_lsp__intellij_carve
  carve_lsp -->|"0.1.2"| carve_lsp__sublime_carve_lsp
  subgraph fan_carve_py["uses carve-py"]
    carve_py(["carve-py"])
    carve_py__mkdocs_carve["mkdocs-carve"]
    carve_py__pdf_to_carve["pdf-to-carve"]
    carve_py__zensical_carve["zensical-carve"]
  end
  carve_py -->|"=0.1.1,0.2.0"| carve_py__mkdocs_carve
  carve_py -->|"0.1.2"| carve_py__pdf_to_carve
  carve_py -->|"=0.1.1,0.2.0"| carve_py__zensical_carve
  subgraph fan_tree_sitter_carve["uses tree-sitter-carve"]
    tree_sitter_carve(["tree-sitter-carve"])
    tree_sitter_carve__zed_carve["zed-carve"]
    tree_sitter_carve__helix_carve["helix-carve"]
  end
  tree_sitter_carve -->|"https://github.…"| tree_sitter_carve__zed_carve
  tree_sitter_carve -->|"?"| tree_sitter_carve__helix_carve
  subgraph fan_carve_rb["uses carve-rb"]
    carve_rb(["carve-rb"])
    carve_rb__jekyll_carve["jekyll-carve"]
    carve_rb__carve_hexapdf["carve-hexapdf"]
  end
  carve_rb -->|"= 0.1.1"| carve_rb__jekyll_carve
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
  carve_php_media_embed -->|"^0.1.3"| carve_php_media_embed__wp_carve
  subgraph fan_carve_css["uses carve-css"]
    carve_css(["carve-css"])
    carve_css__intellij_carve["intellij-carve"]
  end
  carve_css -->|"65e9ad2"| carve_css__intellij_carve
  subgraph fan_symfony_carve["uses symfony-carve"]
    symfony_carve(["symfony-carve"])
    symfony_carve__symfony_carve_demo["symfony-carve-demo"]
  end
  symfony_carve -->|"^0.1.4"| symfony_carve__symfony_carve_demo
  subgraph fan_carve_go["uses carve-go"]
    carve_go(["carve-go"])
    carve_go__hugo_carve["hugo-carve"]
  end
  carve_go -->|"?"| carve_go__hugo_carve
  subgraph fan_laravel_carve["uses laravel-carve"]
    laravel_carve(["laravel-carve"])
    laravel_carve__laravel_carve_demo["laravel-carve-demo"]
  end
  laravel_carve -->|"^0.1.5"| laravel_carve__laravel_carve_demo
  classDef ok fill:#d7f5dd,stroke:#2a7d4f,color:#0b3d22
  classDef old fill:#fdf3c8,stroke:#a07c17,color:#4a3a06
  classDef range fill:#e6eefc,stroke:#3b6ea5,color:#12304f
  classDef loose fill:#fde6cf,stroke:#a35d17,color:#4a2906
  classDef bad fill:#fbdcdc,stroke:#a72020,color:#4a0d0d
  class carve_js__tree_sitter_carve bad
  class carve_js__vite_plugin_carve bad
  class carve_js__vscode_carve bad
  class carve_js__wp_carve range
  class carve_js__intellij_carve ok
  class carve_js__carve_wysiwyg bad
  class carve_js__eleventy_carve bad
  class carve_js__astro_carve bad
  class carve_js__carve_bench old
  class carve_js__carve_pdf undefined
  class carve_js__carve_skill ok
  class carve_js__pandoc_carve range
  class carve_js__sublime_carve_lsp undefined
  class carve_js__carve_press bad
  class carve_js__webpack_loader_carve bad
  class carve_js__docusaurus_carve bad
  class carve_js__obsidian_carve bad
  class carve_js__carve_css range
  class carve_js__carve_mcp bad
  class carve_js__carve_latex bad
  class carve_js__carve_okf range
  class carve__tree_sitter_carve bad
  class carve__vscode_carve bad
  class carve__wp_carve undefined
  class carve__intellij_carve bad
  class carve__symfony_carve undefined
  class carve__hugo_carve undefined
  class carve__shopware_carve undefined
  class carve__laravel_carve undefined
  class carve__carve_skill bad
  class carve__pandoc_carve bad
  class carve__carve_press undefined
  class carve__pygments_carve bad
  class carve__rouge_carve undefined
  class carve_php__wp_carve range
  class carve_php__symfony_carve range
  class carve_php__shopware_carve range
  class carve_php__carve_bench old
  class carve_php__carve_php_media_embed range
  class carve_php__laravel_carve range
  class carve_php__carve_pdf undefined
  class carve_php__carve_php_chat range
  class carve_php__tempest_carve range
  class carve_php__tempest_carve_demo range
  class carve_grammars__vscode_carve undefined
  class carve_grammars__wp_carve range
  class carve_grammars__carve_wysiwyg bad
  class carve_grammars__laravel_carve loose
  class carve_grammars__carve_press old
  class carve_grammars__obsidian_carve bad
  class carve_grammars__highlightjs_carve range
  class carve_grammars__pygments_carve bad
  class carve_grammars__emacs_carve undefined
  class carve_rs__hugo_carve undefined
  class carve_rs__carve_bench old
  class carve_rs__carve_mcp bad
  class carve_rs__echo_carve bad
  class carve_lsp__vscode_carve old
  class carve_lsp__intellij_carve old
  class carve_lsp__sublime_carve_lsp old
  class carve_py__mkdocs_carve range
  class carve_py__pdf_to_carve old
  class carve_py__zensical_carve range
  class tree_sitter_carve__zed_carve loose
  class tree_sitter_carve__helix_carve undefined
  class carve_rb__jekyll_carve range
  class carve_rb__carve_hexapdf range
  class vite_plugin_carve__carve bad
  class carve_php_media_embed__wp_carve range
  class carve_css__intellij_carve bad
  class symfony_carve__symfony_carve_demo range
  class carve_go__hugo_carve undefined
  class laravel_carve__laravel_carve_demo range
```

## Every edge, worst first

| Consumer | Depends on | Declared | Resolves to | Verdict | Note |
|---|---|---|---|---|---|
| `astro-carve` | `carve-js` | `github:markup-carve/carve-js#13b948959fe049…` | `13b94895` | 🔴 not a release | 50 past 0.1.6, 69 behind main |
| `carve` | `carve-js` | `github:markup-carve/carve-js#a87f6c5369a8ae…` | `a87f6c53` | 🔴 not a release | 118 past 0.1.6, 1 behind main |
| `carve` | `carve-grammars` | `github:markup-carve/carve-grammars#9b3a0939…` | `9b3a0939` | 🔴 not a release | 9 past v0.1.8, 45 behind main |
| `carve` | `vite-plugin-carve` | `git+https://github.com/markup-carve/vite-pl…` | `0b355241` | 🔴 not a release | 3 BEHIND 0.1.0, 8 behind main |
| `carve-grammars` | `carve` | `https://github.com/markup-carve/carve` | `7bd6577e` | 🔴 not a release | 10 BEHIND 0.1.6, 10 behind main |
| `carve-js` | `carve` | `https://github.com/markup-carve/carve.git` | `e1223692` | 🔴 not a release | 1 BEHIND 0.1.6, 1 behind main |
| `carve-latex` | `carve-js` | `github:markup-carve/carve-js#260158b4c92b61…` | `260158b4` | 🔴 not a release | 57 past 0.1.6, 62 behind main |
| `carve-lsp` | `carve` | `https://github.com/markup-carve/carve.git` | `9c845248` | 🔴 not a release | 36 BEHIND 0.1.6, 36 behind main |
| `carve-mcp` | `carve-js` | `git+https://github.com/markup-carve/carve-j…` | `260158b4` | 🔴 not a release | 57 past 0.1.6, 62 behind main |
| `carve-mcp` | `carve-rs` | `https://github.com/markup-carve/carve-rs#1f…` | `1f8b1baa` | 🔴 not a release | 49 past 0.1.5, 65 behind main |
| `carve-php` | `carve` | `https://github.com/markup-carve/carve.git` | `e1223692` | 🔴 not a release | 1 BEHIND 0.1.6, 1 behind main |
| `carve-press` | `carve-js` | `github:markup-carve/carve-js#e6b5b5be24fef6…` | `e6b5b5be` | 🔴 not a release | 61 past 0.1.6, 58 behind main |
| `carve-py` | `carve-rs` | `https://github.com/markup-carve/carve-rs#cc…` | `cc41c8ac` | 🔴 not a release | 50 past 0.1.5, 64 behind main |
| `carve-rb` | `carve-rs` | `https://github.com/markup-carve/carve-rs#69…` | `69d7bbcf` | 🔴 not a release | 99 past 0.1.5, 15 behind main |
| `carve-rs` | `carve` | `https://github.com/markup-carve/carve.git` | `e1223692` | 🔴 not a release | 1 BEHIND 0.1.6, 1 behind main |
| `carve-skill` | `carve` | `https://github.com/markup-carve/carve.git` | `e92319ce` | 🔴 not a release | 35 BEHIND 0.1.6, 35 behind main |
| `carve-wasm` | `carve-rs` | `https://github.com/markup-carve/carve-rs#1f…` | `1f8b1baa` | 🔴 not a release | 49 past 0.1.5, 65 behind main |
| `carve-wysiwyg` | `carve-js` | `github:markup-carve/carve-js#8392a0324b6db4…` | `8392a032` | 🔴 not a release | 7 past 0.1.6, 112 behind main |
| `carve-wysiwyg` | `carve-grammars` | `github:markup-carve/carve-grammars#95d8ad00…` | `95d8ad00` | 🔴 not a release | 20 past v0.1.8, 34 behind main |
| `docusaurus-carve` | `carve-js` | `github:markup-carve/carve-js#13b948959fe049…` | `13b94895` | 🔴 not a release | 50 past 0.1.6, 69 behind main |
| `echo-carve` | `carve-rs` | `https://github.com/markup-carve/carve-rs.gi…` | `fd79f056` | 🔴 not a release | 51 past 0.1.5, 63 behind main |
| `eleventy-carve` | `carve-js` | `github:markup-carve/carve-js#13b948959fe049…` | `13b94895` | 🔴 not a release | 50 past 0.1.6, 69 behind main |
| `intellij-carve` | `carve` | `https://github.com/markup-carve/carve` | `7bd6577e` | 🔴 not a release | 10 BEHIND 0.1.6, 10 behind main |
| `intellij-carve` | `carve-css` | `carve-css@65e9ad2` | `65e9ad2` | 🔴 not a release | vendored in src/main/resources/css/recipes.css, 0 past 0.1.1, 5 behind main |
| `obsidian-carve` | `carve-js` | `github:markup-carve/carve-js#7616a9ef3e4a86…` | `7616a9ef` | 🔴 not a release | 27 past 0.1.6, 92 behind main |
| `obsidian-carve` | `carve-grammars` | `github:markup-carve/carve-grammars#2566a6b5` | `2566a6b5` | 🔴 not a release | 28 past v0.1.8, 26 behind main |
| `pandoc-carve` | `carve` | `https://github.com/markup-carve/carve` | `2dc81f83` | 🔴 not a release | 40 BEHIND 0.1.6, 40 behind main |
| `pygments-carve` | `carve` | `https://github.com/markup-carve/carve.git` | `9c845248` | 🔴 not a release | 36 BEHIND 0.1.6, 36 behind main |
| `pygments-carve` | `carve-grammars` | `https://github.com/markup-carve/carve-gramm…` | `848d9e42` | 🔴 not a release | 47 BEHIND v0.1.8, 101 behind main |
| `tree-sitter-carve` | `carve` | `https://github.com/markup-carve/carve` | `d5532136` | 🔴 not a release | 4 BEHIND 0.1.6, 4 behind main |
| `tree-sitter-carve` | `carve-js` | `github:markup-carve/carve-js#9e5319f24345a5…` | `9e5319f2` | 🔴 not a release | 4 BEHIND 0.1.6, 123 behind main |
| `vite-plugin-carve` | `carve-js` | `github:markup-carve/carve-js#13b948959fe049…` | `13b94895` | 🔴 not a release | 50 past 0.1.6, 69 behind main |
| `vscode-carve` | `carve` | `https://github.com/markup-carve/carve` | `d5532136` | 🔴 not a release | 4 BEHIND 0.1.6, 4 behind main |
| `vscode-carve` | `carve-js` | `github:markup-carve/carve-js#6ca06f8d7b4e0a…` | `6ca06f8d` | 🔴 not a release | 106 past 0.1.6, 13 behind main |
| `webpack-loader-carve` | `carve-js` | `github:markup-carve/carve-js#13b948959fe049…` | `13b94895` | 🔴 not a release | 50 past 0.1.6, 69 behind main |
| `laravel-carve` | `carve-grammars` | `github:markup-carve/carve-grammars` | - | 🟠 unpinned | no ref: tracks the default branch |
| `zed-carve` | `tree-sitter-carve` | `https://github.com/markup-carve/tree-sitter…` | - | 🟠 unpinned | no ref: tracks the default branch |
| `carve-bench` | `carve-js` | `0.1.4` | `0.1.4` | 🟡 older release | latest release is 0.1.6 |
| `carve-bench` | `carve-php` | `0.1.5` | `0.1.5` | 🟡 older release | latest release is 0.1.8 |
| `carve-bench` | `carve-rs` | `=0.1.3` | `0.1.3` | 🟡 older release | latest release is 0.1.5 |
| `carve-press` | `carve-grammars` | `0.1.7` | `0.1.7` | 🟡 older release | latest release is v0.1.8 |
| `intellij-carve` | `carve-lsp` | `carve-lsp@305ebbd87d332e6e14d1cbbaf28f177ca…` | `305ebbd8` | 🟡 older release | vendored in src/main/resources/lsp/server.js, 0 past v0.1.6, 49 behind main |
| `pdf-to-carve` | `carve-py` | `==0.1.2` | `0.1.2` | 🟡 older release | latest release is v0.1.3 |
| `sublime-carve-lsp` | `carve-lsp` | `0.1.2` | `0.1.2` | 🟡 older release | latest release is v0.1.6 |
| `vscode-carve` | `carve-lsp` | `0.1.4` | `0.1.4` | 🟡 older release | latest release is v0.1.6 |
| `carve` | `carve-rs` | `-` | - | 🔗 undeclared | named in .github/workflows/ast-conformance.yml, not in any manifest |
| `carve` | `carve-php` | `-` | - | 🔗 undeclared | named in .github/workflows/ast-conformance.yml, not in any manifest |
| `carve` | `carve-rb` | `-` | - | 🔗 undeclared | named in .github/workflows/ast-conformance.yml, not in any manifest |
| `carve-components` | `carve-js` | `^0.1.4` | `^0.1.4` | 🟦 range | a range floats to whatever the registry serves |
| `carve-css` | `carve-js` | `^0.1.4` | `^0.1.4` | 🟦 range | a range floats to whatever the registry serves |
| `carve-go` | `carve-rs` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `carve-go` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `carve-grammars` | `carve-js` | `^0.1.6` | `^0.1.6` | 🟦 range | a range floats to whatever the registry serves |
| `carve-hexapdf` | `carve-rb` | `>= 0.1.1` | `>= 0.1.1` | 🟦 range | a range floats to whatever the registry serves |
| `carve-lsp` | `carve-js` | `^0.1.5` | `^0.1.5` | 🟦 range | a range floats to whatever the registry serves |
| `carve-okf` | `carve-js` | `^0.1.6` | `^0.1.6` | 🟦 range | a range floats to whatever the registry serves |
| `carve-pdf` | `carve-php` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `carve-pdf` | `carve-js` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `carve-php-chat` | `carve-php` | `^0.1.2` | `^0.1.2` | 🟦 range | a range floats to whatever the registry serves |
| `carve-php-media-embed` | `carve-php` | `^0.1.5` | `^0.1.5` | 🟦 range | a range floats to whatever the registry serves |
| `carve-press` | `carve-js` | `>=0.1.7 <0.2.0` | `>=0.1.7 <0.2.0` | 🟦 range | a range floats to whatever the registry serves |
| `carve-press` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `carve-py` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `carve-rb` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `carve-rs` | `carve-grammars` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `carve-wasm` | `carve-rb` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `carve-wasm` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `emacs-carve` | `carve-grammars` | `-` | - | 🔗 undeclared | declared by hand: tests/lib/block-battery.json is carve-grammars' block battery, copied with no provenance header and no CI check; only a code comment records where it came from |
| `helix-carve` | `tree-sitter-carve` | `-` | - | 🔗 undeclared | named in .github/workflows/grammar-drift.yml, not in any manifest |
| `highlightjs-carve` | `carve-grammars` | `^0.1.5` | `^0.1.5` | 🟦 range | a range floats to whatever the registry serves |
| `hugo-carve` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `hugo-carve` | `carve-go` | `-` | - | 🔗 undeclared | named in .github/workflows/engine-drift.yml, not in any manifest |
| `hugo-carve` | `carve-rs` | `-` | - | 🔗 undeclared | named in .github/workflows/engine-drift.yml, not in any manifest |
| `jekyll-carve` | `carve-rb` | `>= 0.1.1` | `>= 0.1.1` | 🟦 range | a range floats to whatever the registry serves |
| `laravel-carve` | `carve-php` | `^0.1.5` | `^0.1.5` | 🟦 range | a range floats to whatever the registry serves |
| `laravel-carve` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/engine-drift.yml, not in any manifest |
| `laravel-carve-demo` | `laravel-carve` | `^0.1.5` | `^0.1.5` | 🟦 range | a range floats to whatever the registry serves |
| `mkdocs-carve` | `carve-py` | `>=0.1.1,<0.2.0` | `>=0.1.1,<0.2.0` | 🟦 range | a range floats to whatever the registry serves |
| `pandoc-carve` | `carve-js` | `^0.1.6` | `^0.1.6` | 🟦 range | a range floats to whatever the registry serves |
| `rouge-carve` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `shopware-carve` | `carve-php` | `^0.1.5` | `^0.1.5` | 🟦 range | a range floats to whatever the registry serves |
| `shopware-carve` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/engine-drift.yml, not in any manifest |
| `sublime-carve-lsp` | `carve-js` | `-` | - | 🔗 undeclared | named in .github/workflows/engine-drift.yml, not in any manifest |
| `symfony-carve` | `carve-php` | `^0.1.5` | `^0.1.5` | 🟦 range | a range floats to whatever the registry serves |
| `symfony-carve` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/engine-drift.yml, not in any manifest |
| `symfony-carve-demo` | `symfony-carve` | `^0.1.4` | `^0.1.4` | 🟦 range | a range floats to whatever the registry serves |
| `tempest-carve` | `carve-php` | `dev-main as 0.1.999` | `dev-main as 0.1.999` | 🟦 range | a range floats to whatever the registry serves |
| `tempest-carve-demo` | `carve-php` | `dev-main as 0.1.999` | `dev-main as 0.1.999` | 🟦 range | a range floats to whatever the registry serves |
| `vscode-carve` | `carve-grammars` | `-` | - | 🔗 undeclared | named in .github/workflows/grammar-drift.yml, not in any manifest |
| `wp-carve` | `carve-php` | `dev-main as 0.1.x-dev` | `dev-main as 0.1.x-dev` | 🟦 range | a range floats to whatever the registry serves |
| `wp-carve` | `carve-php-media-embed` | `^0.1.3` | `^0.1.3` | 🟦 range | a range floats to whatever the registry serves |
| `wp-carve` | `carve-js` | `^0.1.6` | `^0.1.6` | 🟦 range | a range floats to whatever the registry serves |
| `wp-carve` | `carve-grammars` | `^0.1.8` | `^0.1.8` | 🟦 range | a range floats to whatever the registry serves |
| `wp-carve` | `carve` | `-` | - | 🔗 undeclared | named in .github/workflows/ci.yml, not in any manifest |
| `zensical-carve` | `carve-py` | `>=0.1.1,<0.2.0` | `>=0.1.1,<0.2.0` | 🟦 range | a range floats to whatever the registry serves |
| `carve-skill` | `carve-js` | `0.1.6` | `0.1.6` | ✅ released | pinned at the latest release |
| `intellij-carve` | `carve-js` | `carve-js@379474fbc87a9afe36620e2b71902f88d2…` | `379474fb` | ✅ released | vendored in src/main/resources/js/carve.iife.js, 0 past 0.1.6, 119 behind main |

## No org dependency DECLARED

These declare nothing in a manifest. Several still depend on the org - a vendored grammar, an embedded wasm build, a copied query file - and that kind of dependency is invisible here by construction. Absence from the table above is not independence.

`.github`, `awesome-carve`, `vim-carve`, `sublime-carve`, `carve-sile`, `pandoc-format-fidelity`, `zensical-carve-demo`, `homebrew-carve`

