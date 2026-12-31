## Summary
<!-- What does this PR change and why? Link the issue (e.g., Fixes #12). -->

## Invariants & Capability Surface
- [ ] `package.blood` capability surface (`caps`) is unchanged (or explicitly justified above)
- [ ] Zero floating-point arithmetic introduced in financial/crypto paths
- [ ] Hostile/malformed inputs fail closed with typed errors and regression tests

## Verification Output (Blood 0.0.28)
Paste or confirm pass status for each command:
- [ ] `blood check --all-errors`
- [ ] `blood lint` (`0` findings)
- [ ] `blood test` (VM)
- [ ] `blood test --release --engine native`
- [ ] `blood test --release --guard=underflow`
- [ ] `blood test --release --asan`
- [ ] `blood test --fuzz 5s`
- [ ] `blood-mutants --repo . --diff origin/main --fail-under 85` (for non-test `.blood` edits)
