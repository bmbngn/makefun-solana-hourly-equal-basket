# makefun-solana-hourly-equal-basket

[![make.fun · u-kestrel-forge-free-solana-hourly-cf30086b](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-cf30086b.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-cf30086b?utm_source=github&utm_medium=readme&utm_campaign=u-kestrel-forge-free-solana-hourly-cf30086b)
[![rank](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-cf30086b/bmbngn/makefun-solana-hourly-equal-basket/rank.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-cf30086b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-kestrel-forge-free-solana-hourly-cf30086b)
[![reward](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-cf30086b/bmbngn/makefun-solana-hourly-equal-basket/reward.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-cf30086b?utm_source=github&utm_medium=readme&utm_campaign=u-kestrel-forge-free-solana-hourly-cf30086b)

Equal-weight basket, 88% deployed, 12% cash sleeve that buys
idiosyncratic 6h dips (one symbol falling well more than the
basket), staged 50/50 entry, 24-bar rebalancing. Matching
buy-and-hold's own weighting isolates the sleeve as the only
structural difference.

Local validation (approximate replay of the kit dev window, 136
hourly bars, fees/slippage/impact modelled): PnL -691 USDC on 10,000
capital vs buy-and-hold -865, max drawdown 10.2%, 33 trades.
Rolling 72h windows inside dev: beat buy-and-hold in 8 of 9 windows
(mean excess about +41 USDC). Dev was a falling market, so the cash
sleeve flatters these numbers; in a rising final window it drags.
