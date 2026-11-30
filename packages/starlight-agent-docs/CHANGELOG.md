# Changelog

All notable changes to this package are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/).

## [Unreleased]

## [v1.0.2] - 2026-11-30

### Added

- Support for Starlight 0.43. The `@astrojs/starlight` peer range is now `^0.41.0 || ^0.42.0 || ^0.43.0`.

### Fixed

- On Starlight 0.43, the View as Markdown link stayed visible when a page was printed. Starlight 0.43 scopes component styles with Astro's attribute selectors, which outrank Starlight's `print:hidden` utility. The link's styles now sit in Starlight's `starlight.core` cascade layer, as the edit link's do, so printing hides it on 0.43 as it does on 0.41 and 0.42.

### Changed

- Updated the development dependencies, including Starlight 0.43.2 and Astro 7.4.13, the documentation site to `@nu-appdev/northwestern-starlight-theme` 1.10.0, and the GitHub Actions, including `actions/upload-pages-artifact` v5 and `actions/deploy-pages` v5.

## [v1.0.1] - 2026-10-02

### Changed

- Enabled trusted GitHub Actions publishing for package releases.

## [v1.0.0] - 2026-10-02

### Added

- Initial release of the package.

[Unreleased]: https://github.com/NIT-Administrative-Systems/starlight-agent-docs/compare/v1.0.2...HEAD
[v1.0.2]: https://github.com/NIT-Administrative-Systems/starlight-agent-docs/compare/v1.0.1...v1.0.2
[v1.0.1]: https://github.com/NIT-Administrative-Systems/starlight-agent-docs/releases/tag/v1.0.1
