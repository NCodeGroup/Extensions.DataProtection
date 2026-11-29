# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- `AssemblyVersion` stays `1.0.1.0`, the published 1.0.1's, for the rest of the 1.x releases and moves only with the major version from 2.0.0 on, so a minor or patch upgrade is a drop-in replacement; `FileVersion` and `InformationalVersion` keep the exact version ([#25](https://github.com/NCodeGroup/Extensions.DataProtection/issues/25)).
- The public API is unchanged and now tracked in `PublicAPI.Shipped.txt`; no library behavior changed.
- Updated the project to project-template v0.145.1, which records the contribution policy, curated: issues and discussion are welcome, and code is by invitation while the design settles ([#25](https://github.com/NCodeGroup/Extensions.DataProtection/issues/25)).
- Package versions come from `version.json` through Nerdbank.GitVersioning, and each pack is validated against the published 1.0.1 package ([#25](https://github.com/NCodeGroup/Extensions.DataProtection/issues/25)).
- The package has its own readme, and its description and tags reach nuget.org again ([#25](https://github.com/NCodeGroup/Extensions.DataProtection/issues/25)).

## [1.0.1] - 2026-01-22

### Fixed

- XML documentation.

## [1.0.0] - 2026-01-22

### Added

- Initial release.

[Unreleased]: https://github.com/NCodeGroup/Extensions.DataProtection/compare/v1.0.1...HEAD
[1.0.1]: https://github.com/NCodeGroup/Extensions.DataProtection/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/NCodeGroup/Extensions.DataProtection/releases/tag/v1.0.0
