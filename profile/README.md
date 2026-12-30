# Blood Finance

**Deterministic ledgers, matching engines, and payment codecs in [Blood](https://github.com/anomalyco/blood).**  
Simulate a primary crash between two transfers. Check that all three replicas agree down to the last unit.

> **Pre-alpha · Blood 0.0.26 · Unaudited** — For research and testing only. Use synthetic data and no real funds.

## Start here

#### [`tigerblood`](https://github.com/blood-finance/tigerblood) · Simulate a primary crash
Commit 4,000 units, crash the primary, then commit 6,000 on its successor. [Verify all three replicas agree on 10,000 posted credits](https://github.com/blood-finance/tigerblood/blob/15509acb266155008e32f16aae2b989e85ff2b0e/tigerblood_tests.blood#L551-L624).  
*(The standalone TCP server is single-node, localhost-only, and unauthenticated; multi-node consensus runs in the deterministic cluster simulator.)*

#### [`blood-ledger`](https://github.com/blood-finance/blood-ledger) · Expire a two-phase hold
The double-entry kernel takes time as an explicit input. A hold expiring at tick 30 is open at tick 29; try to capture at tick 30 and [the ledger returns `PendingExpired`](https://github.com/blood-finance/blood-ledger/blob/ee61c7648b0635b934e274fa99845c82bd66928b/transfers_tests.blood#L280-L342).

#### [`blood-orderbook`](https://github.com/blood-finance/blood-orderbook) · Reject a fill-or-kill order cleanly
Only 25 units rest at your limit or better. Submit a FOK buy for 26 and the book stays unchanged; [retry with the same order ID for 25](https://github.com/blood-finance/blood-orderbook/blob/9e35cdb088d9ab61ccb776b92b83740057769ef9/orderbook_tests.blood#L212-L243) and get two fills.

#### [`blood-itch`](https://github.com/blood-finance/blood-itch) · Decode Nasdaq TotalView-ITCH 5.0
Parse 14 core ITCH 5.0 message types plus 9 length-validated auxiliary feed records from `MoldUDP64` packets or historical streams (~72.6M msgs/s in `-O3` Blood, compared honestly against owned-`String` and zero-copy `&str` Rust).

#### [`blood-margin`](https://github.com/blood-finance/blood-margin) · Reconcile perpetual funding to zero
Settle funding across longs and shorts with 6,500,007 units paid, 6,500,005 received, and 2 units tracked explicitly as protocol dust — zero unaccounted units, zero IEEE-754 floats.

## Replay the crash in 3 commands

```sh
git clone https://github.com/blood-finance/tigerblood.git
cd tigerblood
blood test -k 'Primary crash'
```

The test runs deterministically in one process and compares full account snapshots, transfer records, and WAL chains across all three replicas after recovery.

> If you're building or testing financial systems in Blood, star [`tigerblood`](https://github.com/blood-finance/tigerblood) or [`blood-ledger`](https://github.com/blood-finance/blood-ledger) to keep these scenarios handy.

## Architecture

```text
tigerblood (v0.2.0)
├─ Cluster simulation · 3 or 5 replicas
│  ├─ blood-vsr     → deterministic Viewstamped Replication
│  └─ blood-ledger  → double-entry transfers, holds & WAL v2
└─ Local TCP server · 1 node
   ├─ blood-ledger  → accounting kernel
   └─ WalStore      → durable write-ahead log on disk
```

## Why Blood?

The entire [`blood-ledger` manifest](https://github.com/blood-finance/blood-ledger/blob/ee61c7648b0635b934e274fa99845c82bd66928b/package.blood#L1-L5) is five lines:

```blood
Package {
    name: "blood_ledger"
    version: "0.1.0"
    caps: []
}
```

`caps: []` grants no ambient host capabilities (`.Net`, `.Fs`, `.Clock`, `.Env`, `.Process`), and every pure library declares zero production host-service `needs {}`. Stateful servers like `tigerblood` declare their exact file and network grants in one place.

<details>
<summary>Capability & verification technical notes</summary>

- Per Blood's package guide, `caps` constrains ambient host provisioning and dependency grants; caller-injected services (`blood-x402`, `blood-l402`) and `std.perf.now_ns()`/`dbg` sit outside manifest caps, and our pure libraries declare zero host-service `needs` in production code.
- Every repository is checked locally on Blood `0.0.26` under `blood check --all-errors`, `blood lint` (`{"lexicon": true}`), `blood test` (VM, `--release --engine native`, `--release --guard=underflow`, `--release --asan`), `blood test --fuzz 5s`, and unfiltered mutation runs via [`jackrdye/blood-mutants`](https://github.com/jackrdye/blood-mutants).
- Every cross-language benchmark (`bench/compare/`) is reproducible locally against `rustc -O3` and Python with methodology caveats documented beside the numbers.

</details>

## Full repository catalog

<details>
<summary><strong>All Blood Finance repositories (grouped by domain)</strong></summary>

### Accounting, Consensus & Settlement
- **[`blood-ledger`](https://github.com/blood-finance/blood-ledger)** — Double-entry kernel (`U128`, linked atomic batches, 2-phase holds, chained WAL v2 + CRC-32)
- **[`tigerblood`](https://github.com/blood-finance/tigerblood)** — Standalone accounting server & 3/5-node `blood-vsr` cluster simulator (`v0.2.0`)
- **[`blood-vsr`](https://github.com/blood-finance/blood-vsr)** — Deterministic Viewstamped Replication state machine & VOPR fault simulator
- **[`blood-reconcile`](https://github.com/blood-finance/blood-reconcile)** — Permutation-invariant three-way settlement reconciliation & break classification

### Markets, Exchange Protocols & Derivatives
- **[`blood-orderbook`](https://github.com/blood-finance/blood-orderbook)** — Integer-tick price-time CLOB matching engine (Limit, Market, IOC, FOK, Post-Only, STP)
- **[`blood-fix`](https://github.com/blood-finance/blood-fix)** — FIX 4.2/4.4/FIXT.1.1 SOH parser, version-aware order/execution codecs & session state machine
- **[`blood-itch`](https://github.com/blood-finance/blood-itch)** — Nasdaq TotalView-ITCH 5.0 binary market-data codec & `MoldUDP64` framing
- **[`blood-ouch`](https://github.com/blood-finance/blood-ouch)** — Nasdaq OUCH 5.0 binary order-entry codec (TLV appendages + `SoupBinTCP` framing)
- **[`blood-sbe`](https://github.com/blood-finance/blood-sbe)** — FIX SBE v1.0 little-endian codec (CME MDP 3.0 `groupSize8Byte`, null sentinels, forward-compat evolution)
- **[`blood-margin`](https://github.com/blood-finance/blood-margin)** — Deterministic cross/isolated margin, discrete liquidation prices, ADL & zero-sum funding
- `blood-exchange` *(in development)* — Integrated Cash Equities & Perpetual Futures reference venue composing the stack above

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

### Crypto, Agentic HTTP 402 & Webhooks
- **[`blood-x402`](https://github.com/blood-finance/blood-x402)** — Offline EIP-3009 USDC signer (`x402_core`) & spend-capped HTTP 402 client/paywall (`x402_http`)
- **[`blood-l402`](https://github.com/blood-finance/blood-l402)** — Lightning L402/LSAT macaroons, BOLT-11 `payment_hash` binding, HTTPS gate & `401`/`402` paywall
- **[`blood-eth-abi`](https://github.com/blood-finance/blood-eth-abi)** — Anti-malleability Solidity ABI v2 (tight-packed non-overlapping offsets) & canonical Ethereum RLP
- **[`blood-hdwallet`](https://github.com/blood-finance/blood-hdwallet)** — Offline BIP-39/BIP-32/BIP-44 key derivation, bounded Base58Check & `linear struct` secret hygiene
- **[`blood-psp-webhooks`](https://github.com/blood-finance/blood-psp-webhooks)** — Constant-time HMAC & explicit `now_unix` replay verification (Stripe, Standard Webhooks, GitHub, Shopify, Adyen)

</details>

<details>
<summary><strong>Universal Blood tools & primitives (maintained alongside <code>blood-finance</code>)</strong></summary>

- **[`jackrdye/blood-mutants`](https://github.com/jackrdye/blood-mutants)** — Pure-Blood parallel mutation testing runner (`--diff`, `--workers`, `--fail-under`, `--json`)
- **[`jackrdye/blood-decimal`](https://github.com/jackrdye/blood-decimal)** — Exact 96-bit signed fixed-point `Decimal` (`caps: []`, 6 rounding modes, zero floats)
- **[`jackrdye/blood-vopr`](https://github.com/jackrdye/blood-vopr)** — Reusable deterministic simulation testing & fault-injection framework (`caps: []`)
- **[`jackrdye/blood-proptest`](https://github.com/jackrdye/blood-proptest)** — Property generators, Zeller `ddmin` shrinking & stateful model-checking (`caps: []`)
- **[`jackrdye/blood-bench-compare`](https://github.com/jackrdye/blood-bench-compare)** — Pure-Blood multi-language benchmark runner & fail-closed regression gate (zero `.Net`)

</details>

## Contributing, Security & License

- **Found a failing wire frame, rounding edge case, or invariant bug?** Open an issue with the minimal input — concrete reproducers are the highest-value contribution. See [CONTRIBUTING.md](https://github.com/blood-finance/.github/blob/main/CONTRIBUTING.md).
- **Security issues:** Report privately via GitHub Private Vulnerability Reporting (enabled on every repository) following [SECURITY.md](https://github.com/blood-finance/.github/blob/main/SECURITY.md).
- **License:** All repositories are dual-licensed under **`MIT OR Apache-2.0`** ([LICENSE-MIT](https://github.com/blood-finance/.github/blob/main/LICENSE-MIT) / [LICENSE-APACHE](https://github.com/blood-finance/.github/blob/main/LICENSE-APACHE)).
