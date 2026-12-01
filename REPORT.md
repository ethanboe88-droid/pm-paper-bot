# Prediction Market Paper Bot — 2026-12-01 21:55 UTC

Fake money. Each strategy has its own fake bankroll. Win rate above breakeven in a price bucket = edge in that bucket.

## Strategy 1: AI forecasts

- Realized P&L: **$+21.27** (ROI +3.7% on $582 risked)
- Settled: 28 (won 11, 39%) | Open: 11 | Cash: $99,793.17 of $100,000
- Kalshi fees paid: $36.37 (included in all P&L above)

| Entry price | Trades | Win rate | Breakeven (incl. fees) | ROI |
|---|---|---|---|---|
| 0–15c | 4 | 0% | 12% | -100.0% |
| 15–40c | 14 | 36% | 28% | +27.0% |
| 40–60c | 9 | 56% | 48% | +8.3% |
| 60–75c | 1 | 100% | 64% | +57.1% |

## Strategy 2: Fade the longshot (rules only, no AI)

- Realized P&L: **$-31.58** (ROI -2.7% on $1,151 risked)
- Settled: 59 (won 54, 92%) | Open: 9 | Cash: $99,791.87 of $100,000
- Kalshi fees paid: $6.00 (included in all P&L above)

| Entry price | Trades | Win rate | Breakeven (incl. fees) | ROI |
|---|---|---|---|---|
| 85–100c | 59 | 92% | 94% | -2.7% |

## Is the AI smarter than the market?

Brier score (lower = better), 84 resolved predictions:

- AI: **0.1682**
- Market: **0.1521**
- Market is beating the AI so far (too few results to mean anything yet — need ~100+)

### AI calibration

| AI said | Count | Actually YES |
|---|---|---|
| 0–20% | 28 | 14% |
| 20–40% | 20 | 25% |
| 40–60% | 18 | 44% |
| 60–80% | 9 | 56% |
| 80–100% | 9 | 89% |

Total AI predictions logged: 119

## Last 20 trades

| Date | Strat | Market | Side | Price | AI | Mkt | Status | P&L |
|---|---|---|---|---|---|---|---|---|
| 2026-12-01 | flb | Hero World Challenge: Chris Gotterup wins | NO | 0.95 | - | 0.05 | open | - |
| 2026-12-01 | flb | Ioannis Kountourakis wins | NO | 0.90 | - | 0.10 | won | 2.06 |
| 2026-12-01 | ai | Federico Arnaboldi wins | YES | 0.21 | 0.36 | 0.20 | lost | -21.06 |
| 2026-12-01 | ai | ZERO A.D.: The Birth of Christ Rotten Tomatoes score? — | YES | 0.33 | 0.42 | 0.32 | open | - |
| 2026-12-01 | ai | Riya Sachdeva wins | YES | 0.08 | 0.25 | 0.07 | lost | -21.21 |
| 2026-12-01 | ai | Avengers: Doomsday Rotten Tomatoes score? — Above 80 | YES | 0.41 | 0.58 | 0.39 | open | - |
| 2026-12-01 | ai | Dune: Part Three Rotten Tomatoes score? — Above 90 | NO | 0.51 | 0.33 | 0.49 | open | - |
| 2026-12-01 | ai | Essa Qabazard wins | YES | 0.22 | 0.34 | 0.21 | won | 69.11 |
| 2026-12-01 | ai | Bruno Kokot wins | YES | 0.27 | 0.46 | 0.27 | lost | -21.01 |
| 2026-12-01 | ai | Akhmadjon Toshmukhamedov wins | NO | 0.44 | 0.25 | 0.56 | won | 24.42 |
| 2026-12-01 | ai | Sreemanya Reddy Anugonda wins | YES | 0.21 | 0.42 | 0.20 | lost | -21.06 |
| 2026-12-01 | ai | Tomas Curras Abasolo wins | NO | 0.62 | 0.28 | 0.39 | won | 11.63 |
| 2026-12-01 | ai | Om Verma wins | NO | 0.42 | 0.38 | 0.59 | lost | -20.55 |
| 2026-12-01 | ai | Soha Sadiq wins | YES | 0.42 | 0.58 | 0.41 | lost | -20.55 |
| 2026-12-01 | ai | Andres Medus wins | YES | 0.34 | 0.62 | 0.34 | lost | -20.64 |
| 2026-12-01 | flb | Sergio Monges wins | NO | 0.88 | - | 0.12 | won | 2.47 |
| 2026-11-30 | flb | Alexia Paula Bastos-Sousa Betanzos wins | NO | 0.96 | - | 0.04 | won | 0.74 |
| 2026-11-29 | flb | What will Jensen Huang say during NVIDIA GTC Washington | NO | 0.93 | - | 0.07 | open | - |
| 2026-11-29 | ai | Ignacio Monzon wins | NO | 0.31 | 0.35 | 0.69 | lost | -20.8 |
| 2026-11-29 | flb | Bruno Oliveira (b. 2002) wins | NO | 0.86 | - | 0.14 | won | 3.02 |
