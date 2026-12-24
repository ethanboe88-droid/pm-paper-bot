# Prediction Market Paper Bot — 2026-12-24 20:41 UTC

Fake money. Each strategy has its own fake bankroll. Win rate above breakeven in a price bucket = edge in that bucket.

## Strategy 1: AI forecasts

- Realized P&L: **$-229.02** (ROI -14.5% on $1,576 risked)
- Settled: 76 (won 28, 37%) | Open: 23 | Cash: $99,301.09 of $100,000
- Kalshi fees paid: $85.90 (included in all P&L above)

| Entry price | Trades | Win rate | Breakeven (incl. fees) | ROI |
|---|---|---|---|---|
| 0–15c | 12 | 0% | 10% | -100.0% |
| 15–40c | 37 | 30% | 28% | -4.8% |
| 40–60c | 21 | 57% | 48% | +10.4% |
| 60–75c | 3 | 67% | 64% | +5.8% |
| 75–85c | 2 | 100% | 79% | +27.2% |
| 85–100c | 1 | 100% | 86% | +16.4% |

## Strategy 2: Fade the longshot (rules only, no AI)

- Realized P&L: **$-6.91** (ROI -0.3% on $2,188 risked)
- Settled: 112 (won 105, 94%) | Open: 28 | Cash: $99,446.89 of $100,000
- Kalshi fees paid: $12.82 (included in all P&L above)

| Entry price | Trades | Win rate | Breakeven (incl. fees) | ROI |
|---|---|---|---|---|
| 85–100c | 112 | 94% | 94% | -0.3% |

## Is the AI smarter than the market?

Brier score (lower = better), 236 resolved predictions:

- AI: **0.1657**
- Market: **0.1370**
- Market is beating the AI so far

### AI calibration

| AI said | Count | Actually YES |
|---|---|---|
| 0–20% | 76 | 11% |
| 20–40% | 61 | 25% |
| 40–60% | 51 | 43% |
| 60–80% | 25 | 56% |
| 80–100% | 23 | 87% |

Total AI predictions logged: 321

## Last 20 trades

| Date | Strat | Market | Side | Price | AI | Mkt | Status | P&L |
|---|---|---|---|---|---|---|---|---|
| 2026-12-24 | flb | Errol Zimmerman wins | NO | 0.95 | - | 0.06 | open | - |
| 2026-12-24 | ai | Will CPI Core rise more than 0.1% in December? — Above  | YES | 0.63 | 0.80 | 0.62 | open | - |
| 2026-12-24 | ai | New Orleans Pelicans (Tatum) wins | NO | 0.38 | 0.45 | 0.64 | open | - |
| 2026-12-24 | ai | Errol Zimmerman wins | YES | 0.10 | 0.22 | 0.10 | open | - |
| 2026-12-24 | flb | Will Jake Paul win the Jake Paul vs. Cedric Doumbe Boxi | NO | 0.96 | - | 0.06 | open | - |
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
| 2026-12-20 | flb | Julio Luna Avila wins | NO | 0.93 | - | 0.09 | won | 1.37 |
