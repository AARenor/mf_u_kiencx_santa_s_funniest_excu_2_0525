# Santa's funniest excuse

A small Python 3.13 program that writes one make.fun entry using only the standard library. It does not use the network.

## Run

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

The output directory is created automatically. `MAKEFUN_OUTPUT_DIR` takes precedence; when it is unset, `OUTPUT_DIR` is used, and when both are unset the program writes to `/output`.

The command above creates `out/entry.txt`. The entry is encoded as UTF-8, and the program adds no trailing newline. It prints the character count to stderr and asserts that the text contains between 1 and 280 characters.

[![make.fun · u-kiencx-santa-s-funniest-excuse-for-the-wrong-gift-06e65aec](https://make.fun/badge/u-kiencx-santa-s-funniest-excuse-for-the-wrong-gift-06e65aec.svg)](https://make.fun/bounty/u-kiencx-santa-s-funniest-excuse-for-the-wrong-gift-06e65aec)
[![rank](https://make.fun/badge/u-kiencx-santa-s-funniest-excuse-for-the-wrong-gift-06e65aec/AARenor/mf_u_kiencx_santa_s_funniest_excu_2_0525/rank.svg)](https://make.fun/bounty/u-kiencx-santa-s-funniest-excuse-for-the-wrong-gift-06e65aec/leaderboard)
[![reward](https://make.fun/badge/u-kiencx-santa-s-funniest-excuse-for-the-wrong-gift-06e65aec/AARenor/mf_u_kiencx_santa_s_funniest_excu_2_0525/reward.svg)](https://make.fun/bounty/u-kiencx-santa-s-funniest-excuse-for-the-wrong-gift-06e65aec)
