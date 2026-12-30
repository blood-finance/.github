# `blood-finance`

**Open-source financial, market, crypto, and payment-rail primitives written in [Blood](https://github.com/anomalyco/blood).**

Every core library in `blood-finance` declares **`caps: []`** in `package.blood` with zero production `needs { ... }` host services — keeping pure accounting engines, offline signers, matching engines, consensus state machines, and hostile wire parsers explicitly separated from `.Net`, `.Fs`, `.Clock`, `.Env`, and `.Process` host access *(per Blood's package guide, `caps` constrains ambient host provisioning and dependency grants; caller-injected services and `std.perf.now_ns()`/`dbg` sit outside manifest caps, and our pure libraries declare zero host-service `needs`)*.

> **Experimental / Pre-Alpha:** Built on pre-alpha `anomalyco/blood` (`v0.0.26`). All repositories are unaudited and intended for ecosystem engineering, testing, and research — not production real-money workloads yet.

## Repository Suite (`v0.1.0` — 21 Repositories Live)

### Core Accounting, Server & Consensus

| Repository | Purpose | Caps | Install |
| :--- | :--- | :---: | :--- |
| **[`blood-ledger`](https://github.com/blood-finance/blood-ledger)** | Deterministic double-entry accounting kernel (`U128`, atomic batches, 2-phase holds, chained WAL v2 + CRC-32) | `caps: []` | `blood pkg add github:blood-finance/blood-ledger@v0.1.0 --name blood_ledger` |
| **[`tigerblood`](https://github.com/blood-finance/tigerblood)** | Standalone TigerBeetle-inspired (unaffiliated) accounting server (`v0.2.0`: 3-node/5-node `blood-vsr` replicated cluster + multi-node VOPR, `SyncMode.Stable` WAL v2, `TGBL` TCP server) | `.Fs`, `.Net`, `.Stdio`, `.Env` | Built on `blood-ledger@v0.1.0` + `blood-vsr@v0.1.0` |
| **[`blood-vsr`](https://github.com/blood-finance/blood-vsr)** | Pure deterministic Viewstamped Replication (VSR) consensus state machine + multi-node VOPR simulator | `caps: []` | `blood pkg add github:blood-finance/blood-vsr@v0.1.0 --name blood_vsr` |

### Markets, Trading, Treasury & Risk

| Repository | Purpose | Caps | Install |
| :--- | :--- | :---: | :--- |
| **[`blood-orderbook`](https://github.com/blood-finance/blood-orderbook)** | Deterministic integer-tick price-time priority CLOB matching engine (Limit/Market/IOC/FOK/Post-Only/STP) + Rust/Python `bench/compare/` | `caps: []` | `blood pkg add github:blood-finance/blood-orderbook@v0.1.0 --name blood_orderbook` |
| **[`blood-fix`](https://github.com/blood-finance/blood-fix)** | Strict FIX 4.2/4.4/FIXT.1.1 SOH tag-value parser, typed order/execution codecs, integer `Decimal`, session state machine + Rust/Python `bench/compare/` | `caps: []` | `blood pkg add github:blood-finance/blood-fix@v0.1.0 --name blood_fix` |
| **[`blood-fx`](https://github.com/blood-finance/blood-fx)** | Scaled integer (`10^9`) FX conversion, 128-bit rounding (`Floor`/`Ceil`/`HalfUp`/`HalfEven`), exact rational multi-hop triangulation | `caps: []` | `blood pkg add github:blood-finance/blood-fx@v0.1.0 --name blood_fx` |
| **[`blood-billing`](https://github.com/blood-finance/blood-billing)** | Monotonic subscription/dunning state machine, 128-bit integer proration, graduated/volume metering, balanced double-entry invoices | `caps: []` | `blood pkg add github:blood-finance/blood-billing@v0.1.0 --name blood_billing` |
| **[`blood-reconcile`](https://github.com/blood-finance/blood-reconcile)** | Deterministic permutation-invariant three-way settlement reconciliation with break classification & exact conservation proofs | `caps: []` | `blood pkg add github:blood-finance/blood-reconcile@v0.1.0 --name blood_reconcile` |
| **[`blood-risk`](https://github.com/blood-finance/blood-risk)** | Fail-closed sliding-window velocity & exposure pre-trade/payment risk engine with ISO-3166 country checks | `caps: []` | `blood pkg add github:blood-finance/blood-risk@v0.1.0 --name blood_risk` |

### Banking, Cards & Payment Rails

| Repository | Purpose | Caps | Install |
| :--- | :--- | :---: | :--- |
| **[`blood-iso20022`](https://github.com/blood-finance/blood-iso20022)** | Integer-exact ISO 20022 XML subset (`pacs.008`, `pacs.002`, `camt.053`/`054`, `pain.001`) with hard XXE rejection + Rust/Python `bench/compare/` | `caps: []` | `blood pkg add github:blood-finance/blood-iso20022@v0.1.0 --name blood_iso20022` |
| **[`blood-iso8583`](https://github.com/blood-finance/blood-iso8583)** | Card-network ISO 8583:1987 128-bit bitmap & ASCII/BCD codec with default PAN/Track/PIN/EMV display masking + Rust/Python `bench/compare/` | `caps: []` | `blood pkg add github:blood-finance/blood-iso8583@v0.1.0 --name blood_iso8583` |
| **[`blood-pci`](https://github.com/blood-finance/blood-pci)** | Luhn/mod-10 validation, BIN/IIN classification, fail-closed monotonic PAN/CVV/Track redaction | `caps: []` | `blood pkg add github:blood-finance/blood-pci@v0.1.0 --name blood_pci` |
| **[`blood-emv`](https://github.com/blood-finance/blood-emv)** | Canonical EMV BER-TLV (DE55) parser/encoder with depth/node DoS caps, 39-tag registry, and fail-closed allowlist PCI redaction | `caps: []` | `blood pkg add github:blood-finance/blood-emv@v0.1.0 --name blood_emv` |
| **[`blood-nacha`](https://github.com/blood-finance/blood-nacha)** | Strict 94-byte US ACH NACHA fixed-width codec (Records `1`/`5`/`6`/`7`/`8`/`9`, ABA checksum, blocking factor 10, exact mod-`10^10` entry hash) | `caps: []` | `blood pkg add github:blood-finance/blood-nacha@v0.1.0 --name blood_nacha` |
| **[`blood-swift-mt`](https://github.com/blood-finance/blood-swift-mt)** | Strict SWIFT FIN Blocks 1–5, fail-closed MT103 & MT940/950 integer codecs, 128-bit balance conservation, CBPR+ `pacs.008` projection | `caps: []` | `blood pkg add github:blood-finance/blood-swift-mt@v0.1.0 --name blood_swift_mt` |
| **[`blood-local-rails`](https://github.com/blood-finance/blood-local-rails)** | Regional instant-rail validators & ISO 20022 profiles: AU NPP/Osko (BSB/PayID/ABN), US FedNow (`FDN`)/RTP, 41-country EPC SEPA Inst, UK FPS | `caps: []` | `blood pkg add github:blood-finance/blood-local-rails@v0.1.0 --name blood_local_rails` |

### Crypto, Agentic Payments & Webhooks

| Repository | Purpose | Caps | Install |
| :--- | :--- | :---: | :--- |
| **[`blood-x402`](https://github.com/blood-finance/blood-x402)** | HTTP 402 (exact-EVM x402 v1 subset) agentic stablecoin payments (`x402_core` offline EIP-3009 signer + `x402_http` spend-capped paywall/client) | `caps: []` *(service-injected)* | `blood pkg add github:blood-finance/blood-x402@v0.1.1 --path packages/x402-core --name x402_core` |
| **[`blood-l402`](https://github.com/blood-finance/blood-l402)** | Lightning HTTP 402 (L402/LSAT) v0 macaroons, BOLT-11 `payment_hash` constant-time binding, HTTPS gate, `401`/`402` paywall | `caps: []` *(service-injected)* | `blood pkg add github:blood-finance/blood-l402@v0.1.0 --name blood_l402` |
| **[`blood-eth-abi`](https://github.com/blood-finance/blood-eth-abi)** | Anti-malleability Solidity ABI v2 codec (non-overlapping tight-packed offsets, bounded size/depth) + canonical Ethereum RLP | `caps: []` | `blood pkg add github:blood-finance/blood-eth-abi@v0.1.0 --name blood_eth_abi` |
| **[`blood-hdwallet`](https://github.com/blood-finance/blood-hdwallet)** | Offline BIP-39 PBKDF2-HMAC-SHA512 + BIP-32/44 secp256k1 derivation, RIPEMD-160, bounded Base58Check, `linear struct` secret hygiene | `caps: []` | `blood pkg add github:blood-finance/blood-hdwallet@v0.1.0 --name blood_hdwallet` |
| **[`blood-psp-webhooks`](https://github.com/blood-finance/blood-psp-webhooks)** | Constant-time webhook signature & explicit `now_unix` replay-window verification for Stripe, Standard Webhooks (Svix), GitHub, Shopify, and Adyen | `caps: []` | `blood pkg add github:blood-finance/blood-psp-webhooks@v0.1.0 --name blood_psp_webhooks` |

## Verification & Engineering Standards

Every repository in `blood-finance` is held to the same reproducible local verification bar on Blood `0.0.26`:

- **Capability isolation:** `caps: []` and zero production host-service `needs` across all 20 library packages (`tigerblood` explicitly scopes its server grants).
- **Sanitizers & timed VM fuzzing:** Verified clean under `blood check --all-errors`, `blood lint` (`0 findings`, `{"lexicon": true}`), `blood test` (VM, `--release --engine native`, `--release --guard=underflow`, `--release --asan`), and `blood test --fuzz 5s`.
- **Unfiltered mutation testing via [`jackrdye/blood-mutants`](https://github.com/jackrdye/blood-mutants):** Pure-Blood parallel mutation runner verified across all 21 repositories with **0 unviable/compile-error mutants** (every Wave 2–5 repo achieves **93.1%–100.0%** kill rates; **97.12% aggregate** across 3,261 Wave 2–5 mutants).
- **Apples-to-apples benchmarks (`bench/compare/`):** Reproducible Blood `-O3` vs. Rust `-O3` vs. Python harnesses on `blood-ledger`, `blood-iso8583`, `blood-iso20022`, `blood-orderbook`, and `blood-fix` with explicit methodology caveats.
- **Zero-float money & fail-closed parsers:** Integer minor units or `U128`/exact rationals everywhere; malformed wire inputs fail explicitly rather than silently truncating.

**Have a rail priority, spec edge case, or RFC suggestion?** Open an issue or join **[`blood-finance` Discussions](https://github.com/orgs/blood-finance/discussions)**.

## Contributing & Security

- Read [CONTRIBUTING.md](https://github.com/blood-finance/.github/blob/main/CONTRIBUTING.md) for local verification commands, capability rules, and PR expectations.
- Report security issues privately following [SECURITY.md](https://github.com/blood-finance/.github/blob/main/SECURITY.md) (Private Vulnerability Reporting is enabled on every repository).

## License

All repositories under `blood-finance` (including `.github`) are dual-licensed under **`MIT OR Apache-2.0`** ([LICENSE-MIT](https://github.com/blood-finance/.github/blob/main/LICENSE-MIT) / [LICENSE-APACHE](https://github.com/blood-finance/.github/blob/main/LICENSE-APACHE)).
