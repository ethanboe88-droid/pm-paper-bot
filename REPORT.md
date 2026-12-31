# Prediction Market Paper Bot — 2026-12-31 22:11 UTC

Fake money. Each strategy has its own fake bankroll. Win rate above breakeven in a price bucket = edge in that bucket.

## Strategy 1: AI forecasts

- Realized P&L: **$-375.64** (ROI -20.6% on $1,824 risked)
- Settled: 88 (won 31, 35%) | Open: 18 | Cash: $99,256.02 of $100,000
- Kalshi fees paid: $93.01 (included in all P&L above)

| Entry price | Trades | Win rate | Breakeven (incl. fees) | ROI |
|---|---|---|---|---|
| 0–15c | 14 | 0% | 10% | -100.0% |
| 15–40c | 42 | 29% | 28% | -10.2% |
| 40–60c | 24 | 50% | 49% | -3.5% |
| 60–75c | 3 | 67% | 64% | +5.8% |
| 75–85c | 4 | 100% | 79% | +26.0% |
| 85–100c | 1 | 100% | 86% | +16.4% |

## Strategy 2: Fade the longshot (rules only, no AI)

- Realized P&L: **$-2.88** (ROI -0.1% on $2,266 risked)
- Settled: 116 (won 109, 94%) | Open: 35 | Cash: $99,311.93 of $100,000
- Kalshi fees paid: $13.91 (included in all P&L above)

| Entry price | Trades | Win rate | Breakeven (incl. fees) | ROI |
|---|---|---|---|---|
| 85–100c | 116 | 94% | 94% | -0.1% |

## Is the AI smarter than the market?

Brier score (lower = better), 259 resolved predictions:

- AI: **0.1704**
- Market: **0.1396**
- Market is beating the AI so far

### AI calibration

| AI said | Count | Actually YES |
|---|---|---|
| 0–20% | 82 | 10% |
| 20–40% | 66 | 26% |
| 40–60% | 59 | 41% |
| 60–80% | 28 | 54% |
| 80–100% | 24 | 83% |

Total AI predictions logged: 340

## Last 20 trades

| Date | Strat | Market | Side | Price | AI | Mkt | Status | P&L |
|---|---|---|---|---|---|---|---|---|
| 2026-12-31 | ai | United States (Alicia) wins | NO | 0.17 | 0.41 | 0.83 | lost | -21.05 |
| 2026-12-30 | flb | The Beekeeper 2 Rotten Tomatoes score? — Above 85 | NO | 0.95 | - | 0.06 | open | - |
| 2026-12-30 | ai | Will the Tennessee pro football team win at least 4 gam | NO | 0.42 | 0.47 | 0.58 | open | - |
| 2026-12-30 | ai | The Beekeeper 2 Rotten Tomatoes score? — Above 45 | NO | 0.15 | 0.76 | 0.85 | open | - |
| 2026-12-30 | ai | Jean Carlos Vargas wins | YES | 0.10 | 0.29 | 0.10 | lost | -21.16 |
| 2026-12-30 | flb | Jean Carlos Vargas wins | NO | 0.91 | - | 0.10 | won | 1.76 |
| 2026-12-30 | flb | The Beekeeper 2 Rotten Tomatoes score? — Above 80 | NO | 0.90 | - | 0.10 | open | - |
| 2026-12-29 | flb | Will Jacksonville be the AFC 1 Seed? | NO | 0.97 | - | 0.04 | open | - |
| 2026-12-29 | flb | Aaron Rodgers' next team before Jan 11, 2027: New York  | NO | 0.94 | - | 0.07 | open | - |
| 2026-12-29 | flb | Children of Blood and Bone Rotten Tomatoes score? — Abo | NO | 0.95 | - | 0.06 | open | - |
| 2026-12-29 | flb | Artificial Rotten Tomatoes score? — Above 91 | NO | 0.95 | - | 0.06 | open | - |
| 2026-12-29 | ai | Will the San Francisco pro football team win at least 1 | NO | 0.24 | 0.48 | 0.77 | open | - |
| 2026-12-29 | ai | Children of Blood and Bone Rotten Tomatoes score? — Abo | YES | 0.38 | 0.58 | 0.38 | open | - |
| 2026-12-28 | flb | Will CPI rise more than 0.0% in December 2026? — Above  | NO | 0.91 | - | 0.10 | open | - |
| 2026-12-28 | flb | Will Frank Ocean release a new song 2026? | NO | 0.95 | - | 0.07 | open | - |
| 2026-12-27 | ai | Will Martin Schindler win the Martin Schindler vs Krzys | NO | 0.45 | 0.45 | 0.56 | lost | -20.57 |
| 2026-12-25 | flb | Philadelphia wins | NO | 0.91 | - | 0.10 | open | - |
| 2026-12-24 | flb | Miami wins | NO | 0.90 | - | 0.10 | open | - |
| 2026-12-24 | flb | Errol Zimmerman wins | NO | 0.95 | - | 0.06 | won | 0.98 |
| 2026-12-24 | ai | Will CPI Core rise more than 0.1% in December? — Above  | YES | 0.63 | 0.80 | 0.62 | open | - |
