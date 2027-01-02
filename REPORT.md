# Prediction Market Paper Bot — 2027-01-02 20:01 UTC

Fake money. Each strategy has its own fake bankroll. Win rate above breakeven in a price bucket = edge in that bucket.

## Strategy 1: AI forecasts

- Realized P&L: **$-291.00** (ROI -14.5% on $2,006 risked)
- Settled: 97 (won 39, 40%) | Open: 9 | Cash: $99,523.02 of $100,000
- Kalshi fees paid: $93.01 (included in all P&L above)

| Entry price | Trades | Win rate | Breakeven (incl. fees) | ROI |
|---|---|---|---|---|
| 0–15c | 15 | 0% | 10% | -100.0% |
| 15–40c | 43 | 30% | 28% | -4.4% |
| 40–60c | 25 | 52% | 49% | -0.8% |
| 60–75c | 6 | 83% | 65% | +28.4% |
| 75–85c | 7 | 100% | 81% | +23.4% |
| 85–100c | 1 | 100% | 86% | +16.4% |

## Strategy 2: Fade the longshot (rules only, no AI)

- Realized P&L: **$+28.99** (ROI +1.1% on $2,715 risked)
- Settled: 139 (won 132, 95%) | Open: 15 | Cash: $99,733.93 of $100,000
- Kalshi fees paid: $14.20 (included in all P&L above)

| Entry price | Trades | Win rate | Breakeven (incl. fees) | ROI |
|---|---|---|---|---|
| 85–100c | 139 | 95% | 94% | +1.1% |

## Is the AI smarter than the market?

Brier score (lower = better), 304 resolved predictions:

- AI: **0.1565**
- Market: **0.1328**
- Market is beating the AI so far

### AI calibration

| AI said | Count | Actually YES |
|---|---|---|
| 0–20% | 108 | 7% |
| 20–40% | 76 | 24% |
| 40–60% | 64 | 41% |
| 60–80% | 30 | 57% |
| 80–100% | 26 | 81% |

Total AI predictions logged: 340

## Last 20 trades

| Date | Strat | Market | Side | Price | AI | Mkt | Status | P&L |
|---|---|---|---|---|---|---|---|---|
| 2027-01-02 | flb | Will Ryan Joyce win the Ross Smith vs Ryan Joyce darts  | NO | 0.89 | - | 0.12 | open | - |
| 2027-01-02 | flb | Will Monique Barry win set 1 in the Oksana Selekhmeteva | NO | 0.93 | - | 0.07 | won | 1.37 |
| 2027-01-01 | flb | Indiana Pacers (Tatum) wins | NO | 0.98 | - | 0.04 | won | 0.37 |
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
| 2026-12-28 | flb | Will Frank Ocean release a new song 2026? | NO | 0.95 | - | 0.07 | won | 0.98 |
| 2026-12-27 | ai | Will Martin Schindler win the Martin Schindler vs Krzys | NO | 0.45 | 0.45 | 0.56 | lost | -20.57 |
| 2026-12-25 | flb | Philadelphia wins | NO | 0.91 | - | 0.10 | open | - |
