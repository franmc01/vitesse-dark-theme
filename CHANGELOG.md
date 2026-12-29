# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),  
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [0.1.0]

### Changed

- Islands UI support, requires IDE 2025.3 or newer
- Better contrast for comments and line numbers
- No upper IDE version limit

### Fixed

- Line and doc comments, console, diff and search results had no Vitesse colors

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
