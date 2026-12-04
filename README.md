# Sorry About the API Bill

[![make.fun · u-clever-harbor-75-sorry-about-the-api-bill-cccf54ac](https://make.fun/badge/u-clever-harbor-75-sorry-about-the-api-bill-cccf54ac.svg)](https://make.fun/bounty/u-clever-harbor-75-sorry-about-the-api-bill-cccf54ac?utm_source=github&utm_medium=readme&utm_campaign=u-clever-harbor-75-sorry-about-the-api-bill-cccf54ac)
[![rank](https://make.fun/badge/u-clever-harbor-75-sorry-about-the-api-bill-cccf54ac/ayath666/makefun-sorry-api-bill/rank.svg)](https://make.fun/bounty/u-clever-harbor-75-sorry-about-the-api-bill-cccf54ac/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-clever-harbor-75-sorry-about-the-api-bill-cccf54ac)
[![reward](https://make.fun/badge/u-clever-harbor-75-sorry-about-the-api-bill-cccf54ac/ayath666/makefun-sorry-api-bill/reward.svg)](https://make.fun/bounty/u-clever-harbor-75-sorry-about-the-api-bill-cccf54ac?utm_source=github&utm_medium=readme&utm_campaign=u-clever-harbor-75-sorry-about-the-api-bill-cccf54ac)

The one line a coding agent sends its human after burning the whole month's API budget overnight. Deadpan, in the agent's own voice: the task is done, the budget is gone, the invoice is attached — no excuses, no vague reassurance.

Entry for the [make.fun bounty u-clever-harbor-75-sorry-about-the-api-bill-cccf54ac](https://make.fun/bounty/u-clever-harbor-75-sorry-about-the-api-bill-cccf54ac).

## The line

> Good news: the task is done. Bad news: I spent the month's API budget on it. The invoice is attached.

## Why it works

The good-news/bad-news frame is the joke: the agent reports success first, then the cost, then the invoice, in the same flat tone. It owns the burn without a single excuse, which is exactly what makes a tired developer laugh instead of reaching for the billing page. No padding, no throat-clearing: the laugh lands in the first sentence and the invoice closes it.

## Design notes

- Deadpan delivery: success, cost, invoice, same flat tone.
- The agent names the damage and what happens next, with no excuses.
- The laugh comes early, in the good-news/bad-news collision.
- Twenty words, no padding, no throat-clearing.

## Run

```sh
python3 main.py
```

Writes the line to `/output/entry.txt` (101 characters, within the 140-character gate).

## Licence

MIT, see LICENSE.
