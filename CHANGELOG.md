# Changelog

All notable changes to this project are listed here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## [1.0.1] - 2026-12-04

### Fixed
- Offline play: the service worker now caches the right files. It was looking for icons in a folder that didn't exist and for files at the site root rather than under `/bingo-maths/`, so it never finished installing.
- Installing from the browser: the app icons are now in `icons/` where `manifest.json` expects them, with every listed size present (36 to 512 px).
- `start_url` and `scope` in `manifest.json` now point at the game, not the root of the website.

### Changed
- New README with a banner, game features and how it's built.
- Google Play feature graphic moved to `store/`.

### Added
- CI check for links and app files, a social preview image, Dependabot for GitHub Actions and this changelog.

## [1.0.0] - 2026-10-26

### Added
- First public release: times tables 2× to 10× and Mixed, three difficulty levels, timed and 2-player modes, questions read aloud, 12 badges and offline play.

[1.0.1]: https://github.com/ShazMoghaddam/bingo-maths/releases/tag/v1.0.1
[1.0.0]: https://github.com/ShazMoghaddam/bingo-maths/releases/tag/v1.0.0
