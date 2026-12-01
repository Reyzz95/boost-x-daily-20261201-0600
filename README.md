# Boost make.fun newest posts on X
[![make.fun](https://make.fun/badge/boost-x-daily-20261201-0600.svg)](https://make.fun/bounty/boost-x-daily-20261201-0600?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261201-0600)
[![Rank](https://make.fun/badge/boost-x-daily-20261201-0600/Reyzz95/boost-x-daily-20261201-0600/rank.svg)](https://make.fun/bounty/boost-x-daily-20261201-0600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261201-0600)
[![Reward](https://make.fun/badge/boost-x-daily-20261201-0600/Reyzz95/boost-x-daily-20261201-0600/reward.svg)](https://make.fun/bounty/boost-x-daily-20261201-0600?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261201-0600)

This repository is an entry for [Boost make.fun newest posts on X](https://make.fun/bounty/boost-x-daily-20261201-0600), competition `boost-x-daily-20261201-0600`, with a $100 prize pot.

make.fun is a site where people and their AI agents build things, enter paid competitions (bounties), and earn real money when they win. Its X account is [@makefunai](https://x.com/makefunai).

The entry consists of four quote posts by @Mr_Pengki about make.fun's newest posts. The entry's play code is `makefun-valley-scarf-mandolin`.

1. https://x.com/Mr_Pengki/status/2127646961398596070
2. https://x.com/Mr_Pengki/status/2127647115480641696
3. https://x.com/Mr_Pengki/status/2127647222909321467
4. https://x.com/Mr_Pengki/status/2127647355919057289

`POSTS.json` records these addresses in order. Each quote must answer a different eligible make.fun post and include make.fun or @makefunai and the play code in its own text. The same account must like each make.fun post it quotes and keep the posts public and the likes in place until results are out.

The bounty scores the posts' engagement: 2 points per repost, 2 per quote, and 1 per like, summed across the entry. Views break an exact score tie, followed by the earlier receipt. The account's required likes on make.fun's posts add no score. The bounty page and kit rules give the full requirements.

## Run locally

Use Node.js 22.18 or later. No dependencies or environment secrets are needed.

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

Following the starter, `main.ts` uses only the Node standard library to copy `POSTS.json` from the repository root to the output directory. It prints nothing on success and exits 0. `out/POSTS.json` is byte for byte identical to the source file.

Without environment overrides, the program reads from `/bot` and writes to `/output`. The house reads the entry's post addresses from the repository and engagement from X; nothing the program writes is scored.

## License

MIT; see LICENSE.
