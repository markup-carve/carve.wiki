# Dependency Map

Every dependency one `markup-carve` repo declares on another, read from the manifests rather than from prose, with what the pin actually resolves to.

**Generated - do not edit by hand.** `node tools/dependency-map.mjs` in the `carve` repo. The narrative half of the ecosystem lives on [Home](Home), which is hand-written on purpose; this page is only the part a machine can re-derive.

Read 55 repositories, 59 edges, from each repository's default branch.

## What the verdicts mean

| | Meaning |
|---|---|
| ✅ released | The pin names a tag, and it is the latest release. |
| 🟡 older release | A real release, but not the newest one. Often deliberate. |
| 🟦 range | A registry range. Floats to whatever resolves at install time. |
| 🟠 unpinned | A branch name, or no ref at all. Whatever that branch says today. |
| 🔴 not a release | A commit that was never tagged. The build ships something no release names. |
| ⬚ local | A path dependency. Pins nothing, and is fine inside one checkout. |

🔴 not a release 25 · 🟠 unpinned 2 · 🟡 older release 1 · 🟦 range 26 · ✅ released 5

## Graph

Each node is painted by the worst pin pointing out of it.

```mermaid
graph LR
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
  carve["carve"] -->|"71add23f"| carve_js["carve-js"]
  carve["carve"] -->|"086d9603"| carve_grammars["carve-grammars"]
  carve["carve"] -->|"0b355241"| vite_plugin_carve["vite-plugin-carve"]
  carve_js["carve-js"] -->|"88fdd2c9"| carve["carve"]
  carve_php["carve-php"] -->|"3fdfd6e8"| carve["carve"]
  carve_rs["carve-rs"] -->|"3fdfd6e8"| carve["carve"]
  zed_carve["zed-carve"] -->|"https://github.…"| tree_sitter_carve["tree-sitter-carve"]
  tree_sitter_carve["tree-sitter-carve"] -->|"e88d6e3d"| carve["carve"]
  tree_sitter_carve["tree-sitter-carve"] -->|"2dc3232e"| carve_js["carve-js"]
  vite_plugin_carve["vite-plugin-carve"] -->|"^0.1.4"| carve_js["carve-js"]
  carve_wasm["carve-wasm"] -->|"85514c6b"| carve_rs["carve-rs"]
  carve_lsp["carve-lsp"] -->|"cfb8d7bf"| carve["carve"]
  carve_lsp["carve-lsp"] -->|"0.1.4"| carve_js["carve-js"]
  vscode_carve["vscode-carve"] -->|"ca9da8ab"| carve["carve"]
  vscode_carve["vscode-carve"] -->|"61f824d5"| carve_js["carve-js"]
  vscode_carve["vscode-carve"] -->|"aaeb7239"| carve_lsp["carve-lsp"]
  carve_grammars["carve-grammars"] -->|"ca9da8ab"| carve["carve"]
  carve_grammars["carve-grammars"] -->|"^0.1.4"| carve_js["carve-js"]
  wp_carve["wp-carve"] -->|"^0.1.5"| carve_php["carve-php"]
  wp_carve["wp-carve"] -->|"^0.1.1"| carve_php_media_embed["carve-php-media-embed"]
  wp_carve["wp-carve"] -->|"2dc3232e"| carve_js["carve-js"]
  wp_carve["wp-carve"] -->|"7ef51b6a"| carve_grammars["carve-grammars"]
  intellij_carve["intellij-carve"] -->|"b78950f2"| carve["carve"]
  symfony_carve["symfony-carve"] -->|"^0.1.5"| carve_php["carve-php"]
  symfony_carve_demo["symfony-carve-demo"] -->|"^0.1.4"| symfony_carve["symfony-carve"]
  carve_wysiwyg["carve-wysiwyg"] -->|"2dc3232e"| carve_js["carve-js"]
  carve_wysiwyg["carve-wysiwyg"] -->|"7ef51b6a"| carve_grammars["carve-grammars"]
  carve_components["carve-components"] -->|"^0.1.4"| carve_js["carve-js"]
  carve_py["carve-py"] -->|"0.1.3"| carve_rs["carve-rs"]
  mkdocs_carve["mkdocs-carve"] -->|">=0.1.1,<0.2.0"| carve_py["carve-py"]
  eleventy_carve["eleventy-carve"] -->|"^0.1.4"| carve_js["carve-js"]
  astro_carve["astro-carve"] -->|"^0.1.4"| carve_js["carve-js"]
  carve_rb["carve-rb"] -->|"bd19414d"| carve_rs["carve-rs"]
  jekyll_carve["jekyll-carve"] -->|">= 0.1.1"| carve_rb["carve-rb"]
  shopware_carve["shopware-carve"] -->|"^0.1.5"| carve_php["carve-php"]
  carve_bench["carve-bench"] -->|"0.1.4"| carve_js["carve-js"]
  carve_bench["carve-bench"] -->|"0.1.5"| carve_php["carve-php"]
  carve_bench["carve-bench"] -->|"{ package = "ca…"| carve_rs["carve-rs"]
  carve_php_media_embed["carve-php-media-embed"] -->|"^0.1.5"| carve_php["carve-php"]
  carve_hexapdf["carve-hexapdf"] -->|">= 0.1.1"| carve_rb["carve-rb"]
  laravel_carve["laravel-carve"] -->|"^0.1.5"| carve_php["carve-php"]
  laravel_carve["laravel-carve"] -->|"github:markup-c…"| carve_grammars["carve-grammars"]
  laravel_carve_demo["laravel-carve-demo"] -->|"^0.1.5"| laravel_carve["laravel-carve"]
  carve_skill["carve-skill"] -->|"6e0b1c68"| carve["carve"]
  carve_skill["carve-skill"] -->|"^0.1.3"| carve_js["carve-js"]
  pandoc_carve["pandoc-carve"] -->|"5cadf758"| carve["carve"]
  pandoc_carve["pandoc-carve"] -->|"456e0c83"| carve_js["carve-js"]
  sublime_carve_lsp["sublime-carve-lsp"] -->|"0.1.2"| carve_lsp["carve-lsp"]
  carve_php_chat["carve-php-chat"] -->|"^0.1.2"| carve_php["carve-php"]
  carve_press["carve-press"] -->|"^0.1.4"| carve_js["carve-js"]
  carve_press["carve-press"] -->|"^0.1.4"| carve_grammars["carve-grammars"]
  pdf_to_carve["pdf-to-carve"] -->|"0.1.1"| carve_py["carve-py"]
  zensical_carve["zensical-carve"] -->|">=0.1.1,<0.2.0"| carve_py["carve-py"]
  webpack_loader_carve["webpack-loader-carve"] -->|"^0.1.4"| carve_js["carve-js"]
  docusaurus_carve["docusaurus-carve"] -->|"^0.1.4"| carve_js["carve-js"]
  obsidian_carve["obsidian-carve"] -->|"3ba8ba32"| carve_js["carve-js"]
  carve_css["carve-css"] -->|"^0.1.4"| carve_js["carve-js"]
  highlightjs_carve["highlightjs-carve"] -->|"^0.1.4"| carve_grammars["carve-grammars"]
  pygments_carve["pygments-carve"] -->|"67ff6f2a"| carve["carve"]
  classDef ok fill:#d7f5dd,stroke:#2a7d4f,color:#0b3d22
  classDef old fill:#fdf3c8,stroke:#a07c17,color:#4a3a06
  classDef range fill:#e6eefc,stroke:#3b6ea5,color:#12304f
  classDef loose fill:#fde6cf,stroke:#a35d17,color:#4a2906
  classDef bad fill:#fbdcdc,stroke:#a72020,color:#4a0d0d
  class carve bad
  class carve_js bad
  class carve_php bad
  class carve_rs bad
  class zed_carve loose
  class tree_sitter_carve bad
  class vite_plugin_carve range
  class carve_wasm bad
  class carve_lsp bad
  class vscode_carve bad
  class carve_grammars bad
  class wp_carve bad
  class intellij_carve bad
  class symfony_carve range
  class symfony_carve_demo range
  class carve_wysiwyg bad
  class carve_components range
  class carve_py ok
  class mkdocs_carve range
  class eleventy_carve range
  class astro_carve range
  class carve_rb bad
  class jekyll_carve range
  class shopware_carve range
  class carve_bench range
  class carve_php_media_embed range
  class carve_hexapdf range
  class laravel_carve loose
  class laravel_carve_demo range
  class carve_skill bad
  class pandoc_carve bad
  class sublime_carve_lsp old
  class carve_php_chat range
  class carve_press range
  class pdf_to_carve ok
  class zensical_carve range
  class webpack_loader_carve range
  class docusaurus_carve range
  class obsidian_carve bad
  class carve_css range
  class highlightjs_carve range
  class pygments_carve bad
```

## Every edge, worst first

| Consumer | Depends on | Declared | Resolves to | Verdict | Note |
|---|---|---|---|---|---|
| `carve` | `carve-js` | `github:markup-carve/carve-js#71add23f80f188…` | `71add23f` | 🔴 not a release | 119 past 0.1.4, 18 behind main |
| `carve` | `carve-grammars` | `github:markup-carve/carve-grammars#086d9603…` | `086d9603` | 🔴 not a release | 15 past v0.1.4, 31 behind main |
| `carve` | `vite-plugin-carve` | `git+https://github.com/markup-carve/vite-pl…` | `0b355241` | 🔴 not a release | no release to compare against, 1 behind main |
| `carve-grammars` | `carve` | `https://github.com/markup-carve/carve` | `ca9da8ab` | 🔴 not a release | 142 past 0.1.3, 14 behind main |
| `carve-js` | `carve` | `https://github.com/markup-carve/carve.git` | `88fdd2c9` | 🔴 not a release | 146 past 0.1.3, 10 behind main |
| `carve-lsp` | `carve` | `https://github.com/markup-carve/carve.git` | `cfb8d7bf` | 🔴 not a release | 156 past 0.1.3, 0 behind main |
| `carve-php` | `carve` | `https://github.com/markup-carve/carve.git` | `3fdfd6e8` | 🔴 not a release | 143 past 0.1.3, 13 behind main |
| `carve-rb` | `carve-rs` | `https://github.com/markup-carve/carve-rs#bd…` | `bd19414d` | 🔴 not a release | 106 past 0.1.3, 28 behind main |
| `carve-rs` | `carve` | `https://github.com/markup-carve/carve.git` | `3fdfd6e8` | 🔴 not a release | 143 past 0.1.3, 13 behind main |
| `carve-skill` | `carve` | `https://github.com/markup-carve/carve.git` | `6e0b1c68` | 🔴 not a release | 147 past 0.1.3, 9 behind main |
| `carve-wasm` | `carve-rs` | `https://github.com/markup-carve/carve-rs#85…` | `85514c6b` | 🔴 not a release | 77 past 0.1.3, 57 behind main |
| `carve-wysiwyg` | `carve-js` | `github:markup-carve/carve-js#2dc3232e426a93…` | `2dc3232e` | 🔴 not a release | 1 BEHIND 0.1.4, 138 behind main |
| `carve-wysiwyg` | `carve-grammars` | `github:markup-carve/carve-grammars#7ef51b6a…` | `7ef51b6a` | 🔴 not a release | 3 BEHIND v0.1.4, 49 behind main |
| `intellij-carve` | `carve` | `https://github.com/markup-carve/carve` | `b78950f2` | 🔴 not a release | 65 past 0.1.3, 91 behind main |
| `obsidian-carve` | `carve-js` | `github:markup-carve/carve-js#3ba8ba327d79d5…` | `3ba8ba32` | 🔴 not a release | 91 past 0.1.4, 46 behind main |
| `pandoc-carve` | `carve` | `https://github.com/markup-carve/carve` | `5cadf758` | 🔴 not a release | 141 past 0.1.3, 15 behind main |
| `pandoc-carve` | `carve-js` | `github:markup-carve/carve-js#456e0c83b28ede…` | `456e0c83` | 🔴 not a release | 121 past 0.1.4, 16 behind main |
| `pygments-carve` | `carve` | `https://github.com/markup-carve/carve.git` | `67ff6f2a` | 🔴 not a release | 150 past 0.1.3, 6 behind main |
| `tree-sitter-carve` | `carve` | `https://github.com/markup-carve/carve` | `e88d6e3d` | 🔴 not a release | 110 past 0.1.3, 46 behind main |
| `tree-sitter-carve` | `carve-js` | `git+https://github.com/markup-carve/carve-j…` | `2dc3232e` | 🔴 not a release | 1 BEHIND 0.1.4, 138 behind main |
| `vscode-carve` | `carve` | `https://github.com/markup-carve/carve` | `ca9da8ab` | 🔴 not a release | 142 past 0.1.3, 14 behind main |
| `vscode-carve` | `carve-js` | `github:markup-carve/carve-js#61f824d5d5724b…` | `61f824d5` | 🔴 not a release | 10 past 0.1.4, 127 behind main |
| `vscode-carve` | `carve-lsp` | `github:markup-carve/carve-lsp#aaeb72393843a…` | `aaeb7239` | 🔴 not a release | 7 past v0.1.3, 23 behind main |
| `wp-carve` | `carve-js` | `git+https://github.com/markup-carve/carve-j…` | `2dc3232e` | 🔴 not a release | 1 BEHIND 0.1.4, 138 behind main |
| `wp-carve` | `carve-grammars` | `git+https://github.com/markup-carve/carve-g…` | `7ef51b6a` | 🔴 not a release | 3 BEHIND v0.1.4, 49 behind main |
| `laravel-carve` | `carve-grammars` | `github:markup-carve/carve-grammars` | - | 🟠 unpinned | no ref: tracks the default branch |
| `zed-carve` | `tree-sitter-carve` | `https://github.com/markup-carve/tree-sitter…` | - | 🟠 unpinned | no ref: tracks the default branch |
| `sublime-carve-lsp` | `carve-lsp` | `0.1.2` | `0.1.2` | 🟡 older release | latest release is v0.1.3 |
| `astro-carve` | `carve-js` | `^0.1.4` | `^0.1.4` | 🟦 range | a range floats to whatever the registry serves |
| `carve-bench` | `carve-rs` | `{ package = "carve-lang", version = "=0.1.3" }` | `{ package = "carve-lang", version = "=0.1.3" }` | 🟦 range | a range floats to whatever the registry serves |
| `carve-components` | `carve-js` | `^0.1.4` | `^0.1.4` | 🟦 range | a range floats to whatever the registry serves |
| `carve-css` | `carve-js` | `^0.1.4` | `^0.1.4` | 🟦 range | a range floats to whatever the registry serves |
| `carve-grammars` | `carve-js` | `^0.1.4` | `^0.1.4` | 🟦 range | a range floats to whatever the registry serves |
| `carve-hexapdf` | `carve-rb` | `>= 0.1.1` | `>= 0.1.1` | 🟦 range | a range floats to whatever the registry serves |
| `carve-php-chat` | `carve-php` | `^0.1.2` | `^0.1.2` | 🟦 range | a range floats to whatever the registry serves |
| `carve-php-media-embed` | `carve-php` | `^0.1.5` | `^0.1.5` | 🟦 range | a range floats to whatever the registry serves |
| `carve-press` | `carve-js` | `^0.1.4` | `^0.1.4` | 🟦 range | a range floats to whatever the registry serves |
| `carve-press` | `carve-grammars` | `^0.1.4` | `^0.1.4` | 🟦 range | a range floats to whatever the registry serves |
| `carve-skill` | `carve-js` | `^0.1.3` | `^0.1.3` | 🟦 range | a range floats to whatever the registry serves |
| `docusaurus-carve` | `carve-js` | `^0.1.4` | `^0.1.4` | 🟦 range | a range floats to whatever the registry serves |
| `eleventy-carve` | `carve-js` | `^0.1.4` | `^0.1.4` | 🟦 range | a range floats to whatever the registry serves |
| `highlightjs-carve` | `carve-grammars` | `^0.1.4` | `^0.1.4` | 🟦 range | a range floats to whatever the registry serves |
| `jekyll-carve` | `carve-rb` | `>= 0.1.1` | `>= 0.1.1` | 🟦 range | a range floats to whatever the registry serves |
| `laravel-carve` | `carve-php` | `^0.1.5` | `^0.1.5` | 🟦 range | a range floats to whatever the registry serves |
| `laravel-carve-demo` | `laravel-carve` | `^0.1.5` | `^0.1.5` | 🟦 range | a range floats to whatever the registry serves |
| `mkdocs-carve` | `carve-py` | `>=0.1.1,<0.2.0` | `>=0.1.1,<0.2.0` | 🟦 range | a range floats to whatever the registry serves |
| `shopware-carve` | `carve-php` | `^0.1.5` | `^0.1.5` | 🟦 range | a range floats to whatever the registry serves |
| `symfony-carve` | `carve-php` | `^0.1.5` | `^0.1.5` | 🟦 range | a range floats to whatever the registry serves |
| `symfony-carve-demo` | `symfony-carve` | `^0.1.4` | `^0.1.4` | 🟦 range | a range floats to whatever the registry serves |
| `vite-plugin-carve` | `carve-js` | `^0.1.4` | `^0.1.4` | 🟦 range | a range floats to whatever the registry serves |
| `webpack-loader-carve` | `carve-js` | `^0.1.4` | `^0.1.4` | 🟦 range | a range floats to whatever the registry serves |
| `wp-carve` | `carve-php` | `^0.1.5` | `^0.1.5` | 🟦 range | a range floats to whatever the registry serves |
| `wp-carve` | `carve-php-media-embed` | `^0.1.1` | `^0.1.1` | 🟦 range | a range floats to whatever the registry serves |
| `zensical-carve` | `carve-py` | `>=0.1.1,<0.2.0` | `>=0.1.1,<0.2.0` | 🟦 range | a range floats to whatever the registry serves |
| `carve-bench` | `carve-js` | `0.1.4` | `0.1.4` | ✅ released | pinned at the latest release |
| `carve-bench` | `carve-php` | `0.1.5` | `0.1.5` | ✅ released | pinned at the latest release |
| `carve-lsp` | `carve-js` | `0.1.4` | `0.1.4` | ✅ released | pinned at the latest release |
| `carve-py` | `carve-rs` | `https://github.com/markup-carve/carve-rs#a3…` | `0.1.3` | ✅ released | the tag itself |
| `pdf-to-carve` | `carve-py` | `==0.1.1` | `0.1.1` | ✅ released | pinned at the latest release |

## No org dependency DECLARED

These declare nothing in a manifest. Several still depend on the org - a vendored grammar, an embedded wasm build, a copied query file - and that kind of dependency is invisible here by construction. Absence from the table above is not independence.

`.github`, `awesome-carve`, `emacs-carve`, `vim-carve`, `sublime-carve`, `carve-go`, `helix-carve`, `hugo-carve`, `carve-pdf`, `carve-sile`, `pandoc-format-fidelity`, `zensical-carve-demo`, `homebrew-carve`

