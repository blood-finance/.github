# `blood-finance`

**Open-source financial & payment rail primitives written in [Blood](https://github.com/anomalyco/blood).**

Every core library in `blood-finance` compiles with **`caps: []`** in `package.blood` — compiler-enforced proof that pure accounting engines, offline EIP-3009 signers, and hostile wire parsers cannot touch `.Net`, `.Fs`, `.Clock`, `.Env`, or `.Process`.

> **Experimental / Pre-Alpha:** Built on pre-alpha `anomalyco/blood` (`v0.0.26`). All repositories are unaudited and intended for ecosystem engineering, testing, and research — not production real-money workloads yet.

## The 2-Tier Architecture (Wave 1 — Live `v0.1.0`)

### Tier 1 — Pure Base-Layer Primitives (`caps: []`)

| Repository | Purpose | Capabilities | Install |
| :--- | :--- | :--- | :--- |
| **[`blood-ledger`](https://github.com/blood-finance/blood-ledger)** | Deterministic double-entry accounting kernel (`U128`, linked atomic batches, 2-phase holds, chained CRC-32/CRC-16 WAL v2 codec) | `caps: []` | `blood pkg add github:blood-finance/blood-ledger@v0.1.0 --name blood_ledger` |
| **[`blood-x402`](https://github.com/blood-finance/blood-x402)** | HTTP 402 agentic stablecoin payments (`x402_core` zero-FFI offline EIP-3009 signer + `x402_http` spend-capped client/paywall) | `x402_core`: `caps: []` / `x402_http`: `[.Net, .Clock]` | `blood pkg add github:blood-finance/blood-x402@v0.1.0 --path packages/x402-core --name x402_core` |
| **[`blood-iso20022`](https://github.com/blood-finance/blood-iso20022)** | Integer-exact ISO 20022 real-time bank rails XML (`pacs.008`, `pacs.002`, `camt.053`/`054`, `pain.001`) with hard XXE rejection | `caps: []` | `blood pkg add github:blood-finance/blood-iso20022@v0.1.0 --name blood_iso20022` |
| **[`blood-iso8583`](https://github.com/blood-finance/blood-iso8583)** | Card-network 1987 128-bit bitmap & ASCII/BCD codec with monotonic PCI-safe PAN/Track/PIN/EMV redaction by default | `caps: []` | `blood pkg add github:blood-finance/blood-iso8583@v0.1.0 --name blood_iso8583` |

### Tier 2 — Standalone Server & VOPR Simulator

| Repository | Purpose | Built On |
| :--- | :--- | :--- |
| **[`tigerblood`](https://github.com/blood-finance/tigerblood)** | Standalone TigerBeetle-inspired accounting server (exclusive-locked durable `F_FULLFSYNC` WAL v2, `TGBL` binary TCP server/client, and deterministic VOPR crash/network/bit-flip fault simulator) | `github:blood-finance/blood-ledger@v0.1.0` (`caps: []`) |

## Verification & Engineering Standards

Every repository in `blood-finance` is held to the same verification bar:

- **Compile-time capability isolation:** `caps: []` on all pure financial kernels, parsers, and offline signers.
- **Native sanitizers & fuzzing:** Verified clean under `blood test --release --guard=underflow`, `--ubsan`, `--asan`, and coverage-guided `blood test --fuzz` (65,000+ fuzz cases across Wave 1, zero traps).
- **Mutation testing via [`jackrdye/blood-mutants`](https://github.com/jackrdye/blood-mutants):** Measured **88.98% raw kill rate (1,445 / 1,624 viable mutants; ~98.5%+ non-equivalent, 0 unviable)** across the Wave 1 suite, up from a 50.34% baseline.
- **Zero-float money & fail-closed parsers:** Integer minor units or `U128` everywhere; malformed wire inputs fail explicitly rather than silently truncating.

## Public Wave 2 Roadmap *(Planned / Community Input Welcome)*

We are planning Wave 2 incrementally in small, hardened sub-waves rather than rushing unverified code. Nothing below ships until it meets our `caps: []`, sanitizer, fuzz, and [`blood-mutants`](https://github.com/jackrdye/blood-mutants) verification bar.

**Have a rail priority, spec edge case, or RFC suggestion?** Join the conversation in **[`blood-finance` Discussions](https://github.com/orgs/blood-finance/discussions)**!

| Track | Planned Repositories | Focus |
| :--- | :--- | :--- |
| **Payments & Banking** | `blood-nacha`, `blood-swift-mt`, `blood-emv`, `blood-pci`, `blood-local-rails`, `blood-reconcile` | US ACH batch files, legacy SWIFT MT103/MT940, EMV BER-TLV (DE55), PCI masking/Luhn/BIN primitives, regional rails (NPP/FedNow/SEPA/FPS), deterministic multi-rail ledger reconciliation |
| **Markets & Treasury** | `blood-fix`, `blood-orderbook`, `blood-fx`, `blood-billing`, `blood-risk` | FIX 4.2/4.4/5.0 wire codec, deterministic price-time CLOB matching engine, integer FX quoting & triangulation, recurring billing/invoicing state machines, deterministic pre-trade & velocity risk limits |
| **Crypto & Commerce** | `blood-eth-abi`, `blood-hdwallet`, `blood-l402`, `blood-psp-webhooks` | Strict Solidity ABI/RLP codec, BIP-32/39/44 `caps: []` offline HD derivation, Lightning L402 HTTP payment protocol, constant-time PSP webhook signature verification (Stripe/Adyen/Checkout) |
| **Consensus** | `blood-vsr` | Pure deterministic Viewstamped Replication (VSR) protocol state machine (`caps: []`) to power multi-node `tigerblood` clusters |

## Contributing & Security

- Read [CONTRIBUTING.md](CONTRIBUTING.md) for local verification commands, capability rules, and PR expectations.
- Report security issues privately following [SECURITY.md](SECURITY.md) — never open public issues for exploitable bugs.

## License

All repositories under `blood-finance` are dual-licensed under **`MIT OR Apache-2.0`**.
