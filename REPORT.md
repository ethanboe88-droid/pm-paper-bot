# Prediction Market Paper Bot — 2026-12-15 07:01 UTC

Fake money. Each strategy has its own fake bankroll. Win rate above breakeven in a price bucket = edge in that bucket.

## Strategy 1: AI forecasts

- Realized P&L: **$-169.17** (ROI -12.3% on $1,370 risked)
- Settled: 66 (won 24, 36%) | Open: 18 | Cash: $99,463.15 of $100,000
- Kalshi fees paid: $73.86 (included in all P&L above)

| Entry price | Trades | Win rate | Breakeven (incl. fees) | ROI |
|---|---|---|---|---|
| 0–15c | 12 | 0% | 10% | -100.0% |
| 15–40c | 31 | 32% | 28% | +4.7% |
| 40–60c | 19 | 58% | 49% | +12.0% |
| 60–75c | 3 | 67% | 64% | +5.8% |
| 75–85c | 1 | 100% | 81% | +23.3% |

## Strategy 2: Fade the longshot (rules only, no AI)

- Realized P&L: **$-11.31** (ROI -0.6% on $1,796 risked)
- Settled: 92 (won 86, 93%) | Open: 13 | Cash: $99,734.28 of $100,000
- Kalshi fees paid: $9.66 (included in all P&L above)

| Entry price | Trades | Win rate | Breakeven (incl. fees) | ROI |
|---|---|---|---|---|
| 85–100c | 92 | 93% | 94% | -0.6% |

## Is the AI smarter than the market?

Brier score (lower = better), 192 resolved predictions:

- AI: **0.1654**
- Market: **0.1372**
- Market is beating the AI so far

### AI calibration

| AI said | Count | Actually YES |
|---|---|---|
| 0–20% | 66 | 12% |
| 20–40% | 49 | 22% |
| 40–60% | 40 | 45% |
| 60–80% | 19 | 47% |
| 80–100% | 18 | 89% |

Total AI predictions logged: 259

## Last 20 trades

| Date | Strat | Market | Side | Price | AI | Mkt | Status | P&L |
|---|---|---|---|---|---|---|---|---|
| 2026-12-15 | flb | BTC price on Jan 1, 2027? — 30,000 to 34,999.99 | NO | 0.92 | - | 0.09 | open | - |
| 2026-12-14 | flb | Will Miguel Díaz-Canel leave First Secretary of the Com | NO | 0.94 | - | 0.08 | open | - |
| 2026-12-14 | flb | BTC price on Jan 1, 2027? — 35,000 to 39,999.99 | NO | 0.94 | - | 0.07 | open | - |
| 2026-12-13 | flb | GTA VI · 33 million+ sold-in units before Jan 2027? — A | NO | 0.86 | - | 0.14 | open | - |
| 2026-12-13 | flb | BTC price on Jan 1, 2027? — 55,000 to 59,999.99 | NO | 0.92 | - | 0.08 | open | - |
| 2026-12-13 | ai | Will legislation principally aimed at establishing a fe | NO | 0.83 | 0.04 | 0.19 | open | - |
| 2026-12-13 | flb | Will BTC trimmed mean be above $65000.00 by 11:59 PM ET | NO | 0.97 | - | 0.04 | open | - |
| 2026-12-12 | flb | BTC price  on Jan 1, 2027? — 60,000 to 64,999.99 | NO | 0.97 | - | 0.03 | open | - |
| 2026-12-12 | flb | Will Bitcoin be below $35000.00 by Jan 1, 2027 at 12:00 | NO | 0.88 | - | 0.12 | open | - |
| 2026-12-12 | ai | Will Donald Trump meet in person Gadi Eisenkot before J | YES | 0.34 | 0.50 | 0.33 | open | - |
| 2026-12-12 | ai | Will Taylor Swift (Taylor's Version) be announced this  | NO | 0.68 | 0.04 | 0.33 | open | - |
| 2026-12-12 | ai | Will Mike Waltz be out as Ambassador to the United Nati | NO | 0.57 | 0.35 | 0.43 | open | - |
| 2026-12-11 | flb | Who will win Heisman Trophy? — Devon Dampier | NO | 0.96 | - | 0.04 | won | 0.74 |
| 2026-12-11 | flb | Will the CEO of NVIDIA Corporation leave in 2026? | NO | 0.93 | - | 0.07 | open | - |
| 2026-12-11 | ai | Will Ethereum reach below $1250.00 by Jan 1, 2027 at 12 | NO | 0.65 | 0.20 | 0.36 | open | - |
| 2026-12-11 | ai | Will Anthropic release Claude 6+ (any family) before De | NO | 0.80 | 0.04 | 0.20 | open | - |
| 2026-12-11 | ai | Will average **gas prices** be above $3.40? — Above 3.4 | YES | 0.26 | 0.50 | 0.26 | open | - |
| 2026-12-11 | ai | Werwulf Rotten Tomatoes score? — Above 80 | YES | 0.21 | 0.45 | 0.20 | open | - |
| 2026-12-11 | ai | Will BTC trimmed mean be below $40000.00 by 11:59 PM ET | NO | 0.61 | 0.10 | 0.40 | open | - |
| 2026-12-11 | ai | Will Bitcoin be below $35000.00 by Jan 1, 2027 at 12:00 | NO | 0.83 | 0.04 | 0.17 | open | - |
