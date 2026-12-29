# `blood-finance`

**Open-source financial & payment rail primitives written in [Blood](https://github.com/anomalyco/blood).**

Every core library in `blood-finance` declares **`caps: []`** in `package.blood` with zero production `needs { ... }` host services — keeping pure accounting engines, offline EIP-3009 signers, and hostile wire parsers explicitly separated from `.Net`, `.Fs`, `.Clock`, `.Env`, and `.Process` host access *(per Blood's package guide, `caps` constrains ambient host provisioning and dependency grants; caller-injected services and `std.perf.now_ns()`/`dbg` sit outside manifest caps, and our pure libraries declare zero host-service `needs`)*.

> **Experimental / Pre-Alpha:** Built on pre-alpha `anomalyco/blood` (`v0.0.26`). All repositories are unaudited and intended for ecosystem engineering, testing, and research — not production real-money workloads yet.

## The 2-Tier Architecture (Wave 1)

### Tier 1 — Pure Base-Layer Primitives (`caps: []`)

| Repository | Purpose | Capabilities | Install |
| :--- | :--- | :--- | :--- |
| **[`blood-ledger`](https://github.com/blood-finance/blood-ledger)** | Deterministic double-entry accounting kernel (`U128`, linked atomic batches, 2-phase holds, chained WAL v2 codec with 16-bit truncated CRC-32 header check + IEEE CRC-32 frame check) | `caps: []` | `blood pkg add github:blood-finance/blood-ledger@v0.1.0 --name blood_ledger` |
| **[`blood-x402`](https://github.com/blood-finance/blood-x402)** | HTTP 402 (exact-EVM x402 v1 subset) agentic stablecoin payments (`x402_core` zero-FFI offline EIP-3009 signer + `x402_http` service-injected spend-capped client/paywall) | `x402_core`: `caps: []`<br/>`x402_http`: `caps: []` *(service-injected)* | `blood pkg add github:blood-finance/blood-x402@v0.1.0 --path packages/x402-core --name x402_core` |
| **[`blood-iso20022`](https://github.com/blood-finance/blood-iso20022)** | Integer-exact ISO 20022 real-time bank rails XML subset (`pacs.008`, `pacs.002`, `camt.053`/`054`, `pain.001`) with hard XXE rejection | `caps: []` | `blood pkg add github:blood-finance/blood-iso20022@v0.1.0 --name blood_iso20022` |
| **[`blood-iso8583`](https://github.com/blood-finance/blood-iso8583)** | Card-network ISO 8583:1987 128-bit bitmap & ASCII/BCD codec with default display masking of PAN/Track/PIN/EMV under `Spec.iso_1987_default()` | `caps: []` | `blood pkg add github:blood-finance/blood-iso8583@v0.1.0 --name blood_iso8583` |

### Tier 2 — Standalone Server & VOPR Simulator

| Repository | Purpose | Built On |
| :--- | :--- | :--- |
| **[`tigerblood`](https://github.com/blood-finance/tigerblood)** | Standalone TigerBeetle-inspired (unaffiliated) accounting server (exclusive-locked durable `SyncMode.Stable` WAL v2, `TGBL` binary TCP server/client, and deterministic VOPR fault simulator) | `github:blood-finance/blood-ledger@v0.1.0` (`caps: []`) |

## Verification & Engineering Standards

Every repository in `blood-finance` is held to the same reproducible local verification bar on Blood `0.0.26`:

- **Capability isolation:** `caps: []` and zero production host-service `needs` on all pure financial kernels, wire parsers, and offline signers.
- **Sanitizers & timed VM fuzzing:** Verified clean under `blood check --all-errors`, `blood lint`, `blood test`, `--release --engine native`, `--release --guard=underflow`, `--release --asan`, and timed `blood test --fuzz 5s` runs (zero failures).
- **Unfiltered mutation testing via [`jackrdye/blood-mutants`](https://github.com/jackrdye/blood-mutants):** Measured across all 5 Wave 1 repos (unfiltered default run, `--workers 8`, 0 unviable/compile-error mutants across 2,496 generated mutants, 4 timeouts counted as kills):
  - `blood-ledger`: **92.99%** (292/314) · `blood-x402`: **88.60%** (171/193) · `blood-iso8583`: **91.25%** (240/263) · `tigerblood`: **91.15%** (175/192) · `blood-iso20022`: **70.01%** unfiltered (1,074/1,534; 87.6% on `xml`/`messages`/`types`, 57.06% on the static `ids.blood` country/IBAN table) — **1,952 / 2,496 (78.21% raw)** across the full unfiltered suite.
- **Zero-float money & fail-closed parsers:** Integer minor units or `U128` everywhere; malformed wire inputs fail explicitly rather than silently truncating.

## Public Wave 2 Roadmap *(Planned / Community Input Welcome)*

We plan to build Wave 2 incrementally in small sub-waves rather than rushing unverified code. Nothing below ships until it passes our `caps: []` (for pure kernels/codecs; separately reviewed grants for networked adapters), `--guard=underflow`/`--asan`, `--fuzz`, and [`blood-mutants`](https://github.com/jackrdye/blood-mutants) verification gates.

**Have a rail priority, spec edge case, or RFC suggestion?** Open an issue or join **[`blood-finance` Discussions](https://github.com/orgs/blood-finance/discussions)** *(enable org Discussions in GitHub Org Settings)*.

| Track | Planned Repositories | Focus |
| :--- | :--- | :--- |
| **Payments & Banking** | `blood-nacha`, `blood-swift-mt`, `blood-emv`, `blood-pci`, `blood-local-rails`, `blood-reconcile` | US ACH batch files, legacy SWIFT MT103/MT940, EMV BER-TLV (DE55), PCI masking/Luhn/BIN primitives, regional rails (NPP/FedNow/SEPA/FPS), deterministic multi-rail ledger reconciliation |
| **Markets & Treasury** | `blood-fix`, `blood-orderbook`, `blood-fx`, `blood-billing`, `blood-risk` | FIX 4.2/4.4/5.0 wire codec, deterministic price-time CLOB matching engine, integer FX quoting & triangulation, recurring billing/invoicing state machines, deterministic pre-trade & velocity risk limits |
| **Crypto & Commerce** | `blood-eth-abi`, `blood-hdwallet`, `blood-l402`, `blood-psp-webhooks` | Strict Solidity ABI/RLP codec, BIP-32/39/44 `caps: []` offline HD derivation, Lightning L402 HTTP payment protocol, PSP webhook signature verification (Stripe/Adyen/Checkout) |
| **Consensus** | `blood-vsr` | Pure deterministic Viewstamped Replication (VSR) protocol state machine (`caps: []`) to power multi-node `tigerblood` clusters |

## Contributing & Security

- Read [CONTRIBUTING.md](https://github.com/blood-finance/.github/blob/main/CONTRIBUTING.md) for local verification commands, capability rules, and PR expectations.
- Report security issues privately following [SECURITY.md](https://github.com/blood-finance/.github/blob/main/SECURITY.md) — never open public issues for exploitable bugs.

## License

All repositories under `blood-finance` (including `.github`) are dual-licensed under **`MIT OR Apache-2.0`** ([LICENSE-MIT](https://github.com/blood-finance/.github/blob/main/LICENSE-MIT) / [LICENSE-APACHE](https://github.com/blood-finance/.github/blob/main/LICENSE-APACHE)).
