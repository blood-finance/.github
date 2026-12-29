# `blood-finance`

**Open-source financial & payment rail primitives written in [Blood](https://github.com/anomalyco/blood).**

Every core library in `blood-finance` compiles with **`caps: []`** in `package.blood` — compiler-enforced proof that pure accounting engines, offline EIP-3009 signers, and hostile wire parsers cannot touch `.Net`, `.Fs`, `.Clock`, `.Env`, or `.Process`.

> **Experimental / Pre-Alpha:** Built on pre-alpha `anomalyco/blood` (`v0.0.26`). All repositories are unaudited and intended for ecosystem engineering, testing, and research — not production real-money workloads yet.

## The 2-Tier Architecture

### Tier 1 — Pure Base-Layer Primitives (`caps: []`)

| Repository | Purpose | Capabilities | Install |
| :--- | :--- | :--- | :--- |
| **[`blood-ledger`](https://github.com/blood-finance/blood-ledger)** | Deterministic double-entry accounting kernel (`U128`, linked atomic batches, 2-phase holds, CRC-32 WAL codec) | `caps: []` | `blood pkg add github:blood-finance/blood-ledger@v0.1.0 --name blood_ledger` |
| **[`blood-x402`](https://github.com/blood-finance/blood-x402)** | HTTP 402 agentic stablecoin payments (`x402_core` zero-FFI offline EIP-3009 signer + `x402_http` spend-capped client/paywall) | `x402_core`: `caps: []` / `x402_http`: `[.Net, .Clock]` | `blood pkg add github:blood-finance/blood-x402@v0.1.0 --path packages/x402-core --name x402_core` |
| **[`blood-iso20022`](https://github.com/blood-finance/blood-iso20022)** | Integer-exact ISO 20022 real-time bank rails XML (`pacs.008`, `pacs.002`, `camt.053`/`054`, `pain.001`) with hard XXE rejection | `caps: []` | `blood pkg add github:blood-finance/blood-iso20022@v0.1.0 --name blood_iso20022` |
| **[`blood-iso8583`](https://github.com/blood-finance/blood-iso8583)** | Card-network 1987 128-bit bitmap & ASCII/BCD codec with PCI-safe PAN/Track/PIN redaction by default | `caps: []` | `blood pkg add github:blood-finance/blood-iso8583@v0.1.0 --name blood_iso8583` |

### Tier 2 — Standalone Server & VOPR Simulator

| Repository | Purpose | Built On |
| :--- | :--- | :--- |
| **[`tigerblood`](https://github.com/blood-finance/tigerblood)** | Standalone TigerBeetle-inspired accounting server (durable `F_FULLFSYNC` WAL, `TGBL` binary TCP server/client, and deterministic VOPR crash/network/bit-flip fault simulator) | `github:blood-finance/blood-ledger@v0.1.0` |

## License

All repositories under `blood-finance` are dual-licensed under **`MIT OR Apache-2.0`**.
