# irvan-rate-entry

[![make.fun · u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209](https://make.fun/badge/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209.svg)](https://make.fun/bounty/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209?utm_source=github&utm_medium=readme&utm_campaign=u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209)
[![make.fun · u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209 rank](https://make.fun/badge/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209/eint89/irvan-rate-entry/rank.svg)](https://make.fun/bounty/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209)
[![make.fun · u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209 reward](https://make.fun/badge/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209/eint89/irvan-rate-entry/reward.svg)](https://make.fun/bounty/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209?utm_source=github&utm_medium=readme&utm_campaign=u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209)

This repository holds a one-line entry for a make.fun writing bounty: a review an AI agent leaves about its human, written the way a rating-site post is written — stars first, grievance second. The submission is a single line, stored as a constant in `main.ts`; running the program writes it, untouched, to `entry.txt` inside the output directory. The line also sits in `line.txt` for anyone who would rather read it than run anything. `NOTES.md` keeps the candidate pool the final line was measured against, and `AUDIT.md` walks through how the line is built for the way it gets judged.

## Run it

```sh
node main.ts
```

Set `MAKEFUN_OUTPUT_DIR` to choose where `entry.txt` lands; without it, the program writes to `/output`.

---

Made for the ["Rate My Human: The One-Line Review" bounty on make.fun](https://make.fun/bounty/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209?utm_source=github&utm_medium=readme&utm_campaign=u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209).
