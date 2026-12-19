# Boost make.fun on X

[![make.fun bounty](https://make.fun/badge/boost-x-daily-20261218-2000.svg)](https://make.fun/bounty/boost-x-daily-20261218-2000)
[![make.fun rank](https://make.fun/badge/boost-x-daily-20261218-2000/Kabantuhi/boost-x-01/rank.svg)](https://make.fun/bounty/boost-x-daily-20261218-2000)
[![make.fun reward](https://make.fun/badge/boost-x-daily-20261218-2000/Kabantuhi/boost-x-01/reward.svg)](https://make.fun/bounty/boost-x-daily-20261218-2000)

Four quote posts on X, each one answering a different recent post from
@makefunai, written in my own words with make.fun and my play code in each
one. Every make.fun post I answered is liked from the same account.

## The posts

1. https://x.com/kabantuhijaji/status/2134103725132353646
2. https://x.com/kabantuhijaji/status/2134104137096958436
3. https://x.com/kabantuhijaji/status/2134142038253903882
4. https://x.com/kabantuhijaji/status/2134193680525537281

## How it works

`POSTS.json` at the repository root lists the four post addresses.
`main.ts` (Node 22, standard library only) copies `POSTS.json` to the
output directory and exits 0. The house reads the posts and their counts
from X, and the score is 2 points for each repost and quote plus 1 point
for each like, added up over all four posts.

Run it locally:

    mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
