# Prediction Market Paper Bot — 2026-12-20 07:04 UTC

Fake money. Each strategy has its own fake bankroll. Win rate above breakeven in a price bucket = edge in that bucket.

## Strategy 1: AI forecasts

- Realized P&L: **$-211.21** (ROI -15.0% on $1,412 risked)
- Settled: 68 (won 24, 35%) | Open: 25 | Cash: $99,279.39 of $100,000
- Kalshi fees paid: $80.27 (included in all P&L above)

| Entry price | Trades | Win rate | Breakeven (incl. fees) | ROI |
|---|---|---|---|---|
| 0–15c | 12 | 0% | 10% | -100.0% |
| 15–40c | 33 | 30% | 28% | -1.7% |
| 40–60c | 19 | 58% | 49% | +12.0% |
| 60–75c | 3 | 67% | 64% | +5.8% |
| 75–85c | 1 | 100% | 81% | +23.3% |

## Strategy 2: Fade the longshot (rules only, no AI)

- Realized P&L: **$-5.37** (ROI -0.3% on $1,874 risked)
- Settled: 96 (won 90, 94%) | Open: 32 | Cash: $99,369.40 of $100,000
- Kalshi fees paid: $11.99 (included in all P&L above)

| Entry price | Trades | Win rate | Breakeven (incl. fees) | ROI |
|---|---|---|---|---|
| 85–100c | 96 | 94% | 94% | -0.3% |

## Is the AI smarter than the market?

Brier score (lower = better), 213 resolved predictions:

- AI: **0.1645**
- Market: **0.1379**
- Market is beating the AI so far

### AI calibration

| AI said | Count | Actually YES |
|---|---|---|
| 0–20% | 70 | 11% |
| 20–40% | 55 | 24% |
| 40–60% | 45 | 44% |
| 60–80% | 23 | 52% |
| 80–100% | 20 | 90% |

Total AI predictions logged: 291

## Last 20 trades

| Date | Strat | Market | Side | Price | AI | Mkt | Status | P&L |
|---|---|---|---|---|---|---|---|---|
| 2026-12-20 | flb | PNC Championship: Team Singh wins | NO | 0.96 | - | 0.05 | open | - |
| 2026-12-20 | flb | Julio Luna Avila wins | NO | 0.93 | - | 0.09 | won | 1.37 |
| 2026-12-19 | flb | PNC Championship: Team Young wins | NO | 0.90 | - | 0.12 | open | - |
| 2026-12-19 | flb | PNC Championship: Team Langer wins | NO | 0.96 | - | 0.06 | open | - |
| 2026-12-19 | ai | Oriol Roca Batalla wins Set 2 | NO | 0.21 | 0.69 | 0.80 | lost | -21.06 |
| 2026-12-19 | ai | Pendulum Rotten Tomatoes score? — Above 45 | NO | 0.31 | 0.60 | 0.70 | open | - |
| 2026-12-19 | flb | PNC Championship: Team Korda wins | NO | 0.94 | - | 0.07 | open | - |
| 2026-12-19 | flb | BYU wins | NO | 0.87 | - | 0.14 | open | - |
| 2026-12-19 | flb | PNC Championship: Team Kuchar wins | NO | 0.95 | - | 0.06 | open | - |
| 2026-12-18 | flb | Will Vladimir Putin visit the United States before Jan  | NO | 0.96 | - | 0.04 | open | - |
| 2026-12-18 | flb | Will legislation designated as, or substantively servin | NO | 0.92 | - | 0.10 | open | - |
| 2026-12-18 | ai | Will New England win the MLS Cup? | YES | 0.24 | 0.37 | 0.23 | lost | -20.98 |
| 2026-12-18 | ai | How many launches will SpaceX have in 2026? — Above 142 | NO | 0.28 | 0.04 | 0.73 | open | - |
| 2026-12-18 | ai | PNC Championship: Team Young wins | NO | 0.75 | 0.07 | 0.26 | open | - |
| 2026-12-18 | flb | How many launches will SpaceX have in 2026? — Above 143 | NO | 0.96 | - | 0.04 | open | - |
| 2026-12-18 | flb | PNC Championship: Team Stenson wins | NO | 0.88 | - | 0.12 | open | - |
| 2026-12-18 | flb | Will Pete Hegseth be out as Secretary of Defense before | NO | 0.97 | - | 0.03 | open | - |
| 2026-12-18 | flb | PNC Championship: Team Daly wins | NO | 0.88 | - | 0.12 | open | - |
| 2026-12-17 | flb | PNC Championship: Team Duval wins | NO | 0.97 | - | 0.04 | open | - |
| 2026-12-17 | ai | Will Donald Trump's approval rating be below 36% during | NO | 0.59 | 0.30 | 0.42 | open | - |
