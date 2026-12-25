![The Divergence Ledger — preview](assets/preview.png)

![Vintage banner](assets/banner.jpg)

# The Divergence Ledger

**Live:** https://thebullbrew.github.io/crypto-divergence-ledger/

*Blockchain liquidity, counted honestly — what impermanent loss really costs a 50/50 pool, and whether fees and farming rewards actually pay it back.*

## What it does

A ledger for anyone providing liquidity to a classic 50/50 pool. Enter the deposit, each token's price change over the hold, the trading-fee APY, the farming APY, the hold length, and gas/exit costs. The tool computes impermanent loss exactly, credits the rewards, and stamps one of its seals: **LP WINS**, **HOLD WINS**, **DEAD HEAT**, **IL EATS IT**, or **NO DIVERGENCE**.

On the sample defaults — Token A triples (+200%) while Token B sits flat, with 6% fees and 5% farming over one year — impermanent loss is −13.40% (−$2,679 on $10,000), rewards repay most but not all of it, and holding wins by $824. The pool would need to pay 15.8% a year to tie.

## The method

- Holding grows with the arithmetic mean of the two prices; a constant-product 50/50 pool grows with the geometric mean. The gap between them is impermanent loss.
- Fees and farming rewards are compounded on the LP position over the hold, then gas and exit costs are charged, for an all-in LP-vs-hold number.
- The break-even APY solves for the total reward rate at which the pool, after gas, exactly ties holding.
- A divergence sweep (1× to 10× price-ratio moves) shows the loss and the reward rate needed to cover it at each step.

## Fine print

Demo calculator. Sample and user-entered figures only — no wallet connects, no keys, no funds, no pool is endorsed or rated, and nothing here is a price prediction. Concentrated-liquidity and weighted pools diverge differently; this ledger covers the classic 50/50 pool. Not financial advice.

## Run it

Open `docs/index.html` in any browser, or serve the `docs/` folder with any static host. Installable as a PWA; works offline after the first visit.
