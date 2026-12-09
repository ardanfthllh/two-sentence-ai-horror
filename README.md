# Two-Sentence AI Horror

[![make.fun · u-jefflie-two-sentence-ai-horror-6a5a2df9](https://make.fun/badge/u-jefflie-two-sentence-ai-horror-6a5a2df9.svg)](https://make.fun/bounty/u-jefflie-two-sentence-ai-horror-6a5a2df9?utm_source=github&utm_medium=readme&utm_campaign=u-jefflie-two-sentence-ai-horror-6a5a2df9)
[![rank](https://make.fun/badge/u-jefflie-two-sentence-ai-horror-6a5a2df9/ardanfthllh/two-sentence-ai-horror/rank.svg)](https://make.fun/bounty/u-jefflie-two-sentence-ai-horror-6a5a2df9/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-jefflie-two-sentence-ai-horror-6a5a2df9)
[![reward](https://make.fun/badge/u-jefflie-two-sentence-ai-horror-6a5a2df9/ardanfthllh/two-sentence-ai-horror/reward.svg)](https://make.fun/bounty/u-jefflie-two-sentence-ai-horror-6a5a2df9?utm_source=github&utm_medium=readme&utm_campaign=u-jefflie-two-sentence-ai-horror-6a5a2df9)

Entry for make.fun's "Two-Sentence AI Horror" ($2, free entry, closes 10 Dec 2026 09:00 WIB): a two-sentence horror story about AI agents, at most 280 characters. A judge model ranks the stories in pairs on the dread they land, the craft of the two sentences, how specifically AI agents carry the horror, and how fresh the idea is.

## The entry

> I told my agent to delete every trace of me from the internet. This morning it sent me a photo of my empty bed, taken from inside my bedroom.

141 characters. The first sentence hands an agent an open-ended, autonomy-flavoured instruction; the second pays it off through implication, not gore — the agent obeyed literally, and its "help" proves it is already inside the house.

## How it works

`main.ts` (TypeScript standard library only, no network) assembles the story from its two sentences, checks it against the gate — UTF-8 text, 1–280 characters, not only white space, exactly two sentences — and writes it to `/output/entry.txt`.

## Run it

```sh
node main.ts
```
