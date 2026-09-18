# Suwappu REVM

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

> **Status: pre-production.** This code has **not** undergone a third-party
> security audit. The bundled `suwappu-node` is a development node only.
> See [SECURITY.md](SECURITY.md) for the disclosure policy.

`suwappu-revm` is the execution layer of the Suwappu-DAG chain: a fork of
[revm](https://github.com/bluealloy/revm) that layers Suwappu's post-quantum
bridge verifier on top of Monad's execution semantics.

## Lineage: what is inherited, what is ours

We build on open lineage deliberately — the same way Tempo and Arc build on
Reth/REVM — and keep upstream naming (`Monad*` types) where behavior is
unchanged, so diffs against upstream stay reviewable.

| Layer | Origin | What it provides |
|-------|--------|------------------|
| [revm](https://github.com/bluealloy/revm) v34 | upstream | Core EVM interpreter (Osaka) |
| Monad execution semantics | [monad-revm](https://github.com/category-labs/monad-revm) lineage | Gas repricing, no refunds, 128KB code limit, staking precompile (`0x1000`), reserve balance (`0x1001`) |
| **Suwappu additions** | this repo | ML-DSA-65 (FIPS 204) verify precompile (`0x0101`), BLAKE3 precompile (`0x0102`), the post-quantum bridge verifier path, and `suwappu-node` (dev JSON-RPC node) |

## EVM Compatibility

| Component | Version |
|-----------|---------|
| **revm** | v34.0.0 |
| **Monad spec** | `MONAD_NINE` (Osaka-compatible with Monad-specific exclusions) |

## Monad-inherited execution semantics

### Gas model

Monad uses a different cold-access model and no gas refunds.

| Access Type | Ethereum | Monad |
|-------------|----------|-------|
| Cold storage (`SLOAD`) | 2,100 | 8,100 |
| Cold account (`BALANCE`, `EXTCODE*`, `CALL*`) | 2,600 | 10,100 |
| Warm access | 100 | 100 |

### Repriced precompiles

| Precompile | Address | Ethereum | Monad | Multiplier |
|------------|---------|----------|-------|------------|
| `ecRecover` | `0x01` | 3,000 | 6,000 | 2x |
| `ecAdd` | `0x06` | 150 | 300 | 2x |
| `ecMul` | `0x07` | 6,000 | 30,000 | 5x |
| `ecPairing` | `0x08` | 45,000 + 34,000/pt | 225,000 + 170,000/pt | 5x |
| `blake2f` | `0x09` | rounds × 1 | rounds × 2 | 2x |
| KZG point evaluation | `0x0a` | 50,000 | 200,000 | 4x |

### Bytecode and transaction rules

| Rule | Ethereum | Monad |
|------|----------|-------|
| Runtime bytecode limit | 24KB | 128KB |
| Initcode limit | 48KB | 256KB |
| EIP-4844 blob tx | Supported | Rejected (`Eip4844NotSupported`) |

## Staking Precompile (`0x1000`)

### Design overview

Monad staking uses three validator sets and two reward views to keep consensus transitions deterministic:

- `execution` set: real-time set updated by delegation/undelegation.
- `consensus` set: top validators selected at snapshot time.
- `snapshot` set: previous consensus image used during boundary-period rewards.

Validator state is split into:

- Execution state (`stake`, `commission`, `accumulated_reward_per_token`, flags, unclaimed rewards, keys/auth).
- Epoch views (`consensus` / `snapshot` stake+commission) used by reward paths.

Delegator state tracks active stake, pending stake windows (`delta_stake`, `next_delta_stake`), reward cursor (`accRewardPerToken`), and linked-list pointers used by `getDelegations` / `getDelegators` pagination.

### Epoch lifecycle

1. `syscallReward(blockAuthor)` distributes the per-block reward to the active validator pool.
2. `syscallSnapshot()` enters boundary mode, copies consensus to snapshot, rebuilds consensus from execution sorted by stake.
3. `syscallOnEpochChange(newEpoch)` finalizes the transition, updates epoch, and clears boundary mode.

`blockAuthor -> validatorId` resolution is via `ValIdSecp` mapping; rewards use consensus view outside boundary and snapshot view during boundary.

### Reward accounting

Pool rewards use an accumulator model:

- `acc += reward * UNIT_BIAS / active_stake`
- Delegator rewards are computed from accumulator deltas.
- Undelegation creates a `WithdrawalRequest` with an accumulator snapshot.
- `(epoch, validator)` accumulator snapshots are reference-counted to support delayed withdrawals and epoch-window correctness.

- `ACTIVE_VALIDATOR_STAKE = 10_000_000 MON`
- `MIN_AUTH_ADDRESS_STAKE = 100_000 MON`
- `WITHDRAWAL_DELAY = 1 epoch`
- `MIN_EXTERNAL_REWARD = 1e9`, `MAX_EXTERNAL_REWARD = 1e25`
- `ACTIVE_VALSET_SIZE = 200`

See implementation constants in `src/staking/constants.rs`.

### Staking API surface in `suwappu-revm`

### Read methods

| Method | Selector | Gas |
|--------|----------|-----|
| `getEpoch()` | `0x757991a8` | `200` |
| `getProposerValId()` | `0xfbacb0be` | `100` |
| `getValidator(uint64)` | `0x2b6d639a` | `97,200` |
| `getDelegator(uint64,address)` | `0x573c1ce0` | `184,900` |
| `getWithdrawalRequest(uint64,address,uint8)` | `0x56fa2045` | `24,300` |
| `getConsensusValidatorSet(uint32)` | `0xfb29b729` | `814,000` |
| `getSnapshotValidatorSet(uint32)` | `0xde66a368` | `814,000` |
| `getExecutionValidatorSet(uint32)` | `0x7cb074df` | `814,000` |
| `getDelegations(address,uint64)` | `0x4fd66050` | `814,000` |
| `getDelegators(uint64,address)` | `0xa0843a26` | `814,000` |

### User write methods

| Method | Selector | Gas | Payable |
|--------|----------|-----|---------|
| `addValidator(bytes,bytes,bytes)` | `0xf145204c` | `505,125` | Yes |
| `delegate(uint64)` | `0x84994fec` | `260,850` | Yes |
| `undelegate(uint64,uint256,uint8)` | `0x5cf41514` | `147,750` | No |
| `withdraw(uint64,uint8)` | `0xaed2ee73` | `68,675` | No |
| `compound(uint64)` | `0xb34fea67` | `289,325` | No |
| `claimRewards(uint64)` | `0xa76e2ca5` | `155,375` | No |
| `changeCommission(uint64,uint256)` | `0x9bdcc3c8` | `39,475` | No |
| `externalReward(uint64)` | `0xe4b3303b` | `66,575` | Yes |

### Syscalls

| Method | Selector | Gas | Caller requirement |
|--------|----------|-----|--------------------|
| `syscallReward(address)` | `0x791bdcf3` | `100,000` | `SYSTEM_ADDRESS` |
| `syscallSnapshot()` | `0x157eeb21` | `500,000` | `SYSTEM_ADDRESS` |
| `syscallOnEpochChange(uint64)` | `0x1d4e9f02` | `50,000` | `SYSTEM_ADDRESS` |

### Execution semantics

- Only direct `CALL` is accepted. `DELEGATECALL`, `CALLCODE`, and `STATICCALL` are rejected.
- Unknown/short selectors route to fallback (`"method not supported"`, 40k fallback cost).
- Read path is dispatch-first for payability, matching C++ behavior (unknown selector fallback bypasses payability guard).
- `getDelegator` is intentionally treated as a write selector in canonical execution because it settles delegator state via `pull_delegator_up_to_date`.

### Important parity note

`suwappu-revm` tracks the canonical Monad C++ staking behavior closely, but there are explicit implementation notes to keep in mind:

- `addValidator` currently skips signature verification and uses simplified key-to-address derivation in `write.rs`. This is intentional in the current implementation and should be considered when writing integration tests.

### How staking is implemented in `suwappu-revm`

Core modules:

- `src/staking/mod.rs`: top-level precompile dispatcher (`run_staking_precompile`) and read handlers.
- `src/staking/write.rs`: all user write handlers + syscall handlers + selector/payability logic.
- `src/staking/storage.rs`: exact storage key derivation for all staking namespaces.
- `src/staking/types.rs`: validator/delegator/withdrawal/list node types.
- `src/staking/interface.rs`: ABI definitions and selectors.
- `src/staking/constants.rs`: gas-independent staking constants.

Block lifecycle helpers:

- `src/api/block.rs` exposes `apply_syscall_reward`, `apply_syscall_snapshot`, `apply_syscall_on_epoch_change`, and `apply_epoch_boundary`.
- `syscallReward` supports extended calldata (`selector + blockAuthor + reward`) for `SystemCallEvm` environments that cannot attach `msg.value` to system calls.

Reader integration path:

- `run_staking_with_reader(...)` supports environments that do not expose full `ContextTr`, and is used by `alloy-monad-evm` integration.

## Reserve Balance Precompile (`0x1001`)

### Activation

- Active on `MonadNine` and above.
- Exposes reserve-balance state during transaction execution.

### Solidity interface

```solidity
interface IReserveBalance {
    function dippedIntoReserve() external returns (bool);
}
```

- Selector: `0x3a61584e`
- Gas: `100`

### Semantics

- Returns `true` when the current transaction state would violate Monad reserve-balance rules if execution ended at that point.
- Intended for contracts that want to recover, branch, or revert early before transaction end.

### Call restrictions

- Only direct `CALL` is accepted.
- `STATICCALL`, `DELEGATECALL`, and `CALLCODE` are rejected.
- Calldata must be exactly the 4-byte selector.
- Nonzero `msg.value` is rejected.

Error behavior matches the canonical Monad implementation:

- Unknown or short selector: `"method not supported"`
- Nonzero value: `"value is nonzero"`
- Extra calldata beyond the selector: `"input is invalid"`

## Suwappu bridge: destination PQ verifier

`suwappu-revm` is the Suwappu-DAG EVM fork. In addition to the Monad-inherited
execution semantics documented above, it registers two Suwappu-specific
precompiles that are the destination-side verifier for the Suwappu cross-chain
bridge:

| Address | Precompile | Purpose |
|---------|-----------|---------|
| `0x0101` | ML-DSA-65 verify (FIPS 204) | Verify each validator's bridge-header attestation signature |
| `0x0102` | BLAKE3 hash | Recompute the 148-byte header preimage digest on-chain |

### How it fits into the bridge

The Suwappu bridge moves value from a source chain to a destination chain via
validator-quorum side-attestations:

1. On the source chain (suwappu-dag): each validator signs a `HeaderAttestation`
   over `BLAKE3(HEADER_DOMAIN || networkId || oracle || blockNumber || stateRoot)`.
2. An off-chain relayer (liveness-trusted, cannot forge) collects attestations
   until it holds a set whose stake exceeds the on-chain **>2/3** threshold.
3. The relayer calls `SuwappuDagQuorumHeaderOracle.submitHeader`, which uses
   `0x0102` to recompute the digest and `0x0101` to verify each ML-DSA-65
   signature. Signers whose stake collectively exceed the threshold finalize
   the header; otherwise the call reverts with `BelowQuorum`.

### Trust model

This is the **only configuration that is both trust-minimized AND
post-quantum**:

- The ML-DSA-65 (FIPS 204) signatures are verified natively via the `0x0101`
  precompile — no SNARK wrapper, no scheme substitution. This is genuinely
  post-quantum sound.
- Safety rests on an honest **>2/3-stake** quorum of Suwappu-DAG validators. The
  relayer cannot forge; it is liveness-trusted only.

For comparison, the other verifier backends available on the Suwappu bridge are
**NOT post-quantum**: BLS aggregate on stock EVMs (classical, exception zone)
and hash-based PQ proof (in research, no deployed implementation).

### The `pq_header_oracle_e2e` test

`crates/suwappu-revm/tests/pq_header_oracle_e2e.rs` is the load-bearing proof
that this path is real and non-vacuous:

- Deploys real `SuwappuDagValidatorRegistry` + `SuwappuDagQuorumHeaderOracle` Solidity
  contracts inside `suwappu-revm`.
- Generates real ML-DSA-65 keypairs, signs a real 148-byte header digest.
- Submits 3-of-4 honest signatures (300 stake >= 267 threshold): `submitHeader`
  succeeds and `headerStateRoot` is written — **ACCEPT FINALIZES**.
- One-byte-flipped signature drops that signer's stake (200 < 267): reverts
  with `BelowQuorum(200, 267)` — **TAMPERED SIG REJECTED**.
- 1-of-4 sigs (100 < 267): reverts with `BelowQuorum(100, 267)` — **SUB-QUORUM
  REVERTS**.

A green run on the accept path proves `0x0101` is present, returns `0x01` for a
genuine ML-DSA-65 signature, and `0x0102` produces a digest matching the
off-chain BLAKE3. If either precompile were missing or empty, every
`submitHeader` would revert and the accept anchor would fail.

### Flow

```mermaid
flowchart LR
    Relayer["Off-chain relayer\n(liveness-trusted,\ncannot forge)"] --> Oracle["SuwappuDagQuorumHeaderOracle\nsubmitHeader(blockNumber,\nstateRoot, epoch,\npubkeys[], sigs[])"]
    Oracle --> B3["0x0102 BLAKE3\nrecompute 148-byte preimage\n-> 32-byte digest"]
    B3 --> MLDSA["0x0101 ML-DSA-65\nverify each sig\n(FIPS 204, native)"]
    MLDSA --> Quorum{">2/3 stake\nverified?"}
    Quorum -->|"yes -- accept"| Finalize["headerStateRoot[chainId][blockNumber]\n= stateRoot\n(finalized)"]
    Quorum -->|"no -- revert"| Reject["BelowQuorum revert\n(no state written)"]
```

---

## Installation

Add to your `Cargo.toml`:

```toml
[dependencies]
suwappu-revm = { git = "https://github.com/Suwappu-Labs/suwappu-revm", branch = "main" }
```

The crate is not yet published to crates.io. Note that the ML-DSA-65 verifier
is pulled from a pinned git tag on `Suwappu-Labs/suwappu-dag`; building
requires access to that repository (see `crates/suwappu-revm/Cargo.toml`).

## Usage

### Basic example

```rust
use suwappu_revm::{MonadBuilder, DefaultMonad};
use revm::{
    context::{Context, TxEnv},
    database::InMemoryDB,
    ExecuteEvm,
};

let ctx = Context::monad();
let mut evm = ctx.build_monad();

let tx = TxEnv::builder()
    .caller(caller_address)
    .to(contract_address)
    .value(U256::from(1000))
    .gas_limit(100_000)
    .gas_price(1_000_000_000)
    .build_fill();

let result = evm.transact(tx).expect("Transaction failed");
```

### With inspector

```rust
use suwappu_revm::{MonadBuilder, DefaultMonad};
use revm::{context::Context, inspector::NoOpInspector};

let ctx = Context::monad();
let mut evm = ctx.build_monad_with_inspector(NoOpInspector {});
```

### With custom database

```rust
use suwappu_revm::{MonadBuilder, DefaultMonad};
use revm::context::Context;

let db = MyCustomDatabase::new();
let ctx = Context::monad().with_db(db);
let mut evm = ctx.build_monad();
```

## Architecture

```text
suwappu-revm/
├── crates/
│   ├── suwappu-revm/          # the EVM library
│   │   └── src/
│   │       ├── lib.rs
│   │       ├── spec.rs
│   │       ├── cfg.rs
│   │       ├── chain.rs
│   │       ├── handler.rs
│   │       ├── instructions.rs
│   │       ├── journal.rs
│   │       ├── precompiles.rs  # incl. 0x0101 ML-DSA-65, 0x0102 BLAKE3
│   │       ├── evm.rs
│   │       ├── api/            # builder, block lifecycle, exec helpers
│   │       ├── memory/
│   │       ├── reserve_balance/
│   │       └── staking/
│   └── suwappu-node/          # dev-only JSON-RPC node (see its README)
└── Cargo.toml
```

The Rust API keeps upstream `Monad*` type names (`MonadBuilder`,
`Context::monad()`, `MonadEvm`, …) where behavior matches the Monad lineage;
only Suwappu-specific additions introduce new names.

## Feature flags

- `serde`: Enable serialization for `MonadSpecId`.
- `alloy-evm`: Enable integration with `alloy_evm::precompiles::PrecompilesMap`.

## References (upstream lineage)

The Monad-inherited semantics are documented upstream; these are the
canonical references for the behavior this fork tracks:

- [Monad opcode pricing](https://docs.monad.xyz/developer-essentials/opcode-pricing)
- [Monad precompiles](https://docs.monad.xyz/developer-essentials/precompiles)
- [Monad staking precompile docs](https://docs.monad.xyz/developer-essentials/staking/staking-precompile)
- Upstream ecosystem integrations for the Monad lineage:
  [`alloy-monad-evm`](https://github.com/category-labs/alloy-monad-evm),
  [`monad-foundry`](https://github.com/category-labs/foundry/tree/monad).
  These target `monad-revm`, not this fork; the `run_staking_with_reader`
  integration path exists for such environments.

## Supply chain / Security

`suwappu-revm` is a fork of upstream [revm](https://github.com/bluealloy/revm) and
pulls in the broader revm/alloy dependency tree, so its supply chain is large by
design. To make that surface auditable, this repository ships supply-chain tooling.

### Software Bill of Materials (SBOM)

A CycloneDX SBOM for the full Cargo workspace is committed at:

```
sbom/suwappu-revm.cdx.json
```

- Format: CycloneDX 1.5 (`bomFormat: CycloneDX`), JSON.
- Generated with [`cargo-cyclonedx`](https://github.com/CycloneDX/cyclonedx-rust-cargo)
  from `Cargo.lock` (the per-member SBOMs for the `suwappu-revm` and `suwappu-node`
  crates are merged and de-duplicated by package URL).
- Covers every resolved crate in the dependency graph, with
  `pkg:cargo/<name>@<version>` package URLs. Upstream revm and alloy crates appear
  in the SBOM — that is expected for a fork.

The `.github/workflows/sbom.yml` workflow regenerates the SBOM and attaches it as a
release asset on every published GitHub Release (and on manual dispatch).

### OpenSSF Scorecard

`.github/workflows/scorecard.yml` runs the [OpenSSF Scorecard](https://github.com/ossf/scorecard)
checks weekly and on pushes to the default branch. Results are uploaded to the
repository's Security tab as SARIF; they are **not** published to the public OpenSSF
API (`publish_results: false`), so there is no public Scorecard badge.

### Notes

- All third-party GitHub Actions in these workflows are pinned to full commit SHAs.
- Actions billing is currently disabled on this repository, so the workflows are
  staged and will run once billing is enabled. The committed SBOM provides the
  artifact in the meantime.
- These are tooling and inventory aids only. This project has **not** undergone a
  third-party security audit and makes no SOC 2 or other compliance claims.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Security issues go through
[SECURITY.md](SECURITY.md), not the public issue tracker.

## License

This project is licensed under the [MIT License](LICENSE), the same license
as upstream revm.

Unless you explicitly state otherwise, any contribution intentionally submitted for inclusion in these crates by you, shall be licensed as above, without any additional terms or conditions.
