# Contributing to `blood-finance`

Thank you for your interest in contributing to `blood-finance`! Bug reports, conformance test vectors, parser hardening, benchmarks, and roadmap proposals are welcome.

> **Using a coding agent (or want the 30-second orientation)?** Read [AGENTS.md](https://github.com/blood-finance/.github/blob/main/AGENTS.md) and run `blood map .` in your target repository first.

## Core Engineering Principles

1. **Preserve capability boundaries (`caps: []`):** Pure kernels, wire codecs, and offline signers declare `caps: []` and zero `needs { ... }` host services in production code. Side effects belong in separate adapter/server packages or behind Blood services.
2. **Zero floating-point money:** All balances, amounts, rates, and minor units use checked integer arithmetic (`u64`, `i64`, `U128`, or fixed-point integers).
3. **Fail closed on hostile inputs:** Wire parsers enforce explicit byte/depth/count limits and reject malformed, truncated, or ambiguous inputs instead of silently coercing them.
4. **Verify before opening a PR:** Every PR must pass the local verification checklist below.

## Local Verification Checklist

Run these commands on your target repository before opening a PR (verified on Blood `0.0.28`):

```sh
blood check --all-errors
blood lint
blood test
blood test --release --engine native
blood test --release --guard=underflow
blood test --release --asan
blood test --fuzz 5s
```

*(Note: Blood's `--ubsan` instruments C/Objective-C FFI code; these pure-Blood repositories rely on `--guard=underflow`, `--asan`, and VM `--fuzz`.)*

For PRs that modify non-test `.blood` files, run mutation testing with [`jackrdye/blood-mutants`](https://github.com/jackrdye/blood-mutants):

```sh
# Mutate only changed .blood lines vs origin/main (add --include-main if editing main.blood;
# for docs-only or test-only PRs, pass --allow-empty or run a full repo sweep)
blood-mutants --repo . --diff origin/main --fail-under 85
```

## Benchmarks & External Dependency Hygiene

- Keep `bench_*` functions in `bench_tests.blood` (not in regular library `.blood` files) so `blood pkg add` consumers under `caps: []` do not hit `service_wiring` rejections on `std.perf.Bencher`.
- Include reproduction steps, test vectors, and exact before/after verification output in PR descriptions.

## License

By contributing to any `blood-finance` repository, you agree that your contributions will be dual-licensed under **`MIT OR Apache-2.0`**.
