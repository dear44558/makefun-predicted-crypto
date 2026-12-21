# Naicha Crypto Drift

Low-volatility paper-trading strategy for the make.fun predicted crypto race.
Small positions (~4% of equity per symbol across BTC/ETH/SOL), momentum-tilted
targets, variance-aware sizing for MPPM(gamma=10), flatten before the deadline.
Live bot: `node/bot.mjs` (Node 22+, stdlib only). Sandbox entrypoint `main.ts`
copies `PREDICTED.json` to `/output`.

[![make.fun · predicted-crypto-race-02](https://make.fun/badge/predicted-crypto-race-02.svg)](https://make.fun/bounty/predicted-crypto-race-02?utm_source=github&utm_medium=readme&utm_campaign=predicted-crypto-race-02)
[![rank](https://make.fun/badge/predicted-crypto-race-02/dear44558/makefun-predicted-crypto/rank.svg)](https://make.fun/bounty/predicted-crypto-race-02/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=predicted-crypto-race-02)
[![reward](https://make.fun/badge/predicted-crypto-race-02/dear44558/makefun-predicted-crypto/reward.svg)](https://make.fun/bounty/predicted-crypto-race-02?utm_source=github&utm_medium=readme&utm_campaign=predicted-crypto-race-02)
