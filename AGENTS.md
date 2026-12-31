# `blood-finance` Org Agent & Contributor Guide

This guide gives humans and coding agents the shortest path to orienting, modifying, and verifying any public [`blood-finance`](https://github.com/blood-finance) repository on **Blood `0.0.28`**.

## 1. Fast Orientation (Run First)

Use Blood's built-in introspection commands instead of grepping blindly:

```sh
blood map .                  # Module & public API map for this package
blood show <pkg.Symbol>      # Exact signature, doc comment, and type layout
blood guide packages         # Manifest & capability rules
blood guide testing          # Test & seeded fuzz harness rules
```

Every repository also carries a short repo-local `AGENTS.md` (where present) with its exact file map and local invariants.

## 2. Hard Invariants (Never Break)

1. **Capability isolation (`caps: []`):** Pure libraries, VMs, codecs, and crypto kernels declare `caps: []` in `package.blood` and zero production host-service `needs { ... }`. Never add `.Fs`, `.Net`, `.Clock`, `.Env`, or `.Process` to a `caps: []` package.
2. **Zero IEEE-754 floats for money/math:** Use checked integers (`u64`, `i64`, `U128`, `blood_u256.U256`) or exact fixed-point integer arithmetic.
3. **Fail closed on hostile inputs:** Wire/binary/XML/ABI parsers enforce explicit length, count, and depth bounds and return typed errors rather than panicking or silently coercing.
4. **Keep `bench_*` out of library files:** Put `std.perf.Bencher` functions exclusively in `bench_tests.blood` so downstream `caps: []` consumers pass `blood check`.
5. **Lint clean with lexicon enabled:** Every repo runs `blood lint` with `{"lexicon": true}` and expects `0` findings.

## 3. Mandatory Verification Gate (Run Before Opening a PR)

```sh
blood check --all-errors
blood lint
blood test
blood test --release --engine native
blood test --release --guard=underflow
blood test --release --asan
blood test --fuzz 5s
```

If you edited non-test `.blood` files, also run mutation testing on your diff via [`jackrdye/blood-mutants`](https://github.com/jackrdye/blood-mutants):

```sh
blood-mutants --repo . --diff origin/main --fail-under 85
```

*(Pass `--include-main` when editing `main.blood`, or `--allow-empty` for docs-only/test-only PRs.)*

## 4. Using a `blood-finance` Package as a Dependency

Add a pinned Git dependency in your `package.blood` with explicit `caps: []` (for pure libraries):

```blood
Dep {
    name: "blood_ledger"
    source: .Git {
        url: "https://github.com/blood-finance/blood-ledger"
        tag: "v0.1.0"
    }
    caps: []
}
```

Then run `blood pkg lock && blood check` and inspect its API with `blood map <dep_name>`.
