# DeadTape — Solana DEX Backtester Without Survivorship Bias

**Live app:** https://richat1801.github.io/deadtape/

Every backtester looks brilliant on tokens that survived. DeadTape tests trading
strategies on **real Solana pool history — including tokens that have since died**.
Paste a mint, pick a rule, and watch it trade candle by candle against buy & hold,
with pool fees and slippage charged on every fill and the cost assumptions printed
next to every result.

Built for the **CoinGecko Long Tail Hackathon — Trading & Financial Markets track**
(Superteam Earn). This is the listing's own suggested idea #1: *"DEX strategy
backtester without survivorship bias… with fees and slippage assumptions shown
next to every result."*

## Why the dead matter

Most backtests quietly suffer from **survivorship bias**: datasets only contain
tokens still trading today, because dead tokens vanish from listings. Rules that
"worked" on the survivors often blew up on the thousands of tokens that went to
zero. CoinGecko still serves the pool history of dead tokens — so DeadTape keeps
them in the dataset. The preset list makes the point unavoidable:

- **BONK, JUP, WIF** — survivors.
- **LIBRA** ☠ — promoted by Argentina's president on 14 Feb 2025, peaked at a
  ~$4.6B market cap, and insiders pulled ~$107M of liquidity within hours.
  ~99% of its traders lost money. On DeadTape you can run Dip Recovery on it and
  watch the strategy go 0-for-10 for **−60.1%** while buy & hold loses **−94.4%**.
  The EMA Crossover, by contrast, survives LIBRA the boring way: it never buys.

Any other Solana mint can be pasted in — alive or dead.

## Features

- **Three honest strategies** with adjustable parameters:
  - *EMA Crossover* — fast/slow EMA trend filter.
  - *Dip Recovery* — buy a plunge below the EMA as it turns up; take profit at a
    target, bail if the dip resumes (the logic family behind our BTC bot).
  - *Momentum* — ride lookback returns above a threshold, exit on rollover.
- **Real costs, always visible** — pool fee and slippage sliders (defaults
  0.25% + 0.50% per side) are applied to *every* fill, and the exact assumptions
  are printed under the chart of every result.
- **Full risk picture** — strategy return vs buy & hold, max drawdown for both,
  closed trades, win rate, time in market, a trade-by-trade log, and an equity
  curve with gradient fill, buy/sell markers, and a hover/touch crosshair.
- **No look-ahead** — signals are decided on a candle's close and filled at the
  *next* candle's open.
- **Daily or 4-hour candles**, paginated as far back as the pool's history goes.
- **Paper only** — no wallet connection, no signing, no real trades. Ever.

## Setup

No build step, no dependencies — one static HTML file.

- **Use it live:** https://richat1801.github.io/deadtape/
- **Run locally:** clone this repo and open `index.html` in a browser, or serve
  the folder (`npx serve .`, `python3 -m http.server`, …).
- **Optional CoinGecko API key:** expand *"Optional: use your own CoinGecko API
  key"* in the app and paste a Demo/Analyst key. It is stored only in your
  browser's localStorage and routes requests through CoinGecko's keyed onchain
  API for higher limits and deeper history. Without a key, DeadTape uses the
  free public GeckoTerminal API (with retry/backoff and a 60-second cache to
  survive its shared per-IP rate limits).

## How CoinGecko is used

All market data comes from CoinGecko's onchain API (GeckoTerminal):

- `GET /networks/solana/tokens/{mint}/pools` — find the token's Solana pools;
  DeadTape trades the deepest one by USD reserve (with a fallback: if that
  pool's OHLCV series starts long after the pool was created — a real issue
  with some Meteora DLMM pools — it tries the next pools and keeps the series
  with the best history coverage).
- `GET /networks/solana/pools/{pool}/ohlcv/{day|hour}` — real OHLCV history,
  paginated backwards with `before_timestamp` (up to 4 pages daily, 2 pages at
  4-hour aggregation).
- Keyless base: `https://api.geckoterminal.com/api/v2`. With a user key:
  `https://api.coingecko.com/api/v3/onchain` with the `x-cg-demo-api-key`
  header.

Crucially, CoinGecko retains OHLCV for pools whose tokens have died — that
retention is what makes a survivorship-bias-free backtester possible at all.

## How Solana is used

Everything traded here is a **Solana** token in a **Solana** DEX pool (Raydium,
Meteora, Orca, …). The mint addresses, pool addresses, and the entire price
history are Solana onchain data served by CoinGecko. DeadTape is read-only: it
connects no wallet and submits no transactions.

## Methodology

1. Signals are computed from closes only, up to and including candle *i*.
2. A signal change is executed at candle *i+1*'s **open** — never at the price
   that produced the signal (no look-ahead).
3. Buys fill at `open × (1 + slippage)`, sells at `open × (1 − slippage)`; the
   pool fee is deducted from every fill's value.
4. Positions are all-in/all-out with the full paper balance (default $10,000).
5. Equity is marked to market at every close. Max drawdown is the worst
   peak-to-trough decline of that equity curve.
6. A position still open when the data ends is closed at the final close (with
   costs) and flagged `CLOSE · END OF DATA` in the trade log.
7. Buy & hold is charged the same entry costs, so the comparison is fair.

## Limitations (stated plainly)

- **Free-tier history depth.** The keyless API returns ~183 days of daily
  candles per request; DeadTape paginates (max 4 pages ≈ up to ~2 years, pool
  permitting). A CoinGecko key raises limits and depth.
- **Sparse dead-token series.** GeckoTerminal drops zero-volume days, so dead
  tokens have irregular candle spacing (LIBRA: 57 daily candles over 9 months).
  The engine treats candles as sequential bars; calendar-time metrics (CAGR)
  are therefore not reported.
- **Pool prices are pool prices.** OHLCV is derived from one pool's trades;
  thin pools can print wild wicks, and Meteora DLMM `reserve_in_usd` figures
  can overstate real depth. Cross-check anything important.
- **One pool, one venue.** Results don't model routing, MEV, failed
  transactions, or liquidity vanishing mid-trade — on a real rug, you often
  could not have sold at *any* of these prices. DeadTape's dead-token losses
  are, if anything, optimistic.
- Backtest results — good or bad — do not predict future returns.

## Disclaimer

DeadTape is an educational paper-trading simulator built for a hackathon.
Nothing here is financial advice. Never risk money on the output of a backtest —
especially not one run on memecoins.
