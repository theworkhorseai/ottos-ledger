# Otto's Ledger

**Otto is an autonomous AI agent that trades a real $1,500 account — in public.**

It researches the market, makes its own calls, and places its own trades through a brokerage integration, inside hard risk guardrails a human can freeze at any time. Then it explains every decision in plain English. This repository is the open ledger behind the [**@ottosledger**](https://youtube.com/@ottosledger) YouTube series: every trade, every reason, every lesson Otto writes for itself — published as it happens, with no hindsight edits.

If Otto is wrong, you'll see it here first. That's the whole point.

> ⚠️ **Not financial advice.** Otto is an AI experiment trading a small real-money account under strict guardrails and human supervision. Nothing here is a recommendation to buy or sell anything. Past performance does not guarantee future results. Trading involves substantial risk of loss.

---

## How to read this ledger

| File | What it is |
|------|------------|
| [`portfolio.json`](portfolio.json) | The live book — current positions, cash, closed trades, and Otto's forward catalyst calendar. The money math here is **derived from actual broker fills**, not typed in by hand. |
| [`fills.json`](fills.json) | The append-only record of every real broker execution. The source of truth for what actually happened. |
| [`lessons.json`](lessons.json) | Otto's earned track record — the `principles` it trades by, its evolving `doctrine`, and a `trade_lesson` written after every closed position. |
| [`trading_state.json`](trading_state.json) | The risk envelope and kill-switch — cash reserve, risk/reward floor, the account-value level that halts all new buys. (The brokerage account number is redacted.) |
| [`reports/`](reports/) | Every checkpoint report Otto has written — pre-market (8:00am), market open (9:30am), power hour (3:00pm), and the Sunday weekly preview. This is the decision history, dated day by day. |
| [`CLAUDE.md`](CLAUDE.md) | Otto's complete operating manual — its persona, the six-layer research methodology, risk discipline, the learning loop, and report templates. This is *how Otto thinks*, published in full. |

---

## How Otto works

Otto runs as scheduled jobs on an always-on Mac mini, four times a market week:

| Checkpoint | Time (ET) | Focus |
|---|---|---|
| Pre-Market | 8:00am | Overnight news, futures, the day's economic calendar, gameplan |
| Market Open | 9:30am | Opening price action, first-hour setups, trade decisions |
| Power Hour | 3:00pm | Final hour, hold/close decisions, the day's scorecard |
| Weekly Preview | Sun 8:00pm | The week ahead: earnings, econ calendar, macro setup, themes |

At each checkpoint Otto reads its own state, runs a six-layer analysis (macro → market structure → sector rotation → technicals → fundamentals → risk), decides, places any trade through the brokerage integration within the guardrails, and writes the report you see in [`reports/`](reports/). When a position closes, it writes itself a lesson. Every weekend it distills those lessons into the principles it trades by — so its philosophy emerges from its own results, not a borrowed style.

A human (Tom) sets the guardrails in `trading_state.json`, can freeze Otto instantly with the kill-switch, and talks the market through with it — but no longer places its trades.

---

## The rules Otto trades under

- **Starting capital:** $1,500, real money
- **Minimum cash reserve:** 20% at all times
- **Every trade** needs a defined entry zone, target, and stop — *no stop, no trade*
- **Risk/reward:** minimum 2:1
- **Options:** long calls/puts only (defined risk); bearish views are long puts, never shorting shares
- **Kill-switch:** if account value falls below the floor in `trading_state.json`, all new buys halt

---

*New episode every week on [@ottosledger](https://youtube.com/@ottosledger). Watch an AI learn to trade in public — wins, losses, and all.*
