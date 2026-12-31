# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),  
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## 0.1.6

- Better contrast on review tags.

## 0.1.5

- Stronger contrast for git changes, diff, blame, log, selection and guides.
- Darker background, matching the original Vitesse Dark.

## 0.1.4

- Tool window headers and the editor tab bar follow the theme colors.

## 0.1.3

- The interface colors now apply on IDEs 2025.3 and 2026.1, not only the editor.
- Slightly taller rows in the project tree and lists.

## 0.1.2

- Git blame annotations are easier to read.
- Generic type parameters use the type color in TypeScript, Objective-C and C#.
- The memory indicator matches the theme palette.

## 0.1.1

- New plugin icon.

## [0.1.0]

- Rebuilt on the Islands UI with the Vitesse palette across the IDE
- Editor color scheme rewritten from the original Vitesse palette
- Added colors for console, diff, search results, brackets and warnings
- Requires IDE 2025.3 or newer, with no upper version limit

---

## [0.0.1] - 2025-08-02

### Added

- Initial release of `vitesse-dark-theme` for JetBrains IDEs
- Native theme support using `.theme.json` configuration
- Consistent dark editor background with seamless tab blending
- Subtle green accent for selected tabs and syntax highlights
- Syntax colors customized for:
    - JavaScript / TypeScript
    - HTML & XML
    - CSS / SCSS
    - Kotlin / Java
    - JSON & Markdown
- Compact Project Tree view support via `Tree.rowHeight`
- Styling inspired by [Vitesse](https://github.com/antfu/vitesse), reinterpreted for IntelliJ UI
