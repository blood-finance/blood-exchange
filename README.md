<div align="center">
  <img src="assets/hero-banner.png" alt="blood-exchange — Deterministic Multi-Venue Reference Exchange in Blood" width="100%" />
</div>

<p align="center">
  <strong>Cash Equities (OUCH/ITCH) &amp; Perpetual Futures (SBE/Margin) with genesis replay.</strong>
</p>

<p align="center">
  <a href="https://github.com/anomalyco/blood"><img src="https://img.shields.io/badge/Blood-0.0.28-dc2626?style=flat-square" alt="Blood 0.0.28" /></a>
  <img src="https://img.shields.io/badge/caps-%5B.Stdio%2C%20.Env%5D-30363d?style=flat-square" alt="caps: [.Stdio, .Env]" />
  <a href="https://github.com/jackrdye/blood-mutants"><img src="https://img.shields.io/badge/mutants-88.54%25-238636?style=flat-square" alt="Mutation kill rate 88.54%" /></a>
  <a href="LICENSE-MIT"><img src="https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-1f6feb?style=flat-square" alt="MIT OR Apache-2.0" /></a>
</p>

<p align="center">
  <a href="#architecture-7-caps--primitives-2-venue-profiles-1-deterministic-core">Architecture</a> ·
  <a href="#worked-demo-cash-equities--perpetual-futures-genesis-replay">Demo</a> ·
  <a href="#quickstart">Quickstart</a> ·
  <a href="#verification--performance-scorecard">Scorecard</a> ·
  <a href="https://github.com/blood-finance">Blood Finance Org</a>
</p>

<p align="center">
  <img src="assets/demo.gif" alt="blood-exchange live demo: Cash Equities and Perpetual Futures deterministic genesis replay" width="100%" />
</p>

> [!WARNING]
> **Pre-alpha / unaudited.** Built on pre-alpha `anomalyco/blood` (`v0.0.28`). Not audited and not intended for production real-money funds — use synthetic data only.

## Architecture: 7 `caps: []` Primitives, 2 Venue Profiles, 1 Deterministic Core

```
                    ┌──────────────────────────────────────────────────────────┐
                    │         blood-exchange CLI (caps: [.Stdio, .Env])        │
                    │  zero .Net · zero .Fs · zero .Process · zero .Clock      │
                    └────────────────────────────┬─────────────────────────────┘
                                                 │
         ┌───────────────────────────────────────┴───────────────────────────────────────┐
         ▼                                                                               ▼
┌─────────────────────────────────────────┐     ┌─────────────────────────────────────────────────┐
│     Cash Equities Venue (CashVenue)     │     │       Perpetual Futures Venue (PerpVenue)       │
├─────────────────────────────────────────┤     ├─────────────────────────────────────────────────┤
│ 1. blood-ouch (caps: [])                │     │ 1. blood-sbe (caps: [])                         │
│    OUCH 5.0 Enter / Cancel / Replace    │     │    FIX SBE v1.0 NewOrderSingleSbe               │
│ 2. blood-risk (caps: [])                │     │ 2. blood-risk (caps: [])                        │
│    Velocity & signed net-exposure guard │     │    Velocity & signed net-exposure guard         │
│ 3. blood-ledger (caps: [])              │     │ 3. blood-margin (caps: [])                      │
│    2-phase PENDING / POST / VOID holds  │     │    can_open_order · cross health · settle_funding│
│ 4. blood-orderbook (caps: [])           │     │ 4. blood-orderbook (caps: [])                   │
│    Price-time CLOB (GTC/IOC/FOK/STP)    │     │    Price-time CLOB (Limit/Market/GTC/IOC/FOK)   │
│ 5. blood-ouch + blood-itch (caps: [])   │     │ 5. blood-ledger + blood-sbe (caps: [])          │
│    OUCH replies + ITCH 5.0 MoldUDP64    │     │    PnL/fees/dust/insurance + SBE & CME MDP 3.0  │
└────────────────────┬────────────────────┘     └────────────────────────┬────────────────────────┘
                     └───────────────────────┬───────────────────────────┘
                                             ▼
                   ┌───────────────────────────────────────────────────┐
                   │   replay.blood · Bit-for-Bit Genesis Replay Proof │
                   │   FNV-1a(OrderBook + Ledger + Positions + Wire)   │
                   └───────────────────────────────────────────────────┘
```

Every venue module ([`core.blood`](core.blood), [`cash_venue.blood`](cash_venue.blood), [`perp_venue.blood`](perp_venue.blood), [`replay.blood`](replay.blood)) carries **zero production `needs { ... }` host services** and **zero IEEE-754 floats**.

## Worked Demo: Cash Equities + Perpetual Futures Genesis Replay

Running `blood-exchange demo both` executes two complete end-to-end trading sessions (including OUCH price-improvement refund, FOK atomic rejection, hidden-order ITCH `NonCrossTrade`, over-leverage margin rejection, zero-sum funding with explicit `protocol_dust`, mark-drop liquidation with Insurance Fund backstop, and clean genesis replay verification):

```text
blood-exchange v0.1.0 · 7 caps:[] blood-finance packages · zero floats · deterministic genesis replay

[CASH EQUITIES · AAPL · OUCH 5.0 -> Risk -> Ledger 2PC -> CLOB -> ITCH 5.0 MoldUDP64]
  fills & settlement  : 2 fills (120 sh) · buyer paid $22204.00 (price improvement refunded: $116.00)
  fok & holds hygiene : FOK rejected=true · buyer AAPL=120 sh · open levels=0/0 · pending_holds=0/0
  wire & invariants   : 9 OUCH frames + 5 ITCH MoldUDP64 packets decoded (first step ITCH msgs=1) · 192-bit WideSum OK
  genesis replay      : 5 events -> live=0x99c61cb3eb6ba222 == replay=0x99c61cb3eb6ba222 [BIT-FOR-BIT IDENTICAL]

[PERPETUAL FUTURES · BTC-PERP · FIX SBE -> Risk -> Margin -> CLOB -> Funding -> Liquidation]
  pre-trade & match   : over-leveraged 0.50 BTC rejected=true · 0.333333+0.666667 BTC filled (1+1 fills, MDP3=53B)
  funding & dust      : rate=+0.01% · paid=$6.50 · protocol_dust=1 micro-USD · fees_vault=$45.50
  mark & liquidation  : mark=$61500.00 (Alice=AccountHealth.Liquidatable) -> liquidated=1 · backstop_oi=333333 · OI=1000000==1000000
  wire & invariants   : 9 SBE frames decoded · 192-bit WideSum OK · wallet/ledger parity OK
  genesis replay      : 7 events -> live=0x6b218dd573f423f2 == replay=0x6b218dd573f423f2 [BIT-FOR-BIT IDENTICAL]
```

## Quickstart

```sh
git clone https://github.com/blood-finance/blood-exchange && cd blood-exchange
blood pkg lock && blood build blood_exchange.main --release -o ./blood-exchange
./blood-exchange demo both
```

> Star `blood-exchange` if deterministic, capability-isolated financial infrastructure interests you.

## Verification & Performance Scorecard

Check/lint/test/fuzz verified on Blood `0.0.28` `#43475fb3`; baseline mutants/benchmarks measured on Apple M4 Max (`macos-arm64`, Blood `0.0.26` `#26b18274`; benchmark timings vary with CPU model and machine load):

| Axis | Verified Status (`Blood 0.0.28 #43475fb3` check/lint/test/fuzz; baseline mutants/benches `0.0.26`, Apple M4 Max) |
| :--- | :--- |
| **Capability Isolation** | `caps: [.Stdio, .Env]` on CLI only · **7/7** `blood-finance` GitHub deps locked at `caps: []` · zero venue `needs {}` · zero floats |
| **Checks & Sanitizers** | `blood check --all-errors` · **`0` lint findings** (`{"lexicon": true}`) · **16/16** VM & `-O3` · `--guard=underflow` · `--asan` |
| **Timed VM Fuzzing** | `blood test --fuzz 5s` — **0 failures** (**58 cases**, 18 corpus, **5,869 edges** observed across both venues + genesis replay) |
| **Mutation Testing** | [`blood-mutants`](https://github.com/jackrdye/blood-mutants) unfiltered: **88.54%** (**255/288** killed, **33** equivalent/guard survivors, **0 unviable**, **0** timeouts) |
| **Native `-O3` Speed** | `bench_cash_venue_50_orders`: **43,986 ns/iter** (~0.88 µs/order) · `bench_perp_venue_50_orders_and_funding`: **195,129 ns/iter** (~3.90 µs/order) |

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
```

| Benchmark | Sampled Median (`-O3`, Apple M4 Max) | p95 | Peak RSS | Notes |
| :--- | ---: | ---: | ---: | :--- |
| `blood_exchange.bench_cash_venue_50_orders` | **43,986 ns/iter** | 45,346 ns | 2.6 MiB | 50 OUCH 5.0 orders: decode → `blood_risk` → 2PC `blood_ledger` holds/settle → CLOB → OUCH + ITCH `MoldUDP64` (~1.14M orders/sec) |
| `blood_exchange.bench_perp_venue_50_orders_and_funding` | **195,129 ns/iter** | 197,269 ns | 2.2 MiB | 50 FIX SBE orders + funding: decode → `blood_risk` → `blood_margin` preflight → CLOB → `blood_ledger` → SBE ExecReport + CME MDP 3.0 (~256K orders/sec) |

## Composed `blood-finance` Packages (`caps: []`)

| Package | Tag | Role in `blood-exchange` |
| :--- | :--- | :--- |
| [`blood-orderbook`](https://github.com/blood-finance/blood-orderbook) | `v0.1.0` | Integer-tick price-time CLOB (`Limit`/`Market`, `GTC`/`IOC`/`FOK`/`PostOnly`, `STP`, L2 snapshots) |
| [`blood-ledger`](https://github.com/blood-finance/blood-ledger) | `v0.1.0` | Double-entry 128-bit accounting, 2-phase `PENDING`/`POST`/`VOID` holds, atomic `LINKED` batches, 192-bit `WideSum` conservation |
| [`blood-margin`](https://github.com/blood-finance/blood-margin) | `v0.1.0` | Tiered cross-margin `can_open_order`, `evaluate_cross_account`, exact `unrealized_pnl`, zero-sum `settle_funding` + `protocol_dust` |
| [`blood-risk`](https://github.com/blood-finance/blood-risk) | `v0.1.0` | Pre-trade sliding-window velocity limits, signed net-exposure caps, and country/account/currency policy checks |
| [`blood-ouch`](https://github.com/blood-finance/blood-ouch) | `v0.1.0` | Binary NASDAQ OUCH 5.0 inbound (`Enter`/`Cancel`/`Replace` + `MinQty` FOK appendage) and outbound wire codec |
| [`blood-itch`](https://github.com/blood-finance/blood-itch) | `v0.1.0` | Binary NASDAQ ITCH 5.0 (`AddOrder`, `OrderExecuted`, `OrderCancel`, `OrderDelete`, `TradeNonCross`) + `MoldUDP64` packets |
| [`blood-sbe`](https://github.com/blood-finance/blood-sbe) | `v0.1.0` | Binary FIX SBE v1.0 (`NewOrderSingleSbe`, `ExecutionReportSbe`) and CME MDP 3.0 `MDIncrementalRefreshBook` (`groupSize8Byte`) |

## Contributing & Security

See [AGENTS.md](AGENTS.md) (for coding agents & fast repo orientation), [CONTRIBUTING.md](CONTRIBUTING.md), and [SECURITY.md](SECURITY.md).

## License

Dual-licensed under **`MIT OR Apache-2.0`** ([LICENSE-MIT](LICENSE-MIT) / [LICENSE-APACHE](LICENSE-APACHE)).
