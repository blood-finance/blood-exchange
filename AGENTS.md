# `blood-exchange` — Agent & Contributor Guide

Integrated Cash Equities (OUCH -> 2PC Ledger -> CLOB -> ITCH) & Perpetual Futures (SBE -> Margin -> CLOB) reference venue (`caps: [.Stdio, .Env]`, 7 `caps: []` deps). (Verified on Blood `0.0.28`.)

## 1. Fast Orientation
```sh
blood map .                  # Package modules & public symbols
blood show blood_exchange.Error  # Inspect typed error / core definitions
```

## 2. File Map
- `core.blood` — Shared venue types and deterministic state hashes (`needs {}`)
- `cash_venue.blood` — Cash equities matching & two-phase ledger settlement (`needs {}`)
- `perp_venue.blood` — Perpetual futures matching, margin, funding & liquidation (`needs {}`)
- `replay.blood` — Deterministic genesis replay engine (`needs {}`)
- `main.blood` — CLI entry point (`demo cash|perp|both`)
- `exchange_tests.blood / bench_tests.blood` — End-to-end replay, conservation, fuzz, and benchmark suites

## 3. Hard Invariants
- Keep `caps` limited to `[.Stdio, .Env]` and all 7 dependencies pinned at `caps: []`.
- Venue cores (`core.blood`, `cash_venue.blood`, `perp_venue.blood`, `replay.blood`) declare `needs {}` and zero floats.
- Preserve bit-for-bit deterministic genesis replay and global balance conservation.

## 4. Mandatory Verification Gate
```sh
blood check --all-errors && blood lint
blood test && blood test --release --engine native
blood test --release --guard=underflow && blood test --release --asan
blood test --fuzz 5s
blood-mutants --repo . --diff origin/main --fail-under 85
```
