# Security Policy

## Pre-Alpha Status

All `blood-finance` repositories are currently **experimental / pre-alpha (`v0.1.0`)**, built on pre-alpha `anomalyco/blood` (`v0.0.26`), and **have not undergone an independent third-party security audit**. Do not deploy them with real mainnet funds, production cardholder data, or live settlement money without an independent audit.

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues or discussions.**

Instead, report vulnerabilities privately via **GitHub Security Advisories** ("Security" → "Report a vulnerability" on the affected repository). Please include:

- Affected repository, commit SHA / tag, and Blood toolchain version (`blood --version`)
- Minimal reproducible input, test case, or proof-of-concept
- Expected vs. actual security boundary behavior (e.g., conservation violation, capability escape, PCI data leak, signature malleability, XML budget bypass, or WAL corruption)

We aim to acknowledge reports within **72 hours** and coordinate disclosure once a regression test and fix are verified.
