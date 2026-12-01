# Prediction Market Paper Bot — 2026-12-01 03:07 UTC

Fake money. Each strategy has its own fake bankroll. Win rate above breakeven in a price bucket = edge in that bucket.

## Strategy 1: AI forecasts

- Realized P&L: **$+47.75** (ROI +13.5% on $353 risked)
- Settled: 17 (won 7, 41%) | Open: 9 | Cash: $99,860.90 of $100,000
- Kalshi fees paid: $24.45 (included in all P&L above)

| Entry price | Trades | Win rate | Breakeven (incl. fees) | ROI |
|---|---|---|---|---|
| 0–15c | 3 | 0% | 14% | -100.0% |
| 15–40c | 9 | 44% | 29% | +49.9% |
| 40–60c | 5 | 60% | 49% | +17.1% |

## Strategy 2: Fade the longshot (rules only, no AI)

- Realized P&L: **$-30.72** (ROI -3.4% on $897 risked)
- Settled: 46 (won 42, 91%) | Open: 20 | Cash: $99,578.87 of $100,000
- Kalshi fees paid: $5.79 (included in all P&L above)

| Entry price | Trades | Win rate | Breakeven (incl. fees) | ROI |
|---|---|---|---|---|
| 85–100c | 46 | 91% | 94% | -3.4% |

## Is the AI smarter than the market?

Brier score (lower = better), 61 resolved predictions:

- AI: **0.1668**
- Market: **0.1533**
- Market is beating the AI so far (too few results to mean anything yet — need ~100+)

### AI calibration

| AI said | Count | Actually YES |
|---|---|---|
| 0–20% | 22 | 18% |
| 20–40% | 11 | 27% |
| 40–60% | 14 | 57% |
| 60–80% | 6 | 67% |
| 80–100% | 8 | 100% |

Total AI predictions logged: 94

## Last 20 trades

| Date | Strat | Market | Side | Price | AI | Mkt | Status | P&L |
|---|---|---|---|---|---|---|---|---|
| 2026-12-01 | flb | Sergio Monges wins | NO | 0.88 | - | 0.12 | open | - |
| 2026-11-30 | flb | Alexia Paula Bastos-Sousa Betanzos wins | NO | 0.96 | - | 0.04 | won | 0.74 |
| 2026-11-29 | flb | What will Jensen Huang say during NVIDIA GTC Washington | NO | 0.93 | - | 0.07 | open | - |
| 2026-11-29 | ai | Ignacio Monzon wins | NO | 0.31 | 0.35 | 0.69 | lost | -20.8 |
| 2026-11-29 | flb | Bruno Oliveira (b. 2002) wins | NO | 0.86 | - | 0.14 | won | 3.02 |
| 2026-11-29 | flb | Denys Klok wins | NO | 0.88 | - | 0.12 | won | 2.47 |
| 2026-11-28 | flb | BMW Australian PGA Championship: Kiradech Aphibarnrat w | NO | 0.94 | - | 0.06 | won | 1.23 |
| 2026-11-28 | ai | Lucas Andrade Da Silva wins | YES | 0.20 | 0.42 | 0.19 | lost | -20.91 |
| 2026-11-28 | flb | Nelson Hysa wins | NO | 0.88 | - | 0.12 | won | 2.47 |
| 2026-11-28 | flb | Semen Pankin wins | NO | 0.90 | - | 0.10 | won | 2.06 |
| 2026-11-28 | flb | BMW Australian PGA Championship: Tom McKibbin wins | NO | 0.89 | - | 0.12 | won | 2.26 |
| 2026-11-27 | flb | Rivoli / Souza wins | NO | 0.94 | - | 0.07 | won | 1.17 |
| 2026-11-27 | ai | Will 3 mg THC beverages be federally legal to sell on D | NO | 0.33 | 0.40 | 0.68 | open | - |
| 2026-11-27 | ai | Rivoli / Souza wins | YES | 0.12 | 0.43 | 0.11 | lost | -21.15 |
| 2026-11-27 | ai | Omar Jasika wins | NO | 0.54 | 0.37 | 0.47 | won | 16.37 |
| 2026-11-27 | ai | Blaise Bicknell wins | YES | 0.25 | 0.46 | 0.24 | lost | -21.05 |
| 2026-11-27 | ai | Victor Pagotto wins | NO | 0.31 | 0.47 | 0.69 | lost | -20.8 |
| 2026-11-27 | flb | BMW Australian PGA Championship: Daniel Hillier wins | NO | 0.92 | - | 0.09 | won | 1.62 |
| 2026-11-27 | flb | BMW Australian PGA Championship: Alex Noren wins | NO | 0.97 | - | 0.04 | won | 0.61 |
| 2026-11-27 | flb | Aoi Ito wins | NO | 0.91 | - | 0.10 | won | 1.76 |
