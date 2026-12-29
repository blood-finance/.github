# Contributing to `blood-finance`

Thank you for your interest in contributing to `blood-finance`! We welcome bug reports, conformance vectors, parser hardening, benchmarks, and RFCs in [GitHub Discussions](https://github.com/orgs/blood-finance/discussions).

## Core Engineering Principles

1. **Preserve capability boundaries (`caps: []`):** Pure kernels, wire codecs, and offline signers must never add `.Net`, `.Fs`, `.Clock`, `.Env`, or `.Process` capabilities. Side effects belong in separate adapter/server packages or behind Blood services.
2. **Zero floating-point money:** All balances, amounts, rates, and minor units must use checked integer arithmetic (`u64`, `i64`, `U128`, or fixed-point integers).
3. **Fail closed on hostile inputs:** Wire parsers must enforce explicit byte/depth/count limits and reject malformed, truncated, or ambiguous inputs instead of silently coercing them.
4. **No unverified code:** Every PR must pass the local verification bar below.

## Local Verification Checklist

Run these commands on your target repository before opening a PR (tested on Blood `0.0.26`):

```sh
blood check --all-errors
blood lint
blood test
blood test --release --engine native
blood test --release --guard=underflow
blood test --release --ubsan
blood test --release --asan
blood test --fuzz 5s
```

For changed `.blood` files, run mutation testing with [`jackrdye/blood-mutants`](https://github.com/jackrdye/blood-mutants):

```sh
blood-mutants --repo . --diff origin/main --fail-under 85
```

## Benchmarks & External Dependency Hygiene

- Keep `bench_*` functions in `bench_tests.blood` (not in library `.blood` files) so `blood pkg add` consumers under `caps: []` do not hit `service_wiring` rejections on `std.perf.Bencher`.
- Include reproduction steps, input vectors, and before/after benchmark or mutation numbers in PR descriptions.

## License

By contributing to any `blood-finance` repository, you agree that your contributions will be dual-licensed under **`MIT OR Apache-2.0`**.
