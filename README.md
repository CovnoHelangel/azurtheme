# Azur Theme

A warm, Gruvbox-inspired dark theme suite for JetBrains IDEs (`2025.3+`), crafted for both the **Islands** UI and the **New UI**, pairing a cohesive low-glare interface palette with Darcula-familiar syntax highlighting.

## Variants

| Theme | Base UI | Editor Base | Outer Frame | Accent | Editor Scheme |
| --- | --- | --- | --- | --- | --- |
| **Azur** | New UI (`ExperimentalDark`) | `#202124` | — | `#346568` | `azur.xml` |
| **Azur Blue** | New UI (`ExperimentalDark`) | `#1e2b32` | — | `#2d6473` | `azur_blue.xml` |
| **[Islands] Azur** | Islands (`Islands Dark`) | `#202124` | `#26282d` | `#346568` | `azur.xml` |
| **[Islands] Azur Blue** | Islands (`Islands Dark`) | `#1e2b32` | `#23323a` | `#2d6473` | `azur_blue.xml` |

## Highlights

- **Cohesive UI & Islands Polish**: Semantic surface tokens (`bg`, `bg_subtle`, `bg_elevated`, `bg_surface`, `bg_border`, `bg_frame`, `bg_tab_active`) with unified teal accents across tabs, toolbars, run widgets, progress bars, debugger, badges, and drag-and-drop overlays.
- **Gruvbox × Darcula Syntax Balance**: Warm parchment text (`#ebdbb2`) and vintage Gruvbox tones that retain Darcula-familiar warm yellow function calls (`#fac149` / `#f2ca73`) and orange Python built-ins (`#fe8019`).
- **Tuned High-Density Readability**:
  - **Operators**: Cinnamon warm brown (`#d89b72`) for clear separation from keywords (`#fb5245` / `#dc686b`), `self` (`#83a598`), and brackets.
  - **Numbers**: Vintage plum (`#c87a92`), distinct from both operators and brackets.
  - **Brackets & 5-Level Rainbow Brackets**: Deep amber gold (`#d4881c`) base with perceptual-luminance-matched Gruvbox rainbow levels (`#d4881c` → `#639fa3` → `#98971a` → `#a985be` → `#ea6962`) for `()`, `[]`, `{}`, and `<>`, all meeting WCAG AA (`≥ 4.5:1`) on both dark bases.
  - **Python & Modern IDE Support**: Dedicated `PY.ANNOTATION` / `PY.TYPE_PARAMETER` styling (`#d3869b`), full VCS `FILESTATUS_*` colors, inline refactoring highlights, and Block Terminal palette.

## Requirements

- JetBrains IDEs **2025.3+** (`since-build="253"`), including IntelliJ IDEA, PyCharm, WebStorm, GoLand, Rider, CLion, etc.
- Optional: [Rainbow Brackets](https://plugins.jetbrains.com/plugin/10080-rainbow-brackets) plugin for full 5-level bracket coloring.

## Installation

1. Download `azurtheme.jar` from the latest [GitHub Release](https://github.com/CovnoHelangel/azurtheme/releases/latest) or [GitLab Release](https://gitlab.com/CovnoHelangel/azurtheme/-/releases/permalink/latest) — or package it locally from `resources/`:
   ```bash
   (cd resources && zip -r ../azurtheme.jar .)
   ```
2. Open your JetBrains IDE and go to **Settings → Plugins → ⚙️ → Install Plugin from Disk...**.
3. Select `azurtheme.jar` and restart the IDE if prompted.
4. Go to **Settings → Appearance & Behavior → Appearance → Theme** and pick one of the four Azur variants.

## Release Workflow

Pushing a version tag matching `<version>` in `resources/META-INF/plugin.xml` (e.g., `v2026.3`) automatically validates the theme resources, packages `azurtheme.jar`, and publishes releases on both platforms:

- **GitLab**: [`.gitlab-ci.yml`](.gitlab-ci.yml) uploads `azurtheme.jar` to the Generic Package Registry and publishes a GitLab Release.
- **GitHub**: [`.github/workflows/release.yml`](.github/workflows/release.yml) builds and attaches `azurtheme.jar` to a GitHub Release (triggered directly or via GitLab Push Mirroring).

## Project Structure

```text
azurtheme/
├── .github/
│   └── workflows/
│       └── release.yml                             # Tag-triggered JAR build & GitHub Release
├── .gitlab-ci.yml                                  # Tag-triggered JAR build & GitLab Release
├── LICENSE                                         # MIT License
└── resources/
    ├── META-INF/
    │   └── plugin.xml                              # Plugin descriptor & theme providers
    └── theme/
        ├── azur.theme.json                         # Azur (New UI)
        ├── azur_blue.theme.json                    # Azur Blue (New UI)
        ├── islands/
        │   ├── islands.azur.theme.json             # [Islands] Azur
        │   └── islands.azur_blue.theme.json        # [Islands] Azur Blue
        └── schemes/
            ├── azur.xml                            # Editor color scheme for Azur
            └── azur_blue.xml                       # Editor color scheme for Azur Blue
```

## Author & License

Maintained by [Helangel](https://github.com/CovnoHelangel). Licensed under the [MIT License](LICENSE).
