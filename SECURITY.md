# Security Policy (`blood-exchange`)

> **Pre-Alpha / Unaudited:** `blood-exchange` is experimental and has not undergone an independent security audit. It is not intended for production real-money trading.

## Security Scope

High-priority issues for `blood-exchange` include:
- Double-entry conservation violations, leaked pending holds, or escrow imbalances in `CashVenue` or `PerpVenue`
- Open-interest imbalance (`sum(long_qty) != sum(short_qty)`) or wallet-balance drift between `blood_ledger` and `PerpVenue`
- Pre-trade risk (`blood_risk`) or margin (`blood_margin.can_open_order`) bypasses, or non-atomic FOK/rejected-order state leaks
- Genesis replay divergence across matching, accounting, positions, or binary wire frames (OUCH 5.0 / ITCH 5.0 / FIX SBE v1.0)
- Any accidental capability creep (`.Net`, `.Fs`, `.Process`, `.Clock`) in `package.blood` or any `caps: []` dependency

## Private Disclosure

Do **not** file public issues for security bugs. Report privately via **GitHub Security Advisories** ("Security" → "Report a vulnerability") with a minimal reproducer or seeded test case.
