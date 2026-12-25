# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]
### Changed
- Replace direct HTTPX clients with HTTPX2; HTTPS now uses the operating system trust store.
- Requires Python 3.11 or newer; Python 3.10 is no longer supported.

### Added
- History-scrub script for accidentally-committed report directories
- Focus on pull_request_target events
- Ergonomics improvements
- Python 3.15 support.

### Fixed
- Fix pip install: drop --user flag that breaks in virtualenvs
- Gitignore updates

## [0.2.0] - 2026-05-03
### Added
- Bug hardening
- Pages feature

## [0.1.0] - 2026-05-03
### Added
- Initial release with format standardization

[Unreleased]: https://github.com/matthewdeanmartin/insecure_tree/compare/v0.2.0...HEAD
[0.2.0]: https://github.com/matthewdeanmartin/insecure_tree/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/matthewdeanmartin/insecure_tree/releases/tag/v0.1.0
