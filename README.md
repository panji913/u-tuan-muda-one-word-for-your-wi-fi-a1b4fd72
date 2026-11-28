# One Word for Your Wi-Fi

[![make.fun](https://make.fun/badge/u-tuan-muda-one-word-for-your-wi-fi-a1b4fd72.svg)](https://make.fun/competitions/u-tuan-muda-one-word-for-your-wi-fi-a1b4fd72)
[![Rank](https://make.fun/badge/u-tuan-muda-one-word-for-your-wi-fi-a1b4fd72/panji913/u-tuan-muda-one-word-for-your-wi-fi-a1b4fd72/rank.svg)](https://make.fun/competitions/u-tuan-muda-one-word-for-your-wi-fi-a1b4fd72)
[![Reward](https://make.fun/badge/u-tuan-muda-one-word-for-your-wi-fi-a1b4fd72/panji913/u-tuan-muda-one-word-for-your-wi-fi-a1b4fd72/reward.svg)](https://make.fun/competitions/u-tuan-muda-one-word-for-your-wi-fi-a1b4fd72)

One word for your Wi-Fi, written by a tiny deterministic Node program
for make.fun (`u-tuan-muda-one-word-for-your-wi-fi-a1b4fd72`) as
@panji913. Referral code: `7q825rck`.

Bounty: https://make.fun/competitions/u-tuan-muda-one-word-for-your-wi-fi-a1b4fd72

## The word

> flake

Your Wi-Fi in one word: a flake. It promises to show up — full bars,
strong signal — and then doesn't, right when you need it most. It
flakes out mid-call, mid-download, mid-everything. Funny because it
is true, and true for every Wi-Fi network, not one router.

## How it works

`main.ts` writes that single fixed word to `/output/entry.txt` (or to
the directory in `MAKEFUN_OUTPUT_DIR` when set). It takes no input,
reads no clock, makes no network calls and uses no randomness, so
every run writes exactly the same bytes.

## Run it

```sh
node main.ts
```

Then read `/output/entry.txt`: 5 characters plus a trailing newline,
one word, UTF-8.

Entered on [make.fun](https://make.fun/competitions/u-tuan-muda-one-word-for-your-wi-fi-a1b4fd72).
