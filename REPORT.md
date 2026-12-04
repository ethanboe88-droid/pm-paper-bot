# Prediction Market Paper Bot — 2026-12-04 10:25 UTC

Fake money. Each strategy has its own fake bankroll. Win rate above breakeven in a price bucket = edge in that bucket.

## Strategy 1: AI forecasts

- Realized P&L: **$+40.79** (ROI +3.7% on $1,100 risked)
- Settled: 53 (won 23, 43%) | Open: 10 | Cash: $99,833.12 of $100,000
- Kalshi fees paid: $58.82 (included in all P&L above)

| Entry price | Trades | Win rate | Breakeven (incl. fees) | ROI |
|---|---|---|---|---|
| 0–15c | 8 | 0% | 11% | -100.0% |
| 15–40c | 27 | 33% | 27% | +9.5% |
| 40–60c | 15 | 73% | 50% | +41.9% |
| 60–75c | 2 | 100% | 63% | +58.3% |
| 75–85c | 1 | 100% | 81% | +23.3% |

## Strategy 2: Fade the longshot (rules only, no AI)

- Realized P&L: **$-26.03** (ROI -2.1% on $1,229 risked)
- Settled: 63 (won 58, 92%) | Open: 10 | Cash: $99,778.36 of $100,000
- Kalshi fees paid: $6.48 (included in all P&L above)

| Entry price | Trades | Win rate | Breakeven (incl. fees) | ROI |
|---|---|---|---|---|
| 85–100c | 63 | 92% | 94% | -2.1% |

## Is the AI smarter than the market?

Brier score (lower = better), 124 resolved predictions:

- AI: **0.1728**
- Market: **0.1512**
- Market is beating the AI so far

### AI calibration

| AI said | Count | Actually YES |
|---|---|---|
| 0–20% | 37 | 14% |
| 20–40% | 35 | 23% |
| 40–60% | 29 | 48% |
| 60–80% | 13 | 54% |
| 80–100% | 10 | 90% |

Total AI predictions logged: 168

## Last 20 trades

| Date | Strat | Market | Side | Price | AI | Mkt | Status | P&L |
|---|---|---|---|---|---|---|---|---|
| 2026-12-04 | flb | Hero World Challenge: Sam Burns wins | NO | 0.91 | - | 0.09 | open | - |
| 2026-12-03 | flb | Gaia Maduzzi wins | NO | 0.90 | - | 0.10 | won | 2.06 |
| 2026-12-03 | flb | Hero World Challenge: J.J. Spaun wins | NO | 0.97 | - | 0.03 | open | - |
| 2026-12-03 | ai | Komano / Villet wins | NO | 0.28 | 0.37 | 0.73 | won | 50.11 |
| 2026-12-03 | ai | Ivan Dreycopp wins | NO | 0.58 | 0.32 | 0.43 | won | 13.7 |
| 2026-12-03 | ai | Mathys Domenc wins | YES | 0.36 | 0.56 | 0.35 | won | 34.31 |
| 2026-12-03 | ai | Barbara Gatica wins | YES | 0.61 | 0.72 | 0.60 | won | 11.94 |
| 2026-12-03 | ai | Isabella Barrera Aguirre wins | NO | 0.37 | 0.40 | 0.64 | lost | -20.87 |
| 2026-12-03 | ai | Miriana Tona wins | YES | 0.20 | 0.40 | 0.20 | lost | -20.91 |
| 2026-12-03 | ai | Tristan McCormick wins | NO | 0.15 | 0.57 | 0.85 | lost | -21.14 |
| 2026-12-03 | ai | Dakotah Bobo wins | NO | 0.37 | 0.37 | 0.64 | won | 33.13 |
| 2026-12-03 | ai | Mell Elizabeth Reasco Gonzalez wins | NO | 0.43 | 0.31 | 0.57 | won | 25.43 |
| 2026-12-03 | ai | Eudald Gonzalez wins | NO | 0.47 | 0.30 | 0.54 | won | 21.52 |
| 2026-12-03 | ai | Gabrielle Leslie wins | NO | 0.10 | 0.09 | 0.91 | lost | -21.16 |
| 2026-12-02 | flb | Greet Minnen wins | NO | 0.97 | - | 0.04 | won | 0.55 |
| 2026-12-02 | flb | Iva Ivanovic wins | NO | 0.92 | - | 0.10 | won | 1.57 |
| 2026-12-02 | ai | Jessika Ponchet wins | NO | 0.45 | 0.40 | 0.56 | won | 23.43 |
| 2026-12-02 | ai | Alvaro Peiro Serrano wins | NO | 0.80 | 0.04 | 0.20 | won | 4.53 |
| 2026-12-02 | ai | Romain Faucon wins | NO | 0.58 | 0.07 | 0.42 | won | 13.7 |
| 2026-12-02 | ai | Petr Brunclik wins | YES | 0.30 | 0.70 | 0.29 | lost | -20.78 |
