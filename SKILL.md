# Paper Desk — Clean v2 (skill instructions)

Paper only. No real money, no funding, no sign-ups, no purchases.

## Trigger
The user says "paper desks", "set up paper desks", shares this folder, or asks for desk verdicts.

## Setup
1. Run `bash scripts/install.sh` from this folder. It runs both scripts once. Files are written to this folder, or to `$PAPER_DESK_HOME` if set.
2. Schedule scans every 6 hours: `python3 scripts/engine.py` and `python3 scripts/prediction.py`. Use cron or the agent's own scheduler. Nothing schedules itself.
3. Optional, only if the user wants reports: twice a week, send the contents of `verdict.md` and `prediction_verdict.md`, nothing else. Any daily learning notes or weekly code review are optional agent routines; this code does not do them.

## Desks (4)
Each desk: 5 runs A–E × $40 = $200. Kill switch $32 per run, judged on settled equity.

- **Prediction** (`prediction.py`): Polymarket real prices. $1 bets, $0.50 once settled equity is $48+. Max 5 open per run, 1 new bet per scan. 1¢ per share cost. Runs:
  - A favorite 0.55–0.69
  - B favorite 0.70–0.85
  - C near coin flip 0.45–0.55
  - D favorite 0.70–0.85 ending within 3 days, soonest first
  - E underdog 0.15–0.40
- **Stocks, Crypto, Forex** (`engine.py`): Yahoo Finance real daily prices. Trend lookbacks A 10, B 20, C 30, D 50, E 40 days. Max 2 open per run, 1 new per scan. Exit on trend flip, −8%, +15%, or 30 days. Fees and slippage on entry and exit. Crypto is BTC/ETH/SOL/LINK only. Forex may go short.

Not included on purpose: Real Estate, PE/VC, Commodities, Futures, Options. The old Real Estate and PE/VC desks were stock trades plus simulations that never ran. Commodities duplicated futures. $40 can't cover futures margin or a real options contract, and the old options prices were formula-modeled, not real.

## Accounting
- Settled = closed. Settled P&L includes entry and exit fees.
- Headline "settled $X" = start + settled P&L. It only changes when trades close.
- Open price moves are shown separately and are not proven.
- Kill switch: if settled equity ≤ $32, open positions are closed at fresh live prices with exit fees and the run is KILLED. If prices aren't fresh, it shows KILL PENDING until they are.
- Failed fetch: never reuse an old price. Skip that symbol and show a STALE warning.

## Reporting rules
- Plain dollars: start, settled, made/lost.
- Never call open gains green or proven.
- Judge after about 30 days of settled trades. No claims under 30 settled trades per run.
- Report warnings (STALE, KILL PENDING) to the user.

## Share
Zip this folder and send it. The recipient unzips it and follows the README.

## Mistakes log
Every losing closed trade across Prediction, Stocks, Crypto and Forex is appended to `mistakes.csv` with entry thesis, exit reason, entry/exit costs, net P&L and a failure category. Append-only. `python3 scripts/mistakes.py` prints counts by desk and category. Use it to find repeated failure patterns; don't change rules off one or two losses.
