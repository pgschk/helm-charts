# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).


## [0.4.0] - 2026-12-19

### Changed

- Update image to v2.1.0
- **Breaking:** run `mqtt-load-generator sub`, which replaces `/checker` in the v2 image.
  An `image.tag` override must be v2 or later.
- Logs are now JSON on stderr


## [0.3.1] - 2024-06-29

### Changed

- Update image to v1.0.8


## [0.1.0] - 2023-12-10

### Added

- Initial Release
