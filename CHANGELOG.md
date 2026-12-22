# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.1.2](https://github.com/AlixANNERAUD/battery-percent/compare/v2.1.1...v2.1.2) - 2026-12-22

### Documentation

- link the project page ([#21](https://github.com/AlixANNERAUD/battery-percent/pull/21))

## [2.1.1](https://github.com/AlixANNERAUD/battery-percent/compare/v2.1.0...v2.1.1) - 2026-11-14

### Miscellaneous

- track the dependencies in nanobom and show their badge ([#17](https://github.com/AlixANNERAUD/battery-percent/pull/17))
- *(deps)* bump cc from 1.10.0 to 1.11.1 in the cargo group across 1 directory ([#16](https://github.com/AlixANNERAUD/battery-percent/pull/16))

## [2.1.0](https://github.com/AlixANNERAUD/battery-percent/compare/v2.0.2...v2.1.0) - 2026-10-15

### Added

- add a display stabilizer ([#8](https://github.com/AlixANNERAUD/battery-percent/pull/8))

## [2.0.2](https://github.com/AlixANNERAUD/battery-percent/compare/v2.0.1...v2.0.2) - 2026-10-15

### Documentation

- document the c and rust api ([#7](https://github.com/AlixANNERAUD/battery-percent/pull/7))

### Miscellaneous

- upload coverage to codecov ([#5](https://github.com/AlixANNERAUD/battery-percent/pull/5))

## [2.0.1](https://github.com/AlixANNERAUD/battery-percent/compare/v2.0.0...v2.0.1) - 2026-10-15

### Documentation

- make the readme and package metadata attractive for new users
- clean up the 2.0.0 changelog entry

## [2.0.0](https://github.com/AlixANNERAUD/battery-percent/releases/tag/v2.0.0) - 2026-10-15

Renamed from Battery Library: the package is now `battery-percent` on PlatformIO and crates.io.

### Added

- Hardware-agnostic plain C99 core: the caller provides a voltage in millivolts and gets a charge percentage.
- Sourced discharge curves with interpolation for LiPo, Li-ion 18650, LiFePO4, NiMH and alkaline cells.
- Custom curves, multi-cell series packs, raw ADC to millivolts conversion with a voltage divider, and an integer
  moving average filter.
- `no_std` Rust crate on crates.io wrapping the C core.
- PlatformIO support for any platform and framework, and a CMake target.

### Changed

- Header renamed to `battery_percent.h`, with every symbol prefixed by `battery_percent_`.

### Removed

- The Arduino `Battery_Class` API and its linear mapping between a minimum and a maximum voltage.

## [1.0.3] - 2023-06-04

- Remove log messages.

## [1.0.2] - 2023-06-04

- Increase precision of measurements (changing calculation methods).

## [1.0.1] - 2021-05-21

- Increase precision of measurements (changing calculation methods).

## [1.0.0] - 2021-04-15

- Initial version.

