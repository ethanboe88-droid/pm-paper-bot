# Prediction Market Paper Bot — 2026-12-10 11:33 UTC

Fake money. Each strategy has its own fake bankroll. Win rate above breakeven in a price bucket = edge in that bucket.

## Strategy 1: AI forecasts

- Realized P&L: **$-103.88** (ROI -8.3% on $1,245 risked)
- Settled: 60 (won 23, 38%) | Open: 13 | Cash: $99,627.41 of $100,000
- Kalshi fees paid: $66.68 (included in all P&L above)

| Entry price | Trades | Win rate | Breakeven (incl. fees) | ROI |
|---|---|---|---|---|
| 0–15c | 10 | 0% | 11% | -100.0% |
| 15–40c | 28 | 32% | 27% | +5.6% |
| 40–60c | 18 | 61% | 49% | +18.2% |
| 60–75c | 3 | 67% | 64% | +5.8% |
| 75–85c | 1 | 100% | 81% | +23.3% |

## Strategy 2: Fade the longshot (rules only, no AI)

- Realized P&L: **$-24.21** (ROI -1.6% on $1,561 risked)
- Settled: 80 (won 74, 92%) | Open: 14 | Cash: $99,701.30 of $100,000
- Kalshi fees paid: $8.45 (included in all P&L above)

| Entry price | Trades | Win rate | Breakeven (incl. fees) | ROI |
|---|---|---|---|---|
| 85–100c | 80 | 92% | 94% | -1.6% |

## Is the AI smarter than the market?

Brier score (lower = better), 169 resolved predictions:

- AI: **0.1683**
- Market: **0.1431**
- Market is beating the AI so far

### AI calibration

| AI said | Count | Actually YES |
|---|---|---|
| 0–20% | 59 | 14% |
| 20–40% | 44 | 23% |
| 40–60% | 34 | 53% |
| 60–80% | 18 | 50% |
| 80–100% | 14 | 93% |

Total AI predictions logged: 222

## Last 20 trades

| Date | Strat | Market | Side | Price | AI | Mkt | Status | P&L |
|---|---|---|---|---|---|---|---|---|
| 2026-12-10 | flb | AfrAsia Bank Mauritius Open: Laurie Canter wins | NO | 0.96 | - | 0.04 | open | - |
| 2026-12-10 | flb | AfrAsia Bank Mauritius Open: Casey Jarvis wins | NO | 0.95 | - | 0.06 | open | - |
| 2026-12-10 | ai | Will Diesel Price on December 31, 2026 be above $4.90? | YES | 0.51 | 0.65 | 0.50 | open | - |
| 2026-12-10 | ai | Will it rain in Denver on Christmas? | NO | 0.78 | 0.10 | 0.23 | open | - |
| 2026-12-10 | ai | Werwulf Rotten Tomatoes score? — Above 85 | YES | 0.32 | 0.50 | 0.30 | open | - |
| 2026-12-09 | flb | AfrAsia Bank Mauritius Open: Jayden Schaper wins | NO | 0.95 | - | 0.05 | open | - |
| 2026-12-09 | flb | AfrAsia Bank Mauritius Open: Dean Burmester wins | NO | 0.96 | - | 0.04 | open | - |
| 2026-12-09 | flb | PGA Tour Q-School presented by Korn Ferry: Chris Kirk w | NO | 0.98 | - | 0.03 | open | - |
| 2026-12-08 | flb | PGA Tour Q-School presented by Korn Ferry: Neal Shipley | NO | 0.96 | - | 0.04 | open | - |
| 2026-12-08 | flb | Will Tesla or SpaceX announce a definitive, binding agr | NO | 0.97 | - | 0.04 | open | - |
| 2026-12-08 | flb | AfrAsia Bank Mauritius Open: Hennie Du Plessis wins | NO | 0.97 | - | 0.04 | open | - |
| 2026-12-08 | flb | Will Natus Vincere win PGL Major Singapore? | NO | 0.89 | - | 0.12 | open | - |
| 2026-12-07 | flb | Boise St. wins | NO | 0.91 | - | 0.10 | open | - |
| 2026-12-07 | flb | Avengers: Doomsday Rotten Tomatoes score? — Above 95 | NO | 0.96 | - | 0.04 | open | - |
| 2026-12-06 | flb | Dune: Part Three Rotten Tomatoes score? — Above 90 | NO | 0.95 | - | 0.06 | open | - |
| 2026-12-06 | flb | Kai Havertz: score or assist? | NO | 0.95 | - | 0.06 | won | 0.98 |
| 2026-12-06 | flb | Nedbank Golf Challenge: Wyndham Clark wins | NO | 0.88 | - | 0.12 | won | 2.47 |
| 2026-12-06 | flb | Michal Cieslak wins | NO | 0.91 | - | 0.10 | won | 1.76 |
| 2026-12-05 | flb | Hero World Challenge: Cameron Young wins | NO | 0.89 | - | 0.12 | won | 2.26 |
| 2026-12-05 | ai | Will Xander Schauffele beat Scottie Scheffler in the 3r | NO | 0.51 | 0.04 | 0.50 | open | - |
