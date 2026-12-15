# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.3.3] - 2026-12-15

### Changed

- Bump `composer/installers` constraint from `^1.8 || ^2.0` to `^2.4.0` (path traversal fix, GHSA-cq4x-wmwc-7frq)

## [1.3.2] - 2026-09-24

### Changed

- Change composer/installers requirement to `^1.8 || ^2.0`

## [1.3.1] - 2025-05-16

### Fixed

- Do not rely on admin screen only available function `is_plugin_active_for_network()`

## [1.3.0] - 2025-05-16

### Added

- Add function `get_plugin_state()` as alternative to `is_plugin_active()` which isn't always available

### Changed

- Autoload functions file if package is installed using Composer

## [1.2.0] - 2025-02-04

### Added

- Added function to supress certain doing\_it\_wrong errors

## [1.1.0] - 2024-02-14

### Added

- Added function to stop reporting deprecation notices

## [1.0.1] - 2023-11-07

### Changed

- Require stable version of achttienvijftien/building-techniques (^1.0)

[unreleased]: https://github.com/achttienvijftien/wp-extras/compare/1.3.3...main
[1.3.3]: https://github.com/achttienvijftien/wp-extras/compare/1.3.2...1.3.3
[1.3.2]: https://github.com/achttienvijftien/wp-extras/compare/1.3.1...1.3.2

[1.3.1]: https://github.com/achttienvijftien/wp-extras/compare/1.3.0...1.3.1

[1.3.0]: https://github.com/achttienvijftien/wp-extras/compare/1.2.0...1.3.0

[1.2.0]: https://github.com/achttienvijftien/wp-extras/compare/1.1.0...1.2.0

[1.1.0]: https://github.com/achttienvijftien/wp-extras/compare/1.0.1...1.1.0

[1.0.1]: https://github.com/achttienvijftien/wp-extras/compare/1.0.0...1.0.1
