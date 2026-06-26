# C-13: BTC Asymmetric Dip-Entry — Paper Trade Tracker

## What this is

C-13 is a rule-based BTC trading strategy discovered during a systematic
research cycle testing 58+ candidate strategies across crypto and forex/gold.
It is the **only candidate that survived full validation** — three
independent out-of-sample windows (2017–2019, 2020–2022, 2023–2026), a
doubled-cost stress test, and a cross-asset transfer test to ETH.

It is currently running as an isolated, live paper-trading process to
accumulate a real 90-day track record before any further decisions are made.
**No real capital is involved. No connection to FlinkTrade.**

## The strategy rules (exact, as validated — do not modify without re-testing)

1. At each daily close, open a new round (buy 1 unit) if no round is
   currently open.
2. If price drops ≥2% below the round's entry price, add one more unit
   (once only).
3. Exit the round on whichever happens first:
   - **Profit target:** price ≥ average entry price × 1.02
   - **Stop loss:** price ≤ initial entry price × 0.97
   - **Time limit:** 10 days have passed since the round opened
4. Cost model: 0.25% round-trip per unit.

**Why it's believed to work:** short-term leveraged-liquidation overshoots in
crypto create 1–3% multi-day dips that partially mean-revert. The add-on
shifts the average cost basis down, so the strategy needs less of a bounce
to reach profit. The stop is anchored to the *initial* entry, not the
average, to bound the downside even when a second unit is held.

## Validation summary

| Window                              | OOS PF | Sharpe | 90% CI       | Pass? |
|--------------------------------------|--------|--------|--------------|-------|
| W1 2017–2019 (incl. 2018 −74% bear) | 1.546  | 1.46   | [0.83, 2.11] | ✓     |
| W2 2020–2022 (incl. 2022 FTX crash) | 1.543  | 1.65   | [1.03, 2.35] | ✓     |
| W3 2023–2026 (bull + correction)    | 1.636  | 2.05   | [1.38, 2.77] | ✓     |
| ETH cross-asset transfer            | 1.499  | 1.43   | [0.76, 2.08] | ✓     |

**Known weak point:** isolated year 2018 (BTC's worst year on record) shows
PF = 1.001, Sharpe = 0.00 — the strategy survived but generated no real
alpha that year. At 0.50% round-trip costs (2× baseline), individual bad
years (2018, 2022) drop below PF = 1.0, though multi-year windows still
pass. This is a real, acknowledged limit, not a hidden flaw.

**Full validation report and exact backtest code:** see
`reports/C13_VALIDATION.md` and `screens/c13_full_validation.py` in the
rule-lab research repo.

## Paper trade deployment

- **Server:** Hetzner (`deploy@<server-ip>`), isolated from FlinkTrade
- **Path:** `/home/deploy/c13-paper-trade/`
- **Process:** systemd service `c13-paper-trade.service` (auto-restarts,
  survives reboots)
- **Database:** `paper_trade.db` (SQLite) — `rounds`, `event_log`, `state`
  tables
- **Started:** 2026-06-26
- **Minimum required runtime before any capital discussion: 90 days**

## How to check status

```bash
ssh -i ~/.ssh/id_ed25519 deploy@<server-ip>

# Quick human-readable summary
python3 /home/deploy/c13-paper-trade/c13_check.py

# Full trade history
sqlite3 -header -column /home/deploy/c13-paper-trade/paper_trade.db \
  "SELECT * FROM rounds ORDER BY id DESC;"

# Recent event log
sqlite3 -header -column /home/deploy/c13-paper-trade/paper_trade.db \
  "SELECT * FROM event_log ORDER BY id DESC LIMIT 20;"

# Live log
journalctl -u c13-paper-trade -f

# Service control
sudo systemctl status c13-paper-trade
sudo systemctl restart c13-paper-trade
sudo systemctl stop c13-paper-trade
```

## Rules before any next step

- Do **not** modify the strategy parameters mid-test — that would invalidate
  the clock and the comparison to the backtest.
- Do **not** consider real capital until the full 90 days have passed.
- Even after 90 days, re-check: does live performance roughly match the
  backtested PF/Sharpe range? A large mismatch is a reason to distrust the
  result, not to extend the test hoping it improves.
- This strategy is unrelated to FlinkTrade's Strategy Lab (S1–S10) and should
  stay isolated unless a deliberate decision is made to integrate it.

## Status log

| Date       | Days running | Rounds closed | Notes                          |
|------------|--------------|----------------|---------------------------------|
| 2026-06-26 | 1 / 90       | 0              | Deployed, round #1 opened, no closes yet |
