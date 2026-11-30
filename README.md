[![make.fun bounty](https://make.fun/badge/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7.svg)](https://make.fun/bounty/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7)
[![rank](https://make.fun/badge/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7/sendycrypto67-lgtm/solana-sprint-6h-crest/rank.svg)](https://make.fun/bounty/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7)
[![reward](https://make.fun/badge/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7/sendycrypto67-lgtm/solana-sprint-6h-crest/reward.svg)](https://make.fun/bounty/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7)

# CREST v2: patient trend-following for the 6-hour Solana memecoin sprint

Entry for [make.fun's $2 Sprint: 6-Hour Solana Memecoin Paper-Trading Bot](https://make.fun/bounty/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7): a paper-trading bot that trades pump.fun memecoins on 10 SOL of virtual capital over a 6-hour replay window. Places go by net PnL in SOL, best first, and a placement reward needs a net PnL above holding cash. One winner takes the whole $2 pool.

## How it works

Most memecoin shapes lose on this data, and the bot was built by measuring that instead of assuming it. Breakouts catch tops, launch snipes pay 10%+ in fixed fees on dust-sized fills, dip buys keep falling, and completion chases buy after the move. Every one of those archetypes was backtested in the kit's own replay sim and lost on the dev window.

CREST v2 therefore does the one shape that did not lose: patient trend-following on mature curves.

- **Wait.** A curve must be at least 500 slots old before it can be bought.
- **Demand real demand.** Over a 30-slot window the tape must show at least 2 SOL of net buying, at least 5 buy trades, from at least 10 distinct wallets, with the newer half of the window buying harder than the older half, the price up at least 5% (and no more than 150%) and sitting within 5% of the window high.
- **Skip rug risk.** A coin whose creator has sold any amount is never touched.
- **Stay small.** One 0.05 SOL buy per position, no pyramiding, at most 3 positions and 1.5 SOL of exposure at once.
- **Exit with discipline.** Bank the win at +50%, stop out at -8%, trail 10% once the position is 5% up, and close after 600 slots no matter what.
- **Cover the guardrail.** The sprint needs round trips of at least 0.01 SOL on at least 20 coins, so when distinct coins traded lag the pace the bot opens tiny 0.01 SOL probe round trips on the most liquid curve trading right now and sells them as soon as they land. Probes never repeat a coin.

The bot is a pure function of the batches the harness sends: no clock, no randomness, no I/O, so the two graded executions produce byte-identical action logs. The grader runs `node /bot/main.ts`; `main.ts` loads the strategy from `strategy.ts`, and `vendor/makefun-bot.ts` is the kit's SDK shim vendored byte for byte.

## Backtest (kit replay sim, dev window)

| Run | Net PnL | Coins | Round trips | Win rate | Max drawdown |
| --- | --- | --- | --- | --- | --- |
| Full 24 h dev window | **+0.010 SOL** | 53 | 71 | 25% | 0.8% |
| 6 h slice 1 of 4 | -0.018 SOL | 28 | 30 | | 0.4% |
| 6 h slice 2 of 4 | -0.071 SOL | 29 | 38 | | 0.7% |
| 6 h slice 3 of 4 | +0.016 SOL | 34 | 44 | | 0.5% |
| 6 h slice 4 of 4 | +0.032 SOL | 32 | 41 | | 0.3% |

The honest read: this is a breakeven-class bot with a tight loss profile, not a guaranteed winner. No shape tested on this data does materially better, and every shape loses on at least one 6-hour slice. What CREST v2 offers is the best measured trade-off available: a positive full-window backtest, 2 of 4 slices positive, worst slice -0.071 SOL, drawdown under 1%, and 28-34 coins per slice, comfortably above the 20-coin guardrail.

For comparison on the same dev window: breakout continuation -0.579 SOL, house pilot momentum -9.583 SOL, launch sniper -0.492 SOL, dip reversion -3.871 SOL, completion chase -0.050 SOL on only 23 coins.

## Files

- `main.ts` — entrypoint: runs the strategy through the SDK shim.
- `strategy.ts` — the whole bot: entry signal, exits, probe coverage, all parameters.
- `vendor/makefun-bot.ts` — the kit's SDK shim, vendored byte for byte.

## License

MIT. See `LICENSE`.
