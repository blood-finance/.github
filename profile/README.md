<div align="center">
  <img src="https://raw.githubusercontent.com/blood-finance/.github/main/assets/hero-banner.png" alt="Blood Finance — Deterministic, zero-capability financial infrastructure in Blood" width="100%" />
</div>

<p align="center">
  <strong>Deterministic ledgers, multi-venue matching engines, and payment-rail codecs in <a href="https://github.com/anomalyco/blood">Blood</a>.</strong><br />
  <em>Compile-time capability isolation (<code>caps: []</code>) · zero IEEE-754 floats · bit-for-bit deterministic replay.</em>
</p>

<p align="center">
  <a href="https://github.com/anomalyco/blood"><img src="https://img.shields.io/badge/Blood-0.0.28-dc2626?style=flat-square" alt="Blood 0.0.28" /></a>
  <img src="https://img.shields.io/badge/core%20libs-caps%3A%20%5B%5D-dc2626?style=flat-square" alt="caps: [] core libraries" />
  <a href="#full-repository-catalog"><img src="https://img.shields.io/badge/packages-29%20live-161b22?style=flat-square" alt="29 live packages" /></a>
  <a href="https://blood-finance.github.io"><img src="https://img.shields.io/badge/Live%20WASM%20Playground-blood--finance.github.io-238636?style=flat-square" alt="Live WASM Playground" /></a>
  <a href="https://github.com/blood-finance/.github/blob/main/LICENSE-MIT"><img src="https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-1f6feb?style=flat-square" alt="MIT OR Apache-2.0" /></a>
</p>

<p align="center">
  <a href="https://blood-finance.github.io">Live Browser WASM</a> ·
  <a href="#flagship-stack">Flagships</a> ·
  <a href="#replay-in-3-commands">Quickstart</a> ·
  <a href="#native--o3-benchmarks">Benchmarks</a> ·
  <a href="#why-blood">Why Blood?</a> ·
  <a href="#full-repository-catalog">All 29 Repositories</a> ·
  <a href="https://github.com/orgs/blood-finance/discussions">Discussions</a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/blood-finance/.github/main/assets/demo.gif" alt="Live terminal demo: blood-exchange Cash & Perp genesis replay and tigerblood 3-node VSR cluster VOPR fault simulation" width="100%" />
</p>

> [!WARNING]
> **Pre-alpha · Blood `0.0.28` · Unaudited.** Built for systems research, deterministic verification, and ecosystem benchmarking. Not audited — use synthetic data and no real funds.

## Flagship Stack

| Repository | What You Can Verify in 10 Seconds | Key Proof |
| :--- | :--- | :--- |
| **[`blood-evm`](https://github.com/blood-finance/blood-evm)** (`v0.2.0`) | Pure `caps: []` **Cancun Ethereum Virtual Machine** with **all 10 precompiles** (pure-Blood BN254 + EIP-4844 KZG), MPT state root, 665 KiB CLI & **165 KiB 0-import WASM** ([try live](https://blood-finance.github.io)) | **16,847/16,847 EEST v5.4.0 Cancun StateTests in ~2s** · `2.79×` faster BN254 pairing vs Rust `revm` · `1.16×` on 2.75M-gas loop |
| **[`blood-solvency`](https://github.com/blood-finance/blood-solvency)** | Pure `caps: []` **Maxwell Merkle Sum Tree Proof-of-Solvency** engine + `blood-ledger` bridge & **40.5 KiB 0-import WASM** fraud catcher ([try live](https://blood-finance.github.io)) | Catches 1-unit liability shave in ~100 µs · **`92.38%` mutants** |
| **[`blood-amm`](https://github.com/blood-finance/blood-amm)** | Pure `caps: []` **Uniswap v3 CLMM**, **Curve StableSwap** (`U512` Newton-Raphson), multi-hop router & **64.2 KiB 0-import WASM** | **`0.74×` faster than identical Rust `-O3`** on multi-tick CLMM swaps · **`91.90%` mutants** |
| **[`tigerblood`](https://github.com/blood-finance/tigerblood)** (`v0.3.0`) | TigerBeetle-inspired accounting server with `std.sys.Poll` multiplexing, `TGB2`/`TBPR` HMAC-SHA256 auth, and **live multi-node VSR TCP cluster** + `.vsr` checkpoints | Live 3-node TCP failover + 150 seeded VOPR runs · **`88.49%` mutants** |
| **[`blood-exchange`](https://github.com/blood-finance/blood-exchange)** | Integrated **Cash Equities** (OUCH → 2PC Ledger → CLOB → ITCH) & **Perpetual Futures** (SBE → Margin → CLOB → Funding → Liquidation) composing **7 `caps: []` deps** | Bit-for-bit genesis replay (`~1.14M orders/s` Cash) · `88.54%` mutants |
| **[`blood-ledger`](https://github.com/blood-finance/blood-ledger)** & **[`blood-orderbook`](https://github.com/blood-finance/blood-orderbook)** | Pure `caps: []` double-entry kernel (2-phase holds, WAL v2, 192-bit `WideSum`) + integer-tick price-time CLOB (`Limit`/`Market`/`IOC`/`FOK`/`PostOnly`/`STP`) | `92.99%` ledger / **`100.00%` orderbook** mutants |

## Replay in 3 Commands

```sh
git clone https://github.com/blood-finance/blood-exchange && cd blood-exchange
blood pkg lock && blood build blood_exchange.main --release -o ./blood-exchange
./blood-exchange demo both
```

Or run the 3-replica primary-crash simulation in [`tigerblood`](https://github.com/blood-finance/tigerblood):

```sh
git clone https://github.com/blood-finance/tigerblood && cd tigerblood
blood test -k 'Primary crash'
```

> If deterministic, capability-isolated financial infrastructure interests you, star **[`blood-evm`](https://github.com/blood-finance/blood-evm)**, **[`blood-exchange`](https://github.com/blood-finance/blood-exchange)**, **[`tigerblood`](https://github.com/blood-finance/tigerblood)**, or **[`blood-ledger`](https://github.com/blood-finance/blood-ledger)** to follow the build.

## Native `-O3` Benchmarks

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/blood-finance/.github/main/assets/benchmarks-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/blood-finance/.github/main/assets/benchmarks-light.svg" />
    <img src="https://raw.githubusercontent.com/blood-finance/.github/main/assets/benchmarks-dark.svg" alt="Native -O3 benchmarks across blood-sbe, blood-decimal, blood-ledger, blood-itch, and blood-exchange" width="100%" />
  </picture>
</p>

## Why Blood?

The entire [`blood-ledger` manifest](https://github.com/blood-finance/blood-ledger/blob/ee61c7648b0635b934e274fa99845c82bd66928b/package.blood#L1-L5) is five lines:

```blood
Package {
    name: "blood_ledger"
    version: "0.1.0"
    caps: []
}
```

`caps: []` grants zero ambient host capabilities (`.Net`, `.Fs`, `.Clock`, `.Env`, `.Process`), and every pure library declares zero production host-service `needs {}`. Stateful servers like `tigerblood` and CLIs like `blood-exchange` declare their exact capability surface in one auditable manifest.

<details>
<summary>Capability &amp; verification methodology</summary>

- Per Blood's package guide, `caps` constrains ambient host provisioning and dependency grants; caller-injected services (`blood-x402`, `blood-l402`) and `std.perf.now_ns()`/`dbg` sit outside manifest caps, and our pure libraries declare zero host-service `needs` in production code.
- Every repository is checked locally on Blood `0.0.28` under `blood check --all-errors`, `blood lint` (`{"lexicon": true}`), `blood test` (VM, `--release --engine native`, `--release --guard=underflow`, `--release --asan`), `blood test --fuzz 5s`, and unfiltered mutation runs via [`jackrdye/blood-mutants`](https://github.com/jackrdye/blood-mutants).
- Every cross-language benchmark (`bench/compare/`) is reproducible locally against `rustc -O3` and Python with methodology caveats documented beside the numbers.

</details>

## Full repository catalog

<details>
<summary><strong>All Blood Finance repositories (29 public packages grouped by domain)</strong></summary>

### Accounting, Consensus & Settlement
- **[`blood-ledger`](https://github.com/blood-finance/blood-ledger)** — Double-entry kernel (`U128`, linked atomic batches, 2-phase holds, chained WAL v2 + CRC-32)
- **[`tigerblood`](https://github.com/blood-finance/tigerblood)** — Non-blocking `Poll` accounting server, `TGB2`/`TBPR` HMAC-SHA256 auth & live 3/5-node VSR TCP cluster (`v0.3.0`)
- **[`blood-vsr`](https://github.com/blood-finance/blood-vsr)** — Deterministic Viewstamped Replication state machine & VOPR fault simulator
- **[`blood-solvency`](https://github.com/blood-finance/blood-solvency)** — Maxwell Merkle Sum Tree Proof-of-Solvency, `blood-ledger` bridge & 40.5 KiB 0-import WASM verifier
- **[`blood-reconcile`](https://github.com/blood-finance/blood-reconcile)** — Permutation-invariant three-way settlement reconciliation & break classification

### Markets, AMM, Exchange Protocols & Derivatives
- **[`blood-amm`](https://github.com/blood-finance/blood-amm)** — Zero-capability Uniswap v3 CLMM (`0.74×` faster than Rust `-O3`), Curve StableSwap, multi-hop router & 64.2 KiB 0-import WASM
- **[`blood-exchange`](https://github.com/blood-finance/blood-exchange)** — Integrated Cash Equities (OUCH/ITCH) & Perpetual Futures (SBE/Margin) reference venue with bit-for-bit genesis replay
- **[`blood-orderbook`](https://github.com/blood-finance/blood-orderbook)** — Integer-tick price-time CLOB matching engine (Limit, Market, IOC, FOK, Post-Only, STP)
- **[`blood-fix`](https://github.com/blood-finance/blood-fix)** — FIX 4.2/4.4/FIXT.1.1 SOH parser, version-aware order/execution codecs & session state machine
- **[`blood-itch`](https://github.com/blood-finance/blood-itch)** — Nasdaq TotalView-ITCH 5.0 binary market-data codec & `MoldUDP64` framing
- **[`blood-ouch`](https://github.com/blood-finance/blood-ouch)** — Nasdaq OUCH 5.0 binary order-entry codec (TLV appendages + `SoupBinTCP` framing)
- **[`blood-sbe`](https://github.com/blood-finance/blood-sbe)** — FIX SBE v1.0 little-endian codec (CME MDP 3.0 `groupSize8Byte`, null sentinels, forward-compat evolution)
- **[`blood-margin`](https://github.com/blood-finance/blood-margin)** — Deterministic cross/isolated margin, discrete liquidation prices, ADL & zero-sum funding

### Treasury, Billing & Risk
- **[`blood-fx`](https://github.com/blood-finance/blood-fx)** — Scaled integer FX conversion, 128-bit rounding & exact rational multi-hop triangulation
- **[`blood-billing`](https://github.com/blood-finance/blood-billing)** — Subscription/dunning state machine, 128-bit proration, metering & balanced double-entry invoices
- **[`blood-risk`](https://github.com/blood-finance/blood-risk)** — Fail-closed sliding-window velocity, exposure & ISO-3166 pre-trade/payment risk evaluator

### Banking, Cards & Payment Rails
- **[`blood-iso20022`](https://github.com/blood-finance/blood-iso20022)** — Integer-exact ISO 20022 XML subset (`pacs.008`/`002`, `camt.053`/`054`, `pain.001`) with hard XXE rejection
- **[`blood-iso8583`](https://github.com/blood-finance/blood-iso8583)** — ISO 8583:1987 128-bit bitmap ASCII/BCD card codec with default display masking
- **[`blood-pci`](https://github.com/blood-finance/blood-pci)** — Luhn/mod-10 validation, BIN classification & monotonic fail-closed PAN/CVV/Track redaction
- **[`blood-emv`](https://github.com/blood-finance/blood-emv)** — Canonical EMV BER-TLV (DE55) codec with DoS caps, 39-tag registry & fail-closed allowlist PCI redaction
- **[`blood-nacha`](https://github.com/blood-finance/blood-nacha)** — Strict 94-byte US ACH NACHA fixed-width codec (Records `1`/`5`/`6`/`7`/`8`/`9`, ABA checksum, blocking factor 10)
- **[`blood-swift-mt`](https://github.com/blood-finance/blood-swift-mt)** — SWIFT FIN Blocks 1–5, MT103/MT940/MT950 integer codecs, 128-bit balance conservation & CBPR+ `pacs.008` mapping
- **[`blood-local-rails`](https://github.com/blood-finance/blood-local-rails)** — Regional instant rails: AU NPP/Osko (BSB/PayID/ABN), US FedNow (`FDN`)/RTP, 41-country EPC SEPA Inst, UK FPS

### Crypto, EVM, Agentic HTTP 402 & Webhooks
- **[`blood-evm`](https://github.com/blood-finance/blood-evm)** — Complete `caps: []` Cancun Ethereum Virtual Machine (`v0.2.0`, all 10 precompiles incl. pure-Blood BN254 & EIP-4844 KZG, `16,847/16,847` official EEST Cancun StateTests, 165 KiB 0-import WASM)
- **[`blood-x402`](https://github.com/blood-finance/blood-x402)** — Offline EIP-3009 USDC signer (`x402_core`) & spend-capped HTTP 402 client/paywall (`x402_http`)
- **[`blood-l402`](https://github.com/blood-finance/blood-l402)** — Lightning L402/LSAT macaroons, BOLT-11 `payment_hash` binding, HTTPS gate & `401`/`402` paywall
- **[`blood-eth-abi`](https://github.com/blood-finance/blood-eth-abi)** — Anti-malleability Solidity ABI v2 (tight-packed non-overlapping offsets) & canonical Ethereum RLP
- **[`blood-hdwallet`](https://github.com/blood-finance/blood-hdwallet)** — Offline BIP-39/BIP-32/BIP-44 key derivation, bounded Base58Check & `linear struct` secret hygiene
- **[`blood-psp-webhooks`](https://github.com/blood-finance/blood-psp-webhooks)** — Constant-time HMAC & explicit `now_unix` replay verification (Stripe, Standard Webhooks, GitHub, Shopify, Adyen)

</details>

<details>
<summary><strong>Universal Blood tools &amp; primitives (maintained alongside <code>blood-finance</code>)</strong></summary>

- **[`jackrdye/blood-mutants`](https://github.com/jackrdye/blood-mutants)** — Pure-Blood parallel mutation testing runner (`--diff`, `--workers`, `--fail-under`, `--json`)
- **[`jackrdye/blood-u256`](https://github.com/jackrdye/blood-u256)** — Exact 256/512-bit integer arithmetic (`caps: []`, Knuth D, EVM-exact `addmod`/`mulmod`/`sdiv`/`smod`)
- **[`jackrdye/blood-decimal`](https://github.com/jackrdye/blood-decimal)** — Exact 96-bit signed fixed-point `Decimal` (`caps: []`, 6 rounding modes, zero floats)
- **[`jackrdye/blood-vopr`](https://github.com/jackrdye/blood-vopr)** — Reusable deterministic simulation testing & fault-injection framework (`caps: []`)
- **[`jackrdye/blood-proptest`](https://github.com/jackrdye/blood-proptest)** — Property generators, Zeller `ddmin` shrinking & stateful model-checking (`caps: []`)
- **[`jackrdye/blood-bench-compare`](https://github.com/jackrdye/blood-bench-compare)** — Pure-Blood multi-language benchmark runner & fail-closed regression gate (zero `.Net`)

</details>

## Contributing, Security & License

- **Found a failing wire frame, rounding edge case, or invariant bug?** Open an issue with the minimal input — concrete reproducers are the highest-value contribution. See [CONTRIBUTING.md](https://github.com/blood-finance/.github/blob/main/CONTRIBUTING.md) and our agent-friendly quickstart [AGENTS.md](https://github.com/blood-finance/.github/blob/main/AGENTS.md).
- **Security issues:** Report privately via GitHub Private Vulnerability Reporting (enabled on every repository) following [SECURITY.md](https://github.com/blood-finance/.github/blob/main/SECURITY.md).
- **License:** All repositories are dual-licensed under **`MIT OR Apache-2.0`** ([LICENSE-MIT](https://github.com/blood-finance/.github/blob/main/LICENSE-MIT) / [LICENSE-APACHE](https://github.com/blood-finance/.github/blob/main/LICENSE-APACHE)).
