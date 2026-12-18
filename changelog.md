# Changelog

All notable changes to this project are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/); versioning
follows the [Haskell Package Versioning Policy](https://pvp.haskell.org/).

## [2.2.0.1] - 2026-12-18
### Added
- Public GitHub repository with CI, a contributing guide, and this changelog.
- MIT License.
- `.gitignore` for Haskell/Stack projects.
### Changed
- Resolver pinned to LTS-19.4 (GHC 9.2.5).
- Relicensed under the MIT License.
- `OverloadedStrings` enabled as a default extension.
### Fixed
- `twain.cabal` now references files that actually exist (`LICENSE`, `changelog.md`).
