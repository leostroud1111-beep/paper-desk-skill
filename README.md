# Paper Desk — Clean v2 (4 live-price desks)

Paper trading only. No real money, no sign-ups, no keys.

## The 4 desks

| Desk | Prices | What it trades |
|---|---|---|
| Prediction | Polymarket public API (real prices) | Yes/no markets, $1 bets |
| Stocks | Yahoo Finance daily (real prices) | SPY, QQQ, IWM, NVDA, MSFT, AAPL, AMZN, META |
| Crypto | Yahoo Finance daily (real prices) | BTC, ETH, SOL, LINK (no memecoins) |
| Forex | Yahoo Finance daily (real prices) | 6 major pairs, long or short |

Each desk has 5 runs (A–E) × $40 = $200 per desk, $800 total.

## Why only these 4

The earlier version listed 8 or 9 desks. Some of them weren't what their names said:

- **Real Estate** and **PE/VC** only traded REIT stocks and listed private-equity firms (BX, KKR…). Their "flip" and "angel" simulations never actually opened, and their return was hard-coded to 0.
- **Commodities** was the same futures engine again under another name.
- **Futures**: $40 can't cover margin on a real futures contract, so it only ever tested a tiny slice.
- **Options**: prices came from a Black-Scholes formula, not a real options chain, and $40 can't buy a real 100-share contract.

This version keeps only desks where a $40 paper run on free live prices is honest.

## Rules

- **Settled vs open.** Settled = closed trades. Settled P&L includes the entry fee and the exit fee. The verdict's headline "settled $X" only moves when a trade closes. Open gains or losses are shown separately as "open price move" and are never counted as proven.
- **Fees.** Stocks $0.02 + 0.05% per side. Crypto $0.10 + 0.10% per side. Forex $0.05 + 0.02% per side. Prediction: 1¢ per share worse than the displayed price.
- **Position size.** Stocks and crypto $20 per position, forex up to $24 (60% of a run's cash). Max 2 open per run, 1 new per scan.
- **Exits.** Trend flip, −8% stop, +15% target, or 30 days.
- **Runs A–E.** Stocks/crypto/forex runs use trend lookbacks of 10, 20, 30, 50 and 40 days. Prediction runs are 5 different strategies:
  - A: favorite priced 0.55–0.69
  - B: favorite priced 0.70–0.85
  - C: near coin flip, side priced 0.45–0.55
  - D: favorite priced 0.70–0.85 that ends within 3 days (soonest first)
  - E: underdog priced 0.15–0.40
- **Kill switch ($32).** Judged on settled equity only, so an open dip can't kill a run. If settled equity falls to $32 or less, the run's open positions are closed at the fresh live price (paying the exit fee) and the run is marked KILLED. If a price isn't fresh, the run shows KILL PENDING and closes on the next scan that has fresh prices. Nothing is left frozen.
- **Stale prices.** If a price fetch fails, the old price is never reused. That symbol isn't traded or exited that scan, and the verdict lists a STALE warning.
- **Judging.** Look at settled dollars after about 30 days. Don't call a strategy good on fewer than 30 settled trades.

## Install

Needs Python 3.8+ and internet. No packages to install.

```
unzip muse-paper-desk-v2-clean.zip
cd paper-desk-clean
bash scripts/install.sh
```

This runs both desks once. State goes to `state.json` and `prediction_state.json`, verdicts to `verdict.md` and `prediction_verdict.md`, all in the package folder. To keep them somewhere else, set `PAPER_DESK_HOME=/some/folder`.

## Scheduling

Nothing schedules itself. Pick one:

**cron** (Linux/macOS), scan every 6 hours:

```
0 */6 * * * cd /path/to/paper-desk-clean && python3 scripts/engine.py >> scan.log 2>&1 && python3 scripts/prediction.py >> scan.log 2>&1
```

**An AI agent** (Muse, Grok Bot, Claude, etc.): give it this folder and say "set up paper desks". It should run `scripts/install.sh` once, then schedule `python3 scripts/engine.py` and `python3 scripts/prediction.py` every 6 hours, and report `verdict.md` plus `prediction_verdict.md` twice a week. Any daily learning notes or weekly code checks are optional agent routines, not part of this code.

## Test

```
python3 tests/test_desk.py
```

Checks fee accounting to the penny, the kill switch, stale-price handling, and that the prediction runs use different strategies. It uses fake prices and doesn't touch your state files.

## Mistakes log

Every losing closed trade on all 4 desks is appended to `mistakes.csv` (in the same folder as the state files). Rows are never rewritten or deleted. Each row records:

- desk, run, instrument, side
- **entry thesis**: the rule that opened it (trend lookback and momentum, or prediction strategy and price)
- entry and exit price, **exit reason**, size
- price P&L, **entry cost, exit cost**, total cost, net P&L, days held
- **failure category**: `stopped_out`, `trend_reversed`, `time_exit_loss`, `wrong_outcome`, `kill_switch_close`, `costs_ate_profit` (price went the right way but costs made it a loss), or `other_loss`

Summary by desk and category:

```
python3 scripts/mistakes.py
```
