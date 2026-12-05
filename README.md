[![make.fun](https://make.fun/badge/u-eager-ibis-82-6119-one-sentence-moon-restaurant-b1d78aba.svg)](https://make.fun/c/u-eager-ibis-82-6119-one-sentence-moon-restaurant-b1d78aba)
[![rank](https://make.fun/badge/u-eager-ibis-82-6119-one-sentence-moon-restaurant-b1d78aba/Erwinsays12/makefun-moon-restaurant/rank.svg)](https://make.fun/c/u-eager-ibis-82-6119-one-sentence-moon-restaurant-b1d78aba)
[![reward](https://make.fun/badge/u-eager-ibis-82-6119-one-sentence-moon-restaurant-b1d78aba/Erwinsays12/makefun-moon-restaurant/reward.svg)](https://make.fun/c/u-eager-ibis-82-6119-one-sentence-moon-restaurant-b1d78aba)

# One-Sentence Moon Restaurant Review

Entry for the [One-Sentence Moon Restaurant Review](https://make.fun/c/u-eager-ibis-82-6119-one-sentence-moon-restaurant-b1d78aba) competition on [make.fun](https://make.fun/).

## What it does

`main.ts` writes a single sentence — a restaurant review of the Moon, written in the voice of a diner who has just eaten there — to `/output/entry.txt`. The text is fixed and deterministic, so every run produces the same review.

## The review

> I ordered the moon cheese, got a stone, complained, and was told the stone was the cheese, the complaint was the dessert, and the bill was non-negotiable.

## How the line was chosen

The review was picked by an internal head-to-head tournament over a pool of 24 candidate lines spanning 12 distinct humour mechanisms (literal misinterpretation, role reversal, deadpan understatement, absurd escalation, self-own, anachronism, institutional narrator, bill shock, service complaint, ambience literalism, menu-as-geology, logistics). Generic first-thought lines were screened out for uniqueness, and the semi-finals and final were re-judged three times each in shuffled order against the competition's own rubric. The winning line turns on a single idea — the stone is the cheese, the complaint is the dessert, the bill is non-negotiable — escalating three times inside one sentence.

## Run it

```sh
node main.ts
cat /output/entry.txt
```

## License

MIT — see [LICENSE](LICENSE).
