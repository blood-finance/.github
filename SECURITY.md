# Security Policy

## Pre-Alpha Status

All `blood-finance` repositories are **experimental / pre-alpha**, built on pre-alpha `anomalyco/blood` (`v0.0.28`), and **have not undergone an independent third-party security audit**. Do not deploy them with real mainnet funds, production cardholder data, or live settlement money without an independent audit.

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues or discussions.**

Report vulnerabilities privately via **GitHub Private Vulnerability Reporting** ("Security" → "Report a vulnerability" on the affected repository). Please include:

- Affected repository, commit SHA / tag, and Blood toolchain version (`blood --version`)
- Minimal reproducible input, test case, or proof-of-concept
- Expected vs. actual security boundary behavior (e.g., conservation violation, capability creep, display masking leak, signature malleability, XML budget bypass, or WAL corruption)

We will review reports on a best-effort basis and coordinate disclosure once a regression test and fix are verified.
