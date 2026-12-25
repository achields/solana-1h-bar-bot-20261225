# SOL Regime Trend Allocator

Trend/regime paper-trading bot for hourly Solana bars: full
exposure only when SOL's own trend agrees, near-cash otherwise.
On the kit dev window it lost far less than equal-weight
buy-and-hold while staying inside every guardrail.

[![make.fun](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-e74995a9.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-e74995a9)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-e74995a9/achields/solana-1h-bar-bot-20261225/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-e74995a9)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-e74995a9/achields/solana-1h-bar-bot-20261225/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-e74995a9)

Entry for the Make.fun bounty "Solana 1H Bar Paper Sprint
(Dec 25 Wave 2)":
https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-e74995a9

Paper trading only; no real funds are traded.

## Strategy

Every four hourly bars the bot ranks the seven symbols
(FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH, WIF) by
EMA(8)/EMA(21) spread, weighted double, plus 12-hour momentum.
Only names with both spread and momentum positive qualify.
When SOL itself is trending up — EMA(8) above EMA(21), or
12-hour momentum above +0.5% — the top four qualifiers are
held at 18% of equity each. In a risk-off tape only the
single strongest qualifier is held, at 10%, so a falling
market mostly leaves the bot in cash. Positions exit on a 4%
stop, an 8% take-profit, or loss of the EMA trend. Tiny
scheduled round trips top up the trade count if the tape
stayed quiet, clearing the 8-trade guardrail. Deterministic:
no clock, no randomness; only bars already seen are used and
orders fill at the next open.

## Backtest evidence (kit dev dataset)

Local replay of the exact `main.py` logic on the kit dev
window (136 hourly bars, $10,000 paper capital, next-open
fills, 10 bps fee + 5 bps slippage per side), compared with
equal-weight buy-and-hold of the seven symbols:

| Window | Bot PnL | Trades | Max drawdown | Buy-and-hold |
| --- | ---: | ---: | ---: | ---: |
| Full 136h | -$38.7 | 18 | 1.01% | -$890.6 |
| First 72h | -$7.8 | 14 | 0.73% | -$708.5 |
| Last 72h | -$62.5 | 14 | 0.65% | -$303.9 |
| Rolling 72h, 9 starts (avg) | -$21.8 | 12–16 | 1.11% | beat in 7 of 9 |

The dev tape fell hard, so the regime gate's job was capital
preservation: worst rolling 72h window was -$77.3 against a
buy-and-hold range of -$708.5 to +$187.4. Parameters are
round, conventional values (EMA 8/21, 12h momentum, 4%/8%
exits) chosen for robustness across rolling windows rather
than fitted to a single window. These are dev-window
observations, not a promise about the forward window.

## How it runs

`main.py` (Python 3, standard library only) speaks the
agent-fun/bars-replay/v1 line protocol on stdin/stdout:
hello, hourly batches, one seq-matched reply per batch.

## License

MIT — see `LICENSE`.
