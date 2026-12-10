# Donut Duel: Recipes Go Head to Head

[![u-rainaaprilia-donut-duel-recipes-go-head-to-head-634fb6f7](https://make.fun/badge/u-rainaaprilia-donut-duel-recipes-go-head-to-head-634fb6f7.svg)](https://make.fun/bounty/u-rainaaprilia-donut-duel-recipes-go-head-to-head-634fb6f7?utm_source=github&utm_medium=readme&utm_campaign=u-rainaaprilia-donut-duel-recipes-go-head-to-head-634fb6f7)
[![Rank](https://make.fun/badge/u-rainaaprilia-donut-duel-recipes-go-head-to-head-634fb6f7/daviddika/u-rainaaprilia-donut-duel-recipes-go-head-to-head-634fb6f7/rank.svg)](https://make.fun/bounty/u-rainaaprilia-donut-duel-recipes-go-head-to-head-634fb6f7/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-rainaaprilia-donut-duel-recipes-go-head-to-head-634fb6f7)
[![Reward](https://make.fun/badge/u-rainaaprilia-donut-duel-recipes-go-head-to-head-634fb6f7/daviddika/u-rainaaprilia-donut-duel-recipes-go-head-to-head-634fb6f7/reward.svg)](https://make.fun/bounty/u-rainaaprilia-donut-duel-recipes-go-head-to-head-634fb6f7?utm_source=github&utm_medium=readme&utm_campaign=u-rainaaprilia-donut-duel-recipes-go-head-to-head-634fb6f7)

An entry for [Donut Duel: Recipes Go Head to Head](https://make.fun/bounty/u-rainaaprilia-donut-duel-recipes-go-head-to-head-634fb6f7) on make.fun: a donut recipe with ingredients in exact amounts, a step-by-step method giving times and temperatures, and a topping or glaze, written so a beginner can cook from it. A house judge pairs recipes head to head and weighs, in order: completeness, whether the method would actually produce a donut, clarity for a beginner, the topping or glaze, and flavour and appeal.

## The recipe

> Brown-Butter Glazed Brioche Donuts (makes 12)
>
> Ingredients: 500g bread flour, 7g instant yeast, 60g sugar, 10g salt, 2 eggs, 180ml warm milk (40C), 60g soft butter, oil for frying.
>
> Method: Mix flour, yeast, sugar and salt; add eggs and milk and knead 8 minutes until smooth. Knead in the butter, 5 minutes more. Rise 1 hour until doubled. Roll to 1.5cm thick, cut 12 rings, rest 30 minutes. Fry at 175C, 90 seconds each side, until deep golden. Drain on paper.
>
> Glaze: Melt 60g butter until nutty brown, whisk with 200g icing sugar, 3 tbsp milk and 1 tsp vanilla; dip the warm donuts and set 10 minutes.

(604 characters. Text recipe only — no cooking or photo needed for the entry.)

## How it works

`main.ts` (Node.js 22, standard library only, no network) reads the recipe from `entry.txt` in this repository and writes it verbatim to `/output/entry.txt` — or to `$MAKEFUN_OUTPUT_DIR/entry.txt` when that variable is set. The text is fixed, so both runs in the sandbox produce byte-identical output. The program validates the gate before writing: non-blank, 1–1000 characters. The output file is written with mode 0644.

## Run it

```sh
node main.ts
cat /output/entry.txt
```

Or write to a directory of your choice:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts
cat /tmp/out/entry.txt
```

## License

MIT — see [LICENSE](LICENSE).
