# Prediction Market Paper Bot — 2026-12-06 18:13 UTC

Fake money. Each strategy has its own fake bankroll. Win rate above breakeven in a price bucket = edge in that bucket.

## Strategy 1: AI forecasts

- Realized P&L: **$-42.05** (ROI -3.6% on $1,183 risked)
- Settled: 57 (won 23, 40%) | Open: 13 | Cash: $99,688.59 of $100,000
- Kalshi fees paid: $64.73 (included in all P&L above)

| Entry price | Trades | Win rate | Breakeven (incl. fees) | ROI |
|---|---|---|---|---|
| 0–15c | 9 | 0% | 11% | -100.0% |
| 15–40c | 28 | 32% | 27% | +5.6% |
| 40–60c | 17 | 65% | 49% | +25.2% |
| 60–75c | 2 | 100% | 63% | +58.3% |
| 75–85c | 1 | 100% | 81% | +23.3% |

## Strategy 2: Fade the longshot (rules only, no AI)

- Realized P&L: **$-36.52** (ROI -2.7% on $1,346 risked)
- Settled: 69 (won 63, 91%) | Open: 13 | Cash: $99,708.14 of $100,000
- Kalshi fees paid: $7.61 (included in all P&L above)

| Entry price | Trades | Win rate | Breakeven (incl. fees) | ROI |
|---|---|---|---|---|
| 85–100c | 69 | 91% | 94% | -2.7% |

## Is the AI smarter than the market?

Brier score (lower = better), 151 resolved predictions:

- AI: **0.1718**
- Market: **0.1467**
- Market is beating the AI so far

### AI calibration

| AI said | Count | Actually YES |
|---|---|---|
| 0–20% | 52 | 15% |
| 20–40% | 40 | 22% |
| 40–60% | 31 | 48% |
| 60–80% | 16 | 56% |
| 80–100% | 12 | 92% |

Total AI predictions logged: 195

## Last 20 trades

| Date | Strat | Market | Side | Price | AI | Mkt | Status | P&L |
|---|---|---|---|---|---|---|---|---|
| 2026-12-06 | flb | Kai Havertz: score or assist? | NO | 0.95 | - | 0.06 | open | - |
| 2026-12-06 | flb | Nedbank Golf Challenge: Wyndham Clark wins | NO | 0.88 | - | 0.12 | won | 2.47 |
| 2026-12-06 | flb | Michal Cieslak wins | NO | 0.91 | - | 0.10 | won | 1.76 |
| 2026-12-05 | flb | Hero World Challenge: Cameron Young wins | NO | 0.89 | - | 0.12 | open | - |
| 2026-12-05 | ai | Will Xander Schauffele beat Scottie Scheffler in the 3r | NO | 0.51 | 0.04 | 0.50 | open | - |
| 2026-12-05 | ai | Felipe Meligeni Alves wins | YES | 0.12 | 0.27 | 0.12 | lost | -21.15 |
| 2026-12-05 | flb | Hero World Challenge: Xander Schauffele wins | NO | 0.92 | - | 0.10 | open | - |
| 2026-12-05 | flb | Lui Maxted wins | NO | 0.87 | - | 0.14 | lost | -19.32 |
| 2026-12-05 | flb | Hero World Challenge: Matt Fitzpatrick wins | NO | 0.95 | - | 0.05 | open | - |
| 2026-12-04 | flb | Hero World Challenge: Si Woo Kim wins | NO | 0.97 | - | 0.03 | open | - |
| 2026-12-04 | ai | Rus / Yesypchuk wins | YES | 0.41 | 0.75 | 0.41 | lost | -20.5 |
| 2026-12-04 | ai | Ryan Griffiths wins | NO | 0.51 | 0.02 | 0.50 | open | - |
| 2026-12-04 | ai | Agustin Eduardo Cuellar Lorberg wins | NO | 0.47 | 0.25 | 0.54 | lost | -20.48 |
| 2026-12-04 | ai | Michiel De Krom wins | NO | 0.29 | 0.47 | 0.71 | lost | -20.71 |
| 2026-12-04 | ai | Hero World Challenge: Scottie Scheffler wins | NO | 0.46 | 0.43 | 0.55 | open | - |
| 2026-12-04 | flb | Franco Agamenone wins | NO | 0.88 | - | 0.12 | won | 2.47 |
| 2026-12-04 | flb | Hero World Challenge: Sam Burns wins | NO | 0.91 | - | 0.09 | open | - |
| 2026-12-03 | flb | Gaia Maduzzi wins | NO | 0.90 | - | 0.10 | won | 2.06 |
| 2026-12-03 | flb | Hero World Challenge: J.J. Spaun wins | NO | 0.97 | - | 0.03 | open | - |
| 2026-12-03 | ai | Komano / Villet wins | NO | 0.28 | 0.37 | 0.73 | won | 50.11 |
