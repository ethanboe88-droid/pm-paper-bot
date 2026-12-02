# Prediction Market Paper Bot — 2026-12-02 17:50 UTC

Fake money. Each strategy has its own fake bankroll. Win rate above breakeven in a price bucket = edge in that bucket.

## Strategy 1: AI forecasts

- Realized P&L: **$-65.27** (ROI -7.5% on $872 risked)
- Settled: 42 (won 16, 38%) | Open: 10 | Cash: $99,727.06 of $100,000
- Kalshi fees paid: $48.93 (included in all P&L above)

| Entry price | Trades | Win rate | Breakeven (incl. fees) | ROI |
|---|---|---|---|---|
| 0–15c | 7 | 0% | 11% | -100.0% |
| 15–40c | 21 | 29% | 27% | -0.3% |
| 40–60c | 12 | 67% | 49% | +27.7% |
| 60–75c | 1 | 100% | 64% | +57.1% |
| 75–85c | 1 | 100% | 81% | +23.3% |

## Strategy 2: Fade the longshot (rules only, no AI)

- Realized P&L: **$-28.64** (ROI -2.4% on $1,190 risked)
- Settled: 61 (won 56, 92%) | Open: 9 | Cash: $99,794.99 of $100,000
- Kalshi fees paid: $6.16 (included in all P&L above)

| Entry price | Trades | Win rate | Breakeven (incl. fees) | ROI |
|---|---|---|---|---|
| 85–100c | 61 | 92% | 94% | -2.4% |

## Is the AI smarter than the market?

Brier score (lower = better), 104 resolved predictions:

- AI: **0.1752**
- Market: **0.1484**
- Market is beating the AI so far

### AI calibration

| AI said | Count | Actually YES |
|---|---|---|
| 0–20% | 32 | 12% |
| 20–40% | 27 | 30% |
| 40–60% | 24 | 42% |
| 60–80% | 11 | 45% |
| 80–100% | 10 | 90% |

Total AI predictions logged: 143

## Last 20 trades

| Date | Strat | Market | Side | Price | AI | Mkt | Status | P&L |
|---|---|---|---|---|---|---|---|---|
| 2026-12-02 | flb | Greet Minnen wins | NO | 0.97 | - | 0.04 | open | - |
| 2026-12-02 | flb | Iva Ivanovic wins | NO | 0.92 | - | 0.10 | won | 1.57 |
| 2026-12-02 | ai | Jessika Ponchet wins | NO | 0.45 | 0.40 | 0.56 | won | 23.43 |
| 2026-12-02 | ai | Alvaro Peiro Serrano wins | NO | 0.80 | 0.04 | 0.20 | won | 4.53 |
| 2026-12-02 | ai | Romain Faucon wins | NO | 0.58 | 0.07 | 0.42 | won | 13.7 |
| 2026-12-02 | ai | Petr Brunclik wins | YES | 0.30 | 0.70 | 0.29 | lost | -20.78 |
| 2026-12-02 | ai | Mitchell Sheldon wins | YES | 0.17 | 0.30 | 0.16 | lost | -21.05 |
| 2026-12-02 | ai | Aidan McHugh wins | YES | 0.07 | 0.35 | 0.07 | lost | -21.25 |
| 2026-12-02 | ai | Carla Vazquez Alcudia wins | NO | 0.24 | 0.20 | 0.77 | lost | -20.98 |
| 2026-12-02 | ai | Lorenzo Berto wins | NO | 0.36 | 0.50 | 0.65 | lost | -20.69 |
| 2026-12-02 | ai | Jack Loge wins | YES | 0.30 | 0.56 | 0.29 | won | 45.22 |
| 2026-12-02 | ai | Elena-Teodora Cadar wins | NO | 0.09 | 0.37 | 0.92 | lost | -21.26 |
| 2026-12-02 | ai | Iva Ivanovic wins | YES | 0.13 | 0.50 | 0.12 | lost | -21.11 |
| 2026-12-02 | ai | Selina Dal wins | YES | 0.28 | 0.42 | 0.28 | lost | -20.89 |
| 2026-12-02 | ai | Luka Talan Lopatic wins | NO | 0.24 | 0.38 | 0.77 | lost | -20.98 |
| 2026-12-01 | flb | Hero World Challenge: Chris Gotterup wins | NO | 0.95 | - | 0.05 | open | - |
| 2026-12-01 | flb | Ioannis Kountourakis wins | NO | 0.90 | - | 0.10 | won | 2.06 |
| 2026-12-01 | ai | Federico Arnaboldi wins | YES | 0.21 | 0.36 | 0.20 | lost | -21.06 |
| 2026-12-01 | ai | ZERO A.D.: The Birth of Christ Rotten Tomatoes score? — | YES | 0.33 | 0.42 | 0.32 | open | - |
| 2026-12-01 | ai | Riya Sachdeva wins | YES | 0.08 | 0.25 | 0.07 | lost | -21.21 |
