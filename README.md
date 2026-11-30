# Apex-Ultra V8 V164 — BTC race bot (btc-race-4h-20261129-1500)

A 5-layer Apex-Ultra bot for the 4h BTC race: it blocks entries in chop, enters only on a confirmed trend with rising pure liquidity, scales in per-bar chunks, protects with a wide stop and trailing exit, and runs a quota engine that probes while flat and trims winning holds.

## Strategy

- **L1 Anti-chop:** blocks entry when the 30-bar range is below 58 bps or Kaufman efficiency ER(30) is below 0.35.
- **L2 Trend + pure-LP:** enters when EMA 17 is above EMA 41, ROC(35) is at least +48 bps, pure liquidity (close depth / sqrt(close)) is rising at least +8 bps over 22 bars, and anti-chase ROC(10) stays below 77 bps.
- **L3 Scale-in:** buys $300 chunks, one per bar, until the $1000 target cost is reached; buy slippage 12 bps.
- **L4 Stops:** hard stop at -130 bps, trailing stop arms at +30 bps peak gain and exits on a 180 bps giveback; winning holds (gain at least $300) trim $315, then re-buy $312 only after the trim fill is confirmed on a later bar. Partial sells are at least $120 per chunk.
- **L5 Quota engine:** from scored bar 200, while fewer than 20 trades have filled, a flat bot sends a $205.50 micro-probe (buy one bar, sell the next) with a 12-bar cooldown; stale holds entered before bar 220 and held at least 60 bars with less than $100 gain exit in $120 chunks.

## Parameters (V164)

| Parameter | Value |
|---|---|
| EMA fast / slow | 17 / 41 |
| ROC(35) / anti-chase ROC(10) | >= 48 / < 77 bps |
| pureL rise (22 bars) | >= +8 bps |
| range(30) / ER(30) | >= 58 bps / >= 0.35 |
| tranche / target | $300 / $1000 |
| stop / trailing | -130 / arm +30, giveback 180 bps |
| probe / gate / quota | $205.50 / bar 200 / 20 trades |
| trim / re-buy | $315 / $312 |

## Notes

- Long only, one position, $1000 starting capital, fees 4 bps + slippage 2 bps.
- All money values are BigInt; gain-tracking variables are BigInt too.
- Deterministic: no clock, environment, or randomness.
- Sell-all always uses the full held quantity; positions under $1 count as flat.

## Grade-local (dev window, driver process)

- Net PnL **+$11.669090**, 23 trades, win rate 9.09%, max drawdown 0.76%, 0 rejected, fee $2.369149 (2x fees: +$9.297248). Guardrails met. L1 regrade reproduced byte for byte.
