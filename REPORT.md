# Prediction Market Paper Bot — 2026-12-21 11:10 UTC

Fake money. Each strategy has its own fake bankroll. Win rate above breakeven in a price bucket = edge in that bucket.

## Strategy 1: AI forecasts

- Realized P&L: **$-222.80** (ROI -15.1% on $1,473 risked)
- Settled: 71 (won 26, 37%) | Open: 23 | Cash: $99,307.41 of $100,000
- Kalshi fees paid: $81.33 (included in all P&L above)

| Entry price | Trades | Win rate | Breakeven (incl. fees) | ROI |
|---|---|---|---|---|
| 0–15c | 12 | 0% | 10% | -100.0% |
| 15–40c | 34 | 29% | 28% | -4.6% |
| 40–60c | 19 | 58% | 49% | +12.0% |
| 60–75c | 3 | 67% | 64% | +5.8% |
| 75–85c | 2 | 100% | 79% | +27.2% |
| 85–100c | 1 | 100% | 86% | +16.4% |

## Strategy 2: Fade the longshot (rules only, no AI)

- Realized P&L: **$-14.19** (ROI -0.7% on $2,031 risked)
- Settled: 104 (won 97, 93%) | Open: 25 | Cash: $99,498.14 of $100,000
- Kalshi fees paid: $12.05 (included in all P&L above)

| Entry price | Trades | Win rate | Breakeven (incl. fees) | ROI |
|---|---|---|---|---|
| 85–100c | 104 | 93% | 94% | -0.7% |

## Is the AI smarter than the market?

Brier score (lower = better), 219 resolved predictions:

- AI: **0.1632**
- Market: **0.1352**
- Market is beating the AI so far

### AI calibration

| AI said | Count | Actually YES |
|---|---|---|
| 0–20% | 73 | 11% |
| 20–40% | 56 | 25% |
| 40–60% | 45 | 44% |
| 60–80% | 24 | 54% |
| 80–100% | 21 | 90% |

Total AI predictions logged: 298

## Last 20 trades

| Date | Strat | Market | Side | Price | AI | Mkt | Status | P&L |
|---|---|---|---|---|---|---|---|---|
| 2026-12-21 | flb | Aaron Rodgers' next team before Jan 11, 2027: Green Bay | NO | 0.96 | - | 0.04 | open | - |
| 2026-12-20 | ai | PNC Championship: Team Duval wins | NO | 0.24 | 0.27 | 0.78 | lost | -20.98 |
| 2026-12-20 | flb | PNC Championship: Team Singh wins | NO | 0.96 | - | 0.05 | won | 0.74 |
| 2026-12-20 | flb | Julio Luna Avila wins | NO | 0.93 | - | 0.09 | won | 1.37 |
| 2026-12-19 | flb | PNC Championship: Team Young wins | NO | 0.90 | - | 0.12 | won | 2.06 |
| 2026-12-19 | flb | PNC Championship: Team Langer wins | NO | 0.96 | - | 0.06 | won | 0.74 |
| 2026-12-19 | ai | Oriol Roca Batalla wins Set 2 | NO | 0.21 | 0.69 | 0.80 | lost | -21.06 |
| 2026-12-19 | ai | Pendulum Rotten Tomatoes score? — Above 45 | NO | 0.31 | 0.60 | 0.70 | open | - |
| 2026-12-19 | flb | PNC Championship: Team Korda wins | NO | 0.94 | - | 0.07 | won | 1.17 |
| 2026-12-19 | flb | BYU wins | NO | 0.87 | - | 0.14 | open | - |
| 2026-12-19 | flb | PNC Championship: Team Kuchar wins | NO | 0.95 | - | 0.06 | won | 0.98 |
| 2026-12-18 | flb | Will Vladimir Putin visit the United States before Jan  | NO | 0.96 | - | 0.04 | open | - |
| 2026-12-18 | flb | Will legislation designated as, or substantively servin | NO | 0.92 | - | 0.10 | open | - |
| 2026-12-18 | ai | Will New England win the MLS Cup? | YES | 0.24 | 0.37 | 0.23 | lost | -20.98 |
| 2026-12-18 | ai | How many launches will SpaceX have in 2026? — Above 142 | NO | 0.28 | 0.04 | 0.73 | open | - |
| 2026-12-18 | ai | PNC Championship: Team Young wins | NO | 0.75 | 0.07 | 0.26 | won | 6.15 |
| 2026-12-18 | flb | How many launches will SpaceX have in 2026? — Above 143 | NO | 0.96 | - | 0.04 | open | - |
| 2026-12-18 | flb | PNC Championship: Team Stenson wins | NO | 0.88 | - | 0.12 | won | 2.47 |
| 2026-12-18 | flb | Will Pete Hegseth be out as Secretary of Defense before | NO | 0.97 | - | 0.03 | open | - |
| 2026-12-18 | flb | PNC Championship: Team Daly wins | NO | 0.88 | - | 0.12 | won | 2.47 |
