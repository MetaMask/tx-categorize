# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [3.0.0]

### Uncategorized

- Chore/remove legacy versions & add crowdin ([#64](https://github.com/MetaMask/tx-categorize/pull/64))

### Removed

- **BREAKING:** Removed the legacy categorizers `determineTransactionMetadata` (V1), `determineTransactionMetadataV2`, `determineTransactionMetadataV3` and `determineTransactionMetadataV5`. Use `determineTransactionMetadataV6`.

- **BREAKING:** Removed the V1 translations and their i18next helpers (`initializeI18next`, `t`, `fallbackLng`, `isI18nextInitialized`, `resetI18next`, `createI18nInstance`). Use `initializeI18nextV2` and `tV2`. `Language` is still exported.

- **BREAKING:** Removed the per-chain schema exports (`getSchemaByChainId`, the `txSchemas` per-chain files and `txSchemas.json`) and the `bloom-filters` dependency. Legacy V2/V3 schema lookups did not work correctly before this change.

## [2.1.5]

### Changed

- chore/fixes and docs update ([#62](https://github.com/MetaMask/tx-categorize/pull/62))
- feat: label MetaMask subscription payments and refunds ([#61](https://github.com/MetaMask/tx-categorize/pull/61))

## [2.1.4]

### Fixed

- fix: i18n pkg vuln ([#57](https://github.com/MetaMask/tx-categorize/pull/57))

## [2.1.3]

### Changed

- chore: increase uniswap coverage ([#54](https://github.com/MetaMask/tx-categorize/pull/54))

## [2.1.2]

### Added

- feat: Improve Aave categorization coverage across networks and protocol versions ([#51](https://github.com/MetaMask/tx-categorize/pull/51))
- feat: support 7702 authorized txs ([#50](https://github.com/MetaMask/tx-categorize/pull/50))

## [2.1.1]

### Added

- feat: improve coverage of swaps/bridge ([#47](https://github.com/MetaMask/tx-categorize/pull/47))

### Changed

- feat: remove spender in approval readable label ([#48](https://github.com/MetaMask/tx-categorize/pull/48))

## [2.1.0]

### Added

- feat: solves issue with short readable label field by excluding amounts in readable ([#45](https://github.com/MetaMask/tx-categorize/pull/45))

### Fixed

- Fix: Bridge Txs ([#44](https://github.com/MetaMask/tx-categorize/pull/44))

## [2.0.3]

### Fixed

- fix: proper handling of partially-identified txs to 'unidentified' ([#42](https://github.com/MetaMask/tx-categorize/pull/42))
- fix: spend approval txs labels ([#41](https://github.com/MetaMask/tx-categorize/pull/41))

## [2.0.2]

### Added

- feat: balancer stake ([#39](https://github.com/MetaMask/tx-categorize/pull/39))
- feat: metamaskstake stake ([#37](https://github.com/MetaMask/tx-categorize/pull/37))
- feat: convex claim ([#35](https://github.com/MetaMask/tx-categorize/pull/35))
- feat: aave stake label ([#34](https://github.com/MetaMask/tx-categorize/pull/34))
- feat: curve deposit ([#33](https://github.com/MetaMask/tx-categorize/pull/33))

## [2.0.1]

### Added

- Added claim bonus txs ([#31](https://github.com/MetaMask/tx-categorize/pull/31))
- Increase test coverage ([#29](https://github.com/MetaMask/tx-categorize/pull/29))

### Changed

- Improvements for standard txs ([#30](https://github.com/MetaMask/tx-categorize/pull/30))

## [1.0.0]

### Added

- APIPLAT-2189 - Interpolation for asset symbol/quantity readable labels ([#22](https://github.com/MetaMask/tx-categorize/pull/22))
- Add uniswap v4 position manager addresses ([#20](https://github.com/MetaMask/tx-categorize/pull/20))
- Record and replay tx-categorize API fixtures with nock ([#21](https://github.com/MetaMask/tx-categorize/pull/21))

## [0.1.0]

### Added

- Initial release of @metamask/tx-categorize
- Transaction categorization engine supporting multiple EVM chains
- Bloom filter optimization for efficient method ID and topic lookups
- Support for 15+ blockchain networks (Ethereum, Polygon, Arbitrum, Optimism, etc.)
- Multi-language localization support (15 languages)
- Comprehensive transaction schemas including DeFi, NFT, and token operations
- Heuristic-based fallback categorization

### Fixed

- Fix changelog and version: update changelog formatting and synchronize version numbers for release notes

[Unreleased]: https://github.com/MetaMask/tx-categorize/compare/v3.0.0...HEAD
[3.0.0]: https://github.com/MetaMask/tx-categorize/compare/v2.1.5...v3.0.0
[2.1.5]: https://github.com/MetaMask/tx-categorize/compare/v2.1.4...v2.1.5
[2.1.4]: https://github.com/MetaMask/tx-categorize/compare/v2.1.3...v2.1.4
[2.1.3]: https://github.com/MetaMask/tx-categorize/compare/v2.1.2...v2.1.3
[2.1.2]: https://github.com/MetaMask/tx-categorize/compare/v2.1.1...v2.1.2
[2.1.1]: https://github.com/MetaMask/tx-categorize/compare/v2.1.0...v2.1.1
[2.1.0]: https://github.com/MetaMask/tx-categorize/compare/v2.0.3...v2.1.0
[2.0.3]: https://github.com/MetaMask/tx-categorize/compare/v2.0.2...v2.0.3
[2.0.2]: https://github.com/MetaMask/tx-categorize/compare/v2.0.1...v2.0.2
[2.0.1]: https://github.com/MetaMask/tx-categorize/compare/v1.0.0...v2.0.1
[1.0.0]: https://github.com/MetaMask/tx-categorize/compare/v0.1.0...v1.0.0
[0.1.0]: https://github.com/MetaMask/tx-categorize/releases/tag/v0.1.0
