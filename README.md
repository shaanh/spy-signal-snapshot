# spy-signal-snapshot

A small, **market-only** snapshot of SPY's 200-day moving-average signal,
published automatically by a personal tracker after each daily run in which the
latest close is final.

- **Market data only.** Every value is derived from SPY's daily closes and a
  shared ±4% buffer setting. Nothing about any account, holding, trade or
  balance is ever written here.
- **Auto-generated.** Commits are made by a script, one per change of content.
  Weekends and holidays produce no commit.
- **Not investment advice.** This is bookkeeping output from a personal project,
  published so a scheduled review can read it. Do not trade on it.

## Files

| Path | What it holds |
|---|---|
| `snapshot/latest.json` | The newest snapshot |
| `snapshot/history.jsonl` | One line per `as_of_date`, oldest first. A corrected close replaces its date's line. Each line keeps the schema version it was published with |

## Schema (`schema_version: 2`)

Version 2 (from 2026-12-12) adds the last nine fields below. Version-1 lines
in `history.jsonl` lack them.

| Field | Meaning |
|---|---|
| `schema_version` | `2` (`1` on older history lines) |
| `source` | `"leveraged-etf-tracker"` |
| `app_commit` | Short git SHA of the publishing app, or `null` |
| `generated_at` | When the file was built, America/Phoenix time with offset |
| `as_of_date` | The trading day of the close (YYYY-MM-DD) |
| `close_is_final` | `true` when the session had settled and the close was not flagged as provisional |
| `ticker` | `"SPY"` |
| `close` | SPY's close |
| `sma200`, `sma50` | Simple moving averages over the last 200 and 50 trading-day closes |
| `distance_from_sma200` | (close − sma200) / sma200 |
| `reentry_line` | sma200 × (1 + buffer): a close at or above it implies the leveraged regime |
| `exit_line` | sma200 × (1 − buffer): a close at or below it implies the deleveraged regime |
| `distance_to_reentry_pct`, `distance_to_reentry_dollars` | How far the close must move to reach `reentry_line` |
| `distance_to_exit_pct`, `distance_to_exit_dollars` | How far the close must move to reach `exit_line` |
| `market_signal` | `ABOVE +4%`, `BELOW -4%` or `IN BAND` |
| `sma_cross` | `GOLDEN CROSS` (sma50 > sma200) or `DEATH CROSS` |
| `high_52w` | Highest intraday high over the last 252 trading days |
| `drop_from_52w_high` | (close − high_52w) / high_52w |
| `rule_implied_regime` | `LEVERAGED` or `DELEVERAGED`, replaying the ±4% rule over SPY closes |
| `rule_regime_since` | The first day of that regime |
| `rule_trigger_close`, `rule_trigger_sma` | The close and 200-day SMA on that day |
| `sma200_5_sessions_ago` | The 200-day SMA five trading days before `as_of_date` |
| `last_5_sessions` | The last five sessions, oldest first: `date`, `close`, that day's `sma200`, `distance` |
| `prev_week_close`, `prev_week_close_date` | SPY's close on the last trading day of the previous calendar week |
| `regime_trading_days` | Trading days in the rule's current regime, `rule_regime_since` and `as_of_date` both counted |
| `qqq_close`, `qqq_flip_close`, `qqq_change_since_flip` | QQQ's close on `as_of_date` and on `rule_regime_since`, and the change between them. `null` when either close is missing or a price check disagreed with the newest one |
| `cash_yield_est_since_flip` | An **estimated** yield on cash since `rule_regime_since`: `cash_yield_assumed_annual` × calendar days ÷ 365. `null` while the regime is `LEVERAGED` |
| `cash_yield_assumed_annual` | The assumed annual cash yield behind that estimate. A fixed setting, not a measured yield |
| `rule_flips_trailing_12m` | Every regime change of the rule in the 365 days before `as_of_date`, oldest first: `date`, `to_regime`, and that day's `close` and `sma200` |

Percentages are decimals (0.0494 = 4.94%). Prices are rounded to 2 decimal
places and distances to 6.
