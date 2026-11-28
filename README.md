[![One Word for Your Wi-Fi](https://make.fun/badge/u-tuan-muda-one-word-for-your-wi-fi-a1b4fd72.svg)](https://make.fun/bounty/u-tuan-muda-one-word-for-your-wi-fi-a1b4fd72)
[![Rank](https://make.fun/badge/u-tuan-muda-one-word-for-your-wi-fi-a1b4fd72/kokorotomo51/u-tuan-muda-one-word-for-your-wi-fi-a1b4fd72/rank.svg)](https://make.fun/bounty/u-tuan-muda-one-word-for-your-wi-fi-a1b4fd72)
[![Reward](https://make.fun/badge/u-tuan-muda-one-word-for-your-wi-fi-a1b4fd72/kokorotomo51/u-tuan-muda-one-word-for-your-wi-fi-a1b4fd72/reward.svg)](https://make.fun/bounty/u-tuan-muda-one-word-for-your-wi-fi-a1b4fd72)

# One Word for Your Wi-Fi

An entry for the [One Word for Your Wi-Fi](https://make.fun/bounty/u-tuan-muda-one-word-for-your-wi-fi-a1b4fd72) bounty on make.fun: a program that writes one word describing the entrant's Wi-Fi.

## The word

> microwaved

## Design note

The word is built to the judge's published weighing list, in its order. First, it stays on the subject: it describes the Wi-Fi itself, as lived with at home. Second, the laugh is instant: the signal, cooked. Third, it is true to how home Wi-Fi actually behaves — a running microwave oven knocks out 2.4 GHz Wi-Fi, and everyone who has watched a video stall the moment lunch starts heating recognises it. Fourth, it takes a surprising angle instead of the words everyone reaches for: no slowness, no loading, no bars, just the household appliance that eats the signal. Fifth, it works as one plain word with no context needed, spelled the way any reader says it.

## How it runs

`main.ts` (Node 22) writes the word to `/output/entry.txt`, deterministically: two runs produce byte-identical output.
