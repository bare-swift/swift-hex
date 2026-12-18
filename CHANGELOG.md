# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Changed
- Minimum toolchain raised to Swift 6.4 (`swift-tools-version: 6.4`), per [RFC-0044](https://github.com/bare-swift/bare-swift/blob/main/rfcs/0044-swift-6.4-toolchain-floor.md). CI now builds and tests on Swift 6.4 on macOS and Linux. No source or API changes.

## [0.1.0] - 2026-05-05

### Added
- `Hex.encode(_:)`, `Hex.encodeUppercase(_:)` — produce lowercase / uppercase hex strings from `some Sequence<UInt8>`.
- `Hex.decode(_:)` — case-insensitive hex decoding with typed throws (`HexError`).
- `Hex.ConstantTime.encode(_:)` and `Hex.ConstantTime.decode(_:)` — variants suitable for crypto contexts; processes the full input before reporting errors (no early exit on first invalid character).
- `HexError` — typed error enum (`oddLength`, `invalidCharacter`).
- DocC documentation, full README example, NOTICE crediting upstream `hex` and `base16ct` Rust crates.
