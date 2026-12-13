# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.5.1](https://github.com/cramt/thevenin/compare/cirq-ir-v0.5.0...cirq-ir-v0.5.1) - 2026-12-13

### Other

- run jobs through the flake devShell; fix clippy 1.100 lints

## [0.1.0](https://github.com/cramt/thevenin/releases/tag/cirq-ir-v0.1.0) - 2026-04-26

### Added

- add module hierarchy, control blocks, and code "lang" syntax
- add coupled_line block syntax and expand test coverage
- add user-defined functions and initial conditions (gaps 3.4, 3.6)
- add behavioral source support (gap 2.2)
- add save targets support (gap 3.2)
- add simulation options and temperature support (gaps 3.1, 3.3)
- close all Tier 1 gaps and key Tier 2/3 gaps (run 09 batch 1)
- scaffold Cirq language, grammar, IR crates, and spec

### Fixed

- add version fields to all path deps and enable publishing
- close medium pipeline gaps (M1-M5, M9)
