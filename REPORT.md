# Prediction Market Paper Bot — 2026-12-02 13:12 UTC

Fake money. Each strategy has its own fake bankroll. Win rate above breakeven in a price bucket = edge in that bucket.

## Strategy 1: AI forecasts

- Realized P&L: **$+21.27** (ROI +3.7% on $582 risked)
- Settled: 28 (won 11, 39%) | Open: 24 | Cash: $99,523.06 of $100,000
- Kalshi fees paid: $48.93 (included in all P&L above)

| Entry price | Trades | Win rate | Breakeven (incl. fees) | ROI |
|---|---|---|---|---|
| 0–15c | 4 | 0% | 12% | -100.0% |
| 15–40c | 14 | 36% | 28% | +27.0% |
| 40–60c | 9 | 56% | 48% | +8.3% |
| 60–75c | 1 | 100% | 64% | +57.1% |

## Strategy 2: Fade the longshot (rules only, no AI)

- Realized P&L: **$-31.58** (ROI -2.7% on $1,151 risked)
- Settled: 59 (won 54, 92%) | Open: 10 | Cash: $99,772.44 of $100,000
- Kalshi fees paid: $6.11 (included in all P&L above)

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

Total AI predictions logged: 143

## Last 20 trades

| Date | Strat | Market | Side | Price | AI | Mkt | Status | P&L |
|---|---|---|---|---|---|---|---|---|
| 2026-12-02 | flb | Iva Ivanovic wins | NO | 0.92 | - | 0.10 | open | - |
| 2026-12-02 | ai | Jessika Ponchet wins | NO | 0.45 | 0.40 | 0.56 | open | - |
| 2026-12-02 | ai | Alvaro Peiro Serrano wins | NO | 0.80 | 0.04 | 0.20 | open | - |
| 2026-12-02 | ai | Romain Faucon wins | NO | 0.58 | 0.07 | 0.42 | open | - |
| 2026-12-02 | ai | Petr Brunclik wins | YES | 0.30 | 0.70 | 0.29 | open | - |
| 2026-12-02 | ai | Mitchell Sheldon wins | YES | 0.17 | 0.30 | 0.16 | open | - |
| 2026-12-02 | ai | Aidan McHugh wins | YES | 0.07 | 0.35 | 0.07 | open | - |
| 2026-12-02 | ai | Carla Vazquez Alcudia wins | NO | 0.24 | 0.20 | 0.77 | open | - |
| 2026-12-02 | ai | Lorenzo Berto wins | NO | 0.36 | 0.50 | 0.65 | open | - |
| 2026-12-02 | ai | Jack Loge wins | YES | 0.30 | 0.56 | 0.29 | open | - |
| 2026-12-02 | ai | Elena-Teodora Cadar wins | NO | 0.09 | 0.37 | 0.92 | open | - |
| 2026-12-02 | ai | Iva Ivanovic wins | YES | 0.13 | 0.50 | 0.12 | open | - |
| 2026-12-02 | ai | Selina Dal wins | YES | 0.28 | 0.42 | 0.28 | open | - |
| 2026-12-02 | ai | Luka Talan Lopatic wins | NO | 0.24 | 0.38 | 0.77 | open | - |
| 2026-12-01 | flb | Hero World Challenge: Chris Gotterup wins | NO | 0.95 | - | 0.05 | open | - |
| 2026-12-01 | flb | Ioannis Kountourakis wins | NO | 0.90 | - | 0.10 | won | 2.06 |
| 2026-12-01 | ai | Federico Arnaboldi wins | YES | 0.21 | 0.36 | 0.20 | lost | -21.06 |
| 2026-12-01 | ai | ZERO A.D.: The Birth of Christ Rotten Tomatoes score? — | YES | 0.33 | 0.42 | 0.32 | open | - |
| 2026-12-01 | ai | Riya Sachdeva wins | YES | 0.08 | 0.25 | 0.07 | lost | -21.21 |
| 2026-12-01 | ai | Avengers: Doomsday Rotten Tomatoes score? — Above 80 | YES | 0.41 | 0.58 | 0.39 | open | - |
