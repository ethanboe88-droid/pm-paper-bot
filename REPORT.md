# Prediction Market Paper Bot — 2026-12-19 22:31 UTC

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

- Realized P&L: **$-11.31** (ROI -0.6% on $1,796 risked)
- Settled: 92 (won 86, 93%) | Open: 34 | Cash: $99,324.29 of $100,000
- Kalshi fees paid: $11.83 (included in all P&L above)

| Entry price | Trades | Win rate | Breakeven (incl. fees) | ROI |
|---|---|---|---|---|
| 85–100c | 92 | 93% | 94% | -0.6% |

## Is the AI smarter than the market?

Brier score (lower = better), 206 resolved predictions:

- AI: **0.1688**
- Market: **0.1414**
- Market is beating the AI so far

### AI calibration

| AI said | Count | Actually YES |
|---|---|---|
| 0–20% | 67 | 12% |
| 20–40% | 54 | 24% |
| 40–60% | 45 | 44% |
| 60–80% | 22 | 50% |
| 80–100% | 18 | 89% |

Total AI predictions logged: 291

## Last 20 trades

| Date | Strat | Market | Side | Price | AI | Mkt | Status | P&L |
|---|---|---|---|---|---|---|---|---|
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
| 2026-12-17 | ai | PNC Championship: Team Daly wins | NO | 0.85 | 0.07 | 0.16 | open | - |
| 2026-12-17 | flb | Liam Paro wins | NO | 0.89 | - | 0.12 | open | - |
