# Dependency Map

Every dependency one `markup-carve` repo declares on another, read from the manifests rather than from prose, with what the pin actually resolves to.

**Generated - do not edit by hand.** `node tools/dependency-map.mjs` in the `carve` repo. The narrative half of the ecosystem lives on [Home](Home), which is hand-written on purpose; this page is only the part a machine can re-derive.

Read 55 repositories, 61 edges, from each repository's default branch.

## What the verdicts mean

| | Meaning |
|---|---|
| ✅ released | The pin names a tag, and it is the latest release. |
| 🟡 older release | A real release, but not the newest one. Often deliberate. |
| 🟦 range | A registry range. Floats to whatever resolves at install time. |
| 🟠 unpinned | A branch name, or no ref at all. Whatever that branch says today. |
| 🔴 not a release | A commit that was never tagged. The build ships something no release names. |
| ⬚ local | A path dependency. Pins nothing, and is fine inside one checkout. |

🔴 not a release 20 · 🟠 unpinned 2 · 🟡 older release 6 · 🟦 range 24 · ✅ released 9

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
    carve_wasm["carve-wasm"]
  end
  subgraph Shared_libraries["Shared libraries"]
    carve_grammars["carve-grammars"]
    carve_lsp["carve-lsp"]
    carve_components["carve-components"]
  end
  carve_js -->|"0.1.5"| carve
  carve_grammars -->|"086d9603"| carve
  carve -->|"0.1.4"| carve_js
  carve -->|"0.1.4"| carve_php
  carve -->|"0.1.4"| carve_rs
  carve_rs -->|"f5e2a888"| carve_wasm
  carve -->|"0.1.4"| carve_lsp
  carve_js -->|"0.1.5"| carve_lsp
  carve -->|"e3b0333f"| carve_grammars
  carve_js -->|"^0.1.4"| carve_grammars
  carve_js -->|"^0.1.4"| carve_components
  carve_rs -->|"0.1.4"| carve_py
  carve_rs -->|"0.1.4"| carve_rb
  classDef ok fill:#d7f5dd,stroke:#2a7d4f,color:#0b3d22
  classDef old fill:#fdf3c8,stroke:#a07c17,color:#4a3a06
  classDef range fill:#e6eefc,stroke:#3b6ea5,color:#12304f
  classDef loose fill:#fde6cf,stroke:#a35d17,color:#4a2906
  classDef bad fill:#fbdcdc,stroke:#a72020,color:#4a0d0d
  class carve bad
  class carve_js ok
  class carve_php ok
  class carve_rs ok
  class carve_wasm bad
  class carve_lsp ok
  class carve_grammars bad
  class carve_components range
  class carve_py ok
  class carve_rb ok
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
    carve_js__carve_wysiwyg["carve-wysiwyg"]
    carve_js__eleventy_carve["eleventy-carve"]
    carve_js__astro_carve["astro-carve"]
    carve_js__carve_bench["carve-bench"]
    carve_js__carve_skill["carve-skill"]
    carve_js__pandoc_carve["pandoc-carve"]
    carve_js__carve_press["carve-press"]
    carve_js__webpack_loader_carve["webpack-loader-carve"]
    carve_js__docusaurus_carve["docusaurus-carve"]
    carve_js__obsidian_carve["obsidian-carve"]
    carve_js__carve_css["carve-css"]
  end
  carve_js -->|"0.1.4"| carve_js__tree_sitter_carve
  carve_js -->|"^0.1.4"| carve_js__vite_plugin_carve
  carve_js -->|"61f824d5"| carve_js__vscode_carve
  carve_js -->|"2dc3232e"| carve_js__wp_carve
  carve_js -->|"2dc3232e"| carve_js__carve_wysiwyg
  carve_js -->|"^0.1.4"| carve_js__eleventy_carve
  carve_js -->|"^0.1.4"| carve_js__astro_carve
  carve_js -->|"0.1.4"| carve_js__carve_bench
  carve_js -->|"^0.1.4"| carve_js__carve_skill
  carve_js -->|"^0.1.5"| carve_js__pandoc_carve
  carve_js -->|"c00ef24d"| carve_js__carve_press
  carve_js -->|"^0.1.4"| carve_js__webpack_loader_carve
  carve_js -->|"^0.1.4"| carve_js__docusaurus_carve
  carve_js -->|"3ba8ba32"| carve_js__obsidian_carve
  carve_js -->|"^0.1.4"| carve_js__carve_css
  subgraph fan_carve_php["uses carve-php"]
    carve_php(["carve-php"])
    carve_php__wp_carve["wp-carve"]
    carve_php__symfony_carve["symfony-carve"]
    carve_php__shopware_carve["shopware-carve"]
    carve_php__carve_bench["carve-bench"]
    carve_php__carve_php_media_embed["carve-php-media-embed"]
    carve_php__laravel_carve["laravel-carve"]
    carve_php__carve_php_chat["carve-php-chat"]
  end
  carve_php -->|"^0.1.5"| carve_php__wp_carve
  carve_php -->|"^0.1.5"| carve_php__symfony_carve
  carve_php -->|"^0.1.5"| carve_php__shopware_carve
  carve_php -->|"0.1.5"| carve_php__carve_bench
  carve_php -->|"^0.1.5"| carve_php__carve_php_media_embed
  carve_php -->|"^0.1.5"| carve_php__laravel_carve
  carve_php -->|"^0.1.2"| carve_php__carve_php_chat
  subgraph fan_carve["uses carve"]
    carve(["carve"])
    carve__tree_sitter_carve["tree-sitter-carve"]
    carve__vscode_carve["vscode-carve"]
    carve__intellij_carve["intellij-carve"]
    carve__carve_skill["carve-skill"]
    carve__pandoc_carve["pandoc-carve"]
    carve__pygments_carve["pygments-carve"]
  end
  carve -->|"1774be24"| carve__tree_sitter_carve
  carve -->|"ca9da8ab"| carve__vscode_carve
  carve -->|"0.1.4"| carve__intellij_carve
  carve -->|"a58560e3"| carve__carve_skill
  carve -->|"ac2493c0"| carve__pandoc_carve
  carve -->|"0dfcb85c"| carve__pygments_carve
  subgraph fan_carve_grammars["uses carve-grammars"]
    carve_grammars(["carve-grammars"])
    carve_grammars__wp_carve["wp-carve"]
    carve_grammars__carve_wysiwyg["carve-wysiwyg"]
    carve_grammars__laravel_carve["laravel-carve"]
    carve_grammars__carve_press["carve-press"]
    carve_grammars__highlightjs_carve["highlightjs-carve"]
    carve_grammars__pygments_carve["pygments-carve"]
  end
  carve_grammars -->|"7ef51b6a"| carve_grammars__wp_carve
  carve_grammars -->|"7ef51b6a"| carve_grammars__carve_wysiwyg
  carve_grammars -->|"github:markup-c…"| carve_grammars__laravel_carve
  carve_grammars -->|"4fe92d6c"| carve_grammars__carve_press
  carve_grammars -->|"^0.1.4"| carve_grammars__highlightjs_carve
  carve_grammars -->|"848d9e42"| carve_grammars__pygments_carve
  subgraph fan_carve_py["uses carve-py"]
    carve_py(["carve-py"])
    carve_py__mkdocs_carve["mkdocs-carve"]
    carve_py__pdf_to_carve["pdf-to-carve"]
    carve_py__zensical_carve["zensical-carve"]
  end
  carve_py -->|"=0.1.1,0.2.0"| carve_py__mkdocs_carve
  carve_py -->|"0.1.1"| carve_py__pdf_to_carve
  carve_py -->|"=0.1.1,0.2.0"| carve_py__zensical_carve
  subgraph fan_carve_lsp["uses carve-lsp"]
    carve_lsp(["carve-lsp"])
    carve_lsp__vscode_carve["vscode-carve"]
    carve_lsp__sublime_carve_lsp["sublime-carve-lsp"]
  end
  carve_lsp -->|"aaeb7239"| carve_lsp__vscode_carve
  carve_lsp -->|"0.1.2"| carve_lsp__sublime_carve_lsp
  subgraph fan_carve_rb["uses carve-rb"]
    carve_rb(["carve-rb"])
    carve_rb__jekyll_carve["jekyll-carve"]
    carve_rb__carve_hexapdf["carve-hexapdf"]
  end
  carve_rb -->|"= 0.1.1"| carve_rb__jekyll_carve
  carve_rb -->|"= 0.1.1"| carve_rb__carve_hexapdf
  subgraph fan_carve_css["uses carve-css"]
    carve_css(["carve-css"])
    carve_css__carve["carve"]
  end
  carve_css -->|"e0042b96"| carve_css__carve
  subgraph fan_vite_plugin_carve["uses vite-plugin-carve"]
    vite_plugin_carve(["vite-plugin-carve"])
    vite_plugin_carve__carve["carve"]
  end
  vite_plugin_carve -->|"0b355241"| vite_plugin_carve__carve
  subgraph fan_tree_sitter_carve["uses tree-sitter-carve"]
    tree_sitter_carve(["tree-sitter-carve"])
    tree_sitter_carve__zed_carve["zed-carve"]
  end
  tree_sitter_carve -->|"https://github.…"| tree_sitter_carve__zed_carve
  subgraph fan_carve_php_media_embed["uses carve-php-media-embed"]
    carve_php_media_embed(["carve-php-media-embed"])
    carve_php_media_embed__wp_carve["wp-carve"]
  end
  carve_php_media_embed -->|"^0.1.1"| carve_php_media_embed__wp_carve
  subgraph fan_symfony_carve["uses symfony-carve"]
    symfony_carve(["symfony-carve"])
    symfony_carve__symfony_carve_demo["symfony-carve-demo"]
  end
  symfony_carve -->|"^0.1.4"| symfony_carve__symfony_carve_demo
  subgraph fan_carve_rs["uses carve-rs"]
    carve_rs(["carve-rs"])
    carve_rs__carve_bench["carve-bench"]
  end
  carve_rs -->|"0.1.3"| carve_rs__carve_bench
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
  class carve_js__tree_sitter_carve old
  class carve_js__vite_plugin_carve range
  class carve_js__vscode_carve bad
  class carve_js__wp_carve bad
  class carve_js__carve_wysiwyg bad
  class carve_js__eleventy_carve range
  class carve_js__astro_carve range
  class carve_js__carve_bench old
  class carve_js__carve_skill range
  class carve_js__pandoc_carve range
  class carve_js__carve_press bad
  class carve_js__webpack_loader_carve range
  class carve_js__docusaurus_carve range
  class carve_js__obsidian_carve bad
  class carve_js__carve_css range
  class carve_php__wp_carve range
  class carve_php__symfony_carve range
  class carve_php__shopware_carve range
  class carve_php__carve_bench old
  class carve_php__carve_php_media_embed range
  class carve_php__laravel_carve range
  class carve_php__carve_php_chat range
  class carve__tree_sitter_carve bad
  class carve__vscode_carve bad
  class carve__intellij_carve ok
  class carve__carve_skill bad
  class carve__pandoc_carve bad
  class carve__pygments_carve bad
  class carve_grammars__wp_carve bad
  class carve_grammars__carve_wysiwyg bad
  class carve_grammars__laravel_carve loose
  class carve_grammars__carve_press bad
  class carve_grammars__highlightjs_carve range
  class carve_grammars__pygments_carve bad
  class carve_py__mkdocs_carve range
  class carve_py__pdf_to_carve old
  class carve_py__zensical_carve range
  class carve_lsp__vscode_carve bad
  class carve_lsp__sublime_carve_lsp old
  class carve_rb__jekyll_carve range
  class carve_rb__carve_hexapdf range
  class carve_css__carve bad
  class vite_plugin_carve__carve bad
  class tree_sitter_carve__zed_carve loose
  class carve_php_media_embed__wp_carve range
  class symfony_carve__symfony_carve_demo range
  class carve_rs__carve_bench old
  class laravel_carve__laravel_carve_demo range
```

## Every edge, worst first

| Consumer | Depends on | Declared | Resolves to | Verdict | Note |
|---|---|---|---|---|---|
| `carve` | `carve-css` | `github:markup-carve/carve-css#e0042b967ad0a…` | `e0042b96` | 🔴 not a release | 4 BEHIND 0.1.0, 4 behind main |
| `carve` | `carve-grammars` | `github:markup-carve/carve-grammars#086d9603…` | `086d9603` | 🔴 not a release | 44 BEHIND v0.1.5, 44 behind main |
| `carve` | `vite-plugin-carve` | `git+https://github.com/markup-carve/vite-pl…` | `0b355241` | 🔴 not a release | no release to compare against, 1 behind main |
| `carve-grammars` | `carve` | `https://github.com/markup-carve/carve` | `e3b0333f` | 🔴 not a release | 34 BEHIND 0.1.4, 42 behind main |
| `carve-press` | `carve-js` | `github:markup-carve/carve-js#c00ef24da8cbc2…` | `c00ef24d` | 🔴 not a release | 37 BEHIND 0.1.5, 38 behind main |
| `carve-press` | `carve-grammars` | `github:markup-carve/carve-grammars#4fe92d6c…` | `4fe92d6c` | 🔴 not a release | 3 BEHIND v0.1.5, 3 behind main |
| `carve-skill` | `carve` | `https://github.com/markup-carve/carve.git` | `a58560e3` | 🔴 not a release | 90 BEHIND 0.1.4, 98 behind main |
| `carve-wasm` | `carve-rs` | `https://github.com/markup-carve/carve-rs#f5…` | `f5e2a888` | 🔴 not a release | 68 BEHIND 0.1.4, 72 behind main |
| `carve-wysiwyg` | `carve-js` | `github:markup-carve/carve-js#2dc3232e426a93…` | `2dc3232e` | 🔴 not a release | 256 BEHIND 0.1.5, 257 behind main |
| `carve-wysiwyg` | `carve-grammars` | `github:markup-carve/carve-grammars#7ef51b6a…` | `7ef51b6a` | 🔴 not a release | 62 BEHIND v0.1.5, 62 behind main |
| `obsidian-carve` | `carve-js` | `github:markup-carve/carve-js#3ba8ba327d79d5…` | `3ba8ba32` | 🔴 not a release | 164 BEHIND 0.1.5, 165 behind main |
| `pandoc-carve` | `carve` | `https://github.com/markup-carve/carve` | `ac2493c0` | 🔴 not a release | 4 BEHIND 0.1.4, 12 behind main |
| `pygments-carve` | `carve` | `https://github.com/markup-carve/carve.git` | `0dfcb85c` | 🔴 not a release | 95 BEHIND 0.1.4, 103 behind main |
| `pygments-carve` | `carve-grammars` | `https://github.com/markup-carve/carve-gramm…` | `848d9e42` | 🔴 not a release | 7 BEHIND v0.1.5, 7 behind main |
| `tree-sitter-carve` | `carve` | `https://github.com/markup-carve/carve` | `1774be24` | 🔴 not a release | 35 BEHIND 0.1.4, 43 behind main |
| `vscode-carve` | `carve` | `https://github.com/markup-carve/carve` | `ca9da8ab` | 🔴 not a release | 142 BEHIND 0.1.4, 150 behind main |
| `vscode-carve` | `carve-js` | `github:markup-carve/carve-js#61f824d5d5724b…` | `61f824d5` | 🔴 not a release | 245 BEHIND 0.1.5, 246 behind main |
| `vscode-carve` | `carve-lsp` | `github:markup-carve/carve-lsp#aaeb72393843a…` | `aaeb7239` | 🔴 not a release | 45 BEHIND v0.1.4, 45 behind main |
| `wp-carve` | `carve-js` | `git+https://github.com/markup-carve/carve-j…` | `2dc3232e` | 🔴 not a release | 256 BEHIND 0.1.5, 257 behind main |
| `wp-carve` | `carve-grammars` | `git+https://github.com/markup-carve/carve-g…` | `7ef51b6a` | 🔴 not a release | 62 BEHIND v0.1.5, 62 behind main |
| `laravel-carve` | `carve-grammars` | `github:markup-carve/carve-grammars` | - | 🟠 unpinned | no ref: tracks the default branch |
| `zed-carve` | `tree-sitter-carve` | `https://github.com/markup-carve/tree-sitter…` | - | 🟠 unpinned | no ref: tracks the default branch |
| `carve-bench` | `carve-js` | `0.1.4` | `0.1.4` | 🟡 older release | latest release is 0.1.5 |
| `carve-bench` | `carve-php` | `0.1.5` | `0.1.5` | 🟡 older release | latest release is 0.1.6 |
| `carve-bench` | `carve-rs` | `=0.1.3` | `0.1.3` | 🟡 older release | latest release is 0.1.4 |
| `pdf-to-carve` | `carve-py` | `==0.1.1` | `0.1.1` | 🟡 older release | latest release is v0.1.2 |
| `sublime-carve-lsp` | `carve-lsp` | `0.1.2` | `0.1.2` | 🟡 older release | latest release is v0.1.4 |
| `tree-sitter-carve` | `carve-js` | `0.1.4` | `0.1.4` | 🟡 older release | latest release is 0.1.5 |
| `astro-carve` | `carve-js` | `^0.1.4` | `^0.1.4` | 🟦 range | a range floats to whatever the registry serves |
| `carve-components` | `carve-js` | `^0.1.4` | `^0.1.4` | 🟦 range | a range floats to whatever the registry serves |
| `carve-css` | `carve-js` | `^0.1.4` | `^0.1.4` | 🟦 range | a range floats to whatever the registry serves |
| `carve-grammars` | `carve-js` | `^0.1.4` | `^0.1.4` | 🟦 range | a range floats to whatever the registry serves |
| `carve-hexapdf` | `carve-rb` | `>= 0.1.1` | `>= 0.1.1` | 🟦 range | a range floats to whatever the registry serves |
| `carve-php-chat` | `carve-php` | `^0.1.2` | `^0.1.2` | 🟦 range | a range floats to whatever the registry serves |
| `carve-php-media-embed` | `carve-php` | `^0.1.5` | `^0.1.5` | 🟦 range | a range floats to whatever the registry serves |
| `carve-skill` | `carve-js` | `^0.1.4` | `^0.1.4` | 🟦 range | a range floats to whatever the registry serves |
| `docusaurus-carve` | `carve-js` | `^0.1.4` | `^0.1.4` | 🟦 range | a range floats to whatever the registry serves |
| `eleventy-carve` | `carve-js` | `^0.1.4` | `^0.1.4` | 🟦 range | a range floats to whatever the registry serves |
| `highlightjs-carve` | `carve-grammars` | `^0.1.4` | `^0.1.4` | 🟦 range | a range floats to whatever the registry serves |
| `jekyll-carve` | `carve-rb` | `>= 0.1.1` | `>= 0.1.1` | 🟦 range | a range floats to whatever the registry serves |
| `laravel-carve` | `carve-php` | `^0.1.5` | `^0.1.5` | 🟦 range | a range floats to whatever the registry serves |
| `laravel-carve-demo` | `laravel-carve` | `^0.1.5` | `^0.1.5` | 🟦 range | a range floats to whatever the registry serves |
| `mkdocs-carve` | `carve-py` | `>=0.1.1,<0.2.0` | `>=0.1.1,<0.2.0` | 🟦 range | a range floats to whatever the registry serves |
| `pandoc-carve` | `carve-js` | `^0.1.5` | `^0.1.5` | 🟦 range | a range floats to whatever the registry serves |
| `shopware-carve` | `carve-php` | `^0.1.5` | `^0.1.5` | 🟦 range | a range floats to whatever the registry serves |
| `symfony-carve` | `carve-php` | `^0.1.5` | `^0.1.5` | 🟦 range | a range floats to whatever the registry serves |
| `symfony-carve-demo` | `symfony-carve` | `^0.1.4` | `^0.1.4` | 🟦 range | a range floats to whatever the registry serves |
| `vite-plugin-carve` | `carve-js` | `^0.1.4` | `^0.1.4` | 🟦 range | a range floats to whatever the registry serves |
| `webpack-loader-carve` | `carve-js` | `^0.1.4` | `^0.1.4` | 🟦 range | a range floats to whatever the registry serves |
| `wp-carve` | `carve-php` | `^0.1.5` | `^0.1.5` | 🟦 range | a range floats to whatever the registry serves |
| `wp-carve` | `carve-php-media-embed` | `^0.1.1` | `^0.1.1` | 🟦 range | a range floats to whatever the registry serves |
| `zensical-carve` | `carve-py` | `>=0.1.1,<0.2.0` | `>=0.1.1,<0.2.0` | 🟦 range | a range floats to whatever the registry serves |
| `carve` | `carve-js` | `github:markup-carve/carve-js#37ed8904f2a5dd…` | `0.1.5` | ✅ released | the tag itself |
| `carve-js` | `carve` | `https://github.com/markup-carve/carve.git` | `0.1.4` | ✅ released | the tag itself |
| `carve-lsp` | `carve` | `https://github.com/markup-carve/carve.git` | `0.1.4` | ✅ released | the tag itself |
| `carve-lsp` | `carve-js` | `0.1.5` | `0.1.5` | ✅ released | pinned at the latest release |
| `carve-php` | `carve` | `https://github.com/markup-carve/carve.git` | `0.1.4` | ✅ released | the tag itself |
| `carve-py` | `carve-rs` | `https://github.com/markup-carve/carve-rs#2e…` | `0.1.4` | ✅ released | the tag itself |
| `carve-rb` | `carve-rs` | `https://github.com/markup-carve/carve-rs#2e…` | `0.1.4` | ✅ released | the tag itself |
| `carve-rs` | `carve` | `https://github.com/markup-carve/carve.git` | `0.1.4` | ✅ released | the tag itself |
| `intellij-carve` | `carve` | `https://github.com/markup-carve/carve` | `0.1.4` | ✅ released | the tag itself |

## No org dependency DECLARED

These declare nothing in a manifest. Several still depend on the org - a vendored grammar, an embedded wasm build, a copied query file - and that kind of dependency is invisible here by construction. Absence from the table above is not independence.

`.github`, `awesome-carve`, `emacs-carve`, `vim-carve`, `sublime-carve`, `carve-go`, `helix-carve`, `hugo-carve`, `carve-pdf`, `carve-sile`, `pandoc-format-fidelity`, `zensical-carve-demo`, `homebrew-carve`

