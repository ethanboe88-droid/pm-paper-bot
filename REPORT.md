# Prediction Market Paper Bot — 2026-12-24 23:45 UTC

Fake money. Each strategy has its own fake bankroll. Win rate above breakeven in a price bucket = edge in that bucket.

## Strategy 1: AI forecasts

- Realized P&L: **$-218.80** (ROI -13.5% on $1,618 risked)
- Settled: 78 (won 29, 37%) | Open: 21 | Cash: $99,353.09 of $100,000
- Kalshi fees paid: $85.90 (included in all P&L above)

| Entry price | Trades | Win rate | Breakeven (incl. fees) | ROI |
|---|---|---|---|---|
| 0–15c | 13 | 0% | 10% | -100.0% |
| 15–40c | 38 | 32% | 28% | -0.7% |
| 40–60c | 21 | 57% | 48% | +10.4% |
| 60–75c | 3 | 67% | 64% | +5.8% |
| 75–85c | 2 | 100% | 79% | +27.2% |
| 85–100c | 1 | 100% | 86% | +16.4% |

## Strategy 2: Fade the longshot (rules only, no AI)

- Realized P&L: **$-5.19** (ROI -0.2% on $2,227 risked)
- Settled: 114 (won 107, 94%) | Open: 27 | Cash: $99,467.95 of $100,000
- Kalshi fees paid: $12.96 (included in all P&L above)

| Entry price | Trades | Win rate | Breakeven (incl. fees) | ROI |
|---|---|---|---|---|
| 85–100c | 114 | 94% | 94% | -0.2% |

## Is the AI smarter than the market?

Brier score (lower = better), 242 resolved predictions:

- AI: **0.1674**
- Market: **0.1398**
- Market is beating the AI so far

### AI calibration

| AI said | Count | Actually YES |
|---|---|---|
| 0–20% | 77 | 10% |
| 20–40% | 63 | 25% |
| 40–60% | 52 | 42% |
| 60–80% | 27 | 56% |
| 80–100% | 23 | 87% |

Total AI predictions logged: 321

## Last 20 trades

| Date | Strat | Market | Side | Price | AI | Mkt | Status | P&L |
|---|---|---|---|---|---|---|---|---|
| 2026-12-24 | flb | Miami wins | NO | 0.90 | - | 0.10 | open | - |
| 2026-12-24 | flb | Errol Zimmerman wins | NO | 0.95 | - | 0.06 | won | 0.98 |
| 2026-12-24 | ai | Will CPI Core rise more than 0.1% in December? — Above  | YES | 0.63 | 0.80 | 0.62 | open | - |
| 2026-12-24 | ai | New Orleans Pelicans (Tatum) wins | NO | 0.38 | 0.45 | 0.64 | won | 31.38 |
| 2026-12-24 | ai | Errol Zimmerman wins | YES | 0.10 | 0.22 | 0.10 | lost | -21.16 |
| 2026-12-24 | flb | Will Jake Paul win the Jake Paul vs. Cedric Doumbe Boxi | NO | 0.96 | - | 0.06 | won | 0.74 |
| 2026-12-24 | flb | Noah Villaverde wins | NO | 0.94 | - | 0.07 | won | 1.17 |
| 2026-12-24 | flb | Craig Morgan wins | NO | 0.94 | - | 0.07 | won | 1.17 |
| 2026-12-23 | flb | Las Vegas Pro Basketball expansion franchise price abov | NO | 0.97 | - | 0.04 | open | - |
| 2026-12-23 | ai | New Orleans Pelicans (Mick) wins | NO | 0.32 | 0.50 | 0.70 | lost | -20.79 |
| 2026-12-23 | flb | Espanyol wins | NO | 0.93 | - | 0.07 | open | - |
| 2026-12-22 | flb | Helene Connart wins | NO | 0.97 | - | 0.04 | won | 0.55 |
| 2026-12-22 | flb | Narymane Benloucif Berche wins | NO | 0.97 | - | 0.04 | won | 0.55 |
| 2026-12-22 | ai | New Orleans Pelicans (Mick) wins | NO | 0.29 | 0.20 | 0.71 | lost | -20.71 |
| 2026-12-22 | flb | Keshan Jacoby Koaly wins | NO | 0.92 | - | 0.09 | won | 1.57 |
| 2026-12-22 | flb | Dallas Mavericks (Tatum) wins | NO | 0.97 | - | 0.04 | won | 0.55 |
| 2026-12-21 | flb | Getafe wins | NO | 0.97 | - | 0.04 | open | - |
| 2026-12-21 | flb | Aaron Rodgers' next team before Jan 11, 2027: Green Bay | NO | 0.96 | - | 0.04 | open | - |
| 2026-12-20 | ai | PNC Championship: Team Duval wins | NO | 0.24 | 0.27 | 0.78 | lost | -20.98 |
| 2026-12-20 | flb | PNC Championship: Team Singh wins | NO | 0.96 | - | 0.05 | won | 0.74 |
