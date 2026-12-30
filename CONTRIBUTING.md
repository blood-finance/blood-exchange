# Contributing to `blood-exchange`

`blood-exchange` is a deterministic, zero-float multi-venue reference exchange in Blood composing all seven zero-capability (`caps: []`) `blood-finance` primitives into two opinionated venue profiles (Cash Equities and Perpetual Futures).

## Non-Negotiable Invariants

- **Strict capability isolation:** All seven `blood-finance` dependencies remain `caps: []`. The exchange manifest declares only `caps: [.Stdio, .Env]` for the CLI entrypoint (`main.blood`); all venue modules (`core.blood`, `cash_venue.blood`, `perp_venue.blood`, `replay.blood`) carry zero production `needs { ... }` host services and zero IEEE-754 floats.
- **Double-entry & open-interest conservation:** Every cash hold, fill, price-improvement refund, fee, funding settlement (including `protocol_dust`), and liquidation backstop preserves 192-bit `WideSum` ledger conservation and balanced perpetual open interest (`sum(long_qty) == sum(short_qty)`).
- **Bit-for-bit genesis replay:** Every change must preserve deterministic genesis replay parity across `OrderBook`, `Ledger`, `Position` state, and binary wire outputs (OUCH 5.0, ITCH 5.0 `MoldUDP64`, FIX SBE v1.0 `ExecutionReportSbe` and `MDIncrementalRefreshBook`).

## Local Verification

```sh
blood pkg lock
blood check --all-errors
blood lint
blood test
blood test --release --engine native
blood test --release --guard=underflow
blood test --release --asan
blood test --fuzz 5s
blood bench --samples 10 --min-ms 150
blood-mutants --repo . --workers 4 --fail-under 85
```

Keep benchmarks in `bench_tests.blood`. Contributions are dual-licensed under **`MIT OR Apache-2.0`**.
