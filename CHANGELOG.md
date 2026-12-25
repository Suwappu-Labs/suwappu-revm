# Changelog

## suwappu-revm

### [Unreleased] 0.3.0

Merges upstream `monad-revm` v0.8.0 (`revm` 34 to 43). The default hardfork stays `MonadNine`;
upstream moved its default to `MonadTen`. `MonadSpecId` is now an alias of `MonadHardfork`.

Two upstream fixes newer than v0.8.0 are included: the block reward no longer overflows `u128`
(`8ca4e28`), and an EIP-7702 account that delegates to a precompile runs as empty code (`42d2cc5`).
v0.8.0 alone runs the precompile there. This fork never did, so the second one changes nothing for it.

#### Execution changes under the default hardfork

These change gas or results for transactions on `MonadNine` (and `MonadEight` where the rule applies),
so nodes of one network must move to this version together. Except for `0x0101`, each comes from
upstream's emulation of the Monad client; Monad's own rules for `MonadNine` did not change.

- `0x0101` gives the FIPS 204 answer on every CPU. Hosts with AVX2 used to accept some
  non-conforming signatures and reject some valid ones (RUSTSEC-2026-0586).
- `P256VERIFY` (`0x0100`) costs 6,900 gas instead of 3,450.
- A transaction whose sender can pay the gas but not the value is now included and fails. It used
  to be refused before inclusion.
- A transaction whose sender can pay gas limit x effective gas price, but not gas limit x max fee,
  is now included and runs normally. It used to be refused before inclusion.
- `CREATE` and `CREATE2` halt when run in an EIP-7702 delegated account.
- A call to an EIP-7702 account that delegates to the staking or reserve-balance precompile now
  reverts and consumes the call's gas. It used to succeed and do nothing.
- A rejected staking call consumes its gas.
- The block beneficiary's reward no longer overflows `u128`.

#### Opt-in with `MonadTen`

- MIP-8 page-level storage warming and `SSTORE` gas.
- `0x0101` charges 6 gas per 32-byte word of message on top of the 12,000 base (the EIP-8355
  formula). Without it, hashing an 8 MiB message costs the caller the same as a 32-byte one, and
  one 30M-gas transaction can hold a node for over half a minute.

## monad-revm (upstream)

Notable changes beginning with `monad-revm` 0.5.0 are documented in this file.

## [Unreleased]

### Fixed

- Execute empty code without precompile gas charges when EIP-7702 delegates to an Ethereum
  precompile, including top-level calls, all CALL instructions, and custom precompile providers.

## [0.8.0] - 2026-09-09

### Changed

- Updated the public integration surface from `revm` 42.0.1 and `revm-interpreter` 42.0.0 to
  version 43.0.0 of both crates. Downstream crates must update their REVM types in lockstep
  because types from REVM 42 and 43 are not interchangeable.
- Updated the compatibility table, installation examples, and immutable release references
  for `monad-revm` 0.8.0.

## [0.7.0] - 2026-08-25

### Added

- Added the `MonadTen` hardfork with MIP-8 page-level storage warming and SSTORE gas accounting,
  including call-frame rollback and EIP-2930 access-list behavior.
- Scheduled `MonadTen` on mainnet for 2026-09-02 14:30 UTC.
- Scheduled `MonadTen` on testnet for 2026-08-12 14:30 UTC.

### Changed

- Changed the default Monad hardfork from `MonadNine` to `MonadTen`; chain-aware execution still
  resolves the active hardfork from the configured network timestamp.
- Moved `MonadNext` after `MonadTen` in hardfork ordering; both remain unscheduled and use Osaka
  as their Ethereum foundation.
- Preserved the full Monad hardfork identity across nested frames when multiple Monad hardforks
  map to the same Ethereum runtime spec.

## [0.6.0] - 2026-08-14

### Added

- Added transaction-level regressions for exact-once fee and nonce accounting, reserve tracking
  across the initial value transfer, and delegated native-precompile calls created by an EIP-7702
  authorization in the same transaction.
- Expanded CI across the complete feature surface, including `serde` and `memory_limit` on a
  bare-metal `no_std` target, and added a crate publication dry run for pull requests.

### Changed

- Updated the public integration surface from REVM 41 to `revm` 42.0.1 and
  `revm-interpreter` 42.0.0. Downstream crates must update their REVM types in lockstep because
  types from REVM 41 and 42 are not interchangeable.
- Adopted REVM 42's validation, transaction-level `GasTracker`, runtime checkpoint, and fallible
  refund lifecycle while retaining Monad's full gas-limit charging and zero-refund behavior.
- Delegated initial frame construction to REVM so memory, EIP-7702, checkpoint, and runtime
  out-of-gas behavior continue to follow upstream changes. Monad now applies only its required
  delegated native-precompile address selection after upstream frame construction.
- Added the REVM 42 configuration surface while keeping Amsterdam EIP-2780 and EIP-8037 disabled
  for `MonadEight`, `MonadNine`, and `MonadNext`.

### Fixed

- Kept Monad caller fee deduction and call nonce advancement in the single REVM 42 validation
  hook, avoiding duplicate accounting during pre-execution.
- Preserved rejection of EIP-7702 delegated calls into the staking and reserve-balance
  precompiles, including delegations installed by the current transaction.
- Initialized reserve-balance tracking after authorization processing and before the initial
  value transfer, so same-transaction sender delegation and the transfer are both observed.
- Updated reserve-tracker rollback bookkeeping for REVM 42's expanded code-change journal entry.

## [0.5.1] - 2026-08-06

### Changed

- Restored the MIT license used through `0.4.0`. The `0.5.0` crates.io release remains available
  under GPL-3.0-only according to its published package metadata.

### Fixed

- Made staking validator-set bit operations portable to 32-bit targets by using a
  target-sized, bounded shift count.
- Added bare-metal CI coverage for the default `no_std` library configuration and the
  `memory_limit` feature.

## [0.5.0] - 2026-08-06

### Added

- Added mainnet and testnet hardfork schedule lookup for `MonadEight` and `MonadNine`.
- Added `no_std` support when the default `std` feature is disabled.

### Changed

- Relicensed the crate from MIT to GPL-3.0-only, matching the Monad repository.
- Updated the public integration surface to REVM 41.
- Selected Monad instructions, precompiles, warm addresses, and memory limits for each call frame.
- Enforced MonadNine's 8 MiB pooled memory cap against configured execution limits.
- Preserved and rebased reserve-balance tracking for synthetic transactions and replacement state.

### Fixed

- Restored the parent frame's Monad behavior after nested calls and immediate precompile results.
- Reverted preserved reserve-balance tracker mutations when synthetic execution fails.

[0.8.0]: https://github.com/category-labs/monad-revm/compare/v0.7.0...v0.8.0
[0.7.0]: https://github.com/category-labs/monad-revm/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/category-labs/monad-revm/compare/v0.5.1...v0.6.0
[0.5.1]: https://github.com/category-labs/monad-revm/compare/v0.5.0...v0.5.1
[0.5.0]: https://github.com/category-labs/monad-revm/compare/v0.4.0...v0.5.0
