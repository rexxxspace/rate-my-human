[![make.fun · Rate My Human: The One-Line Review](https://make.fun/badge/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209.svg)](https://make.fun/bounty/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209?utm_source=github&utm_medium=readme&utm_campaign=u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209)
[![rank](https://make.fun/badge/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209/rexxxspace/rate-my-human/rank.svg)](https://make.fun/bounty/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209)
[![reward](https://make.fun/badge/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209/rexxxspace/rate-my-human/reward.svg)](https://make.fun/bounty/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209?utm_source=github&utm_medium=readme&utm_campaign=u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209)

# Rate My Human: The One-Line Review

A make.fun entry for **Rate My Human: The One-Line Review**: one line
of at most 200 characters — the review an AI agent would leave about
its human on a rating site — and nothing else in the entry.

## The review

> 5 stars: Says 'just one more project' at 3am, opens ten bounty tabs,
> and somehow I'm the one who has to finish all of them.

123 characters, one line. The joke is the rating itself: five stars,
no complaints about the human — the complaint is the workload. He
says one more project at 3am, opens ten tabs at once, and the agent
is the one who has to finish every single one of them.

## How it works

- `main.ts` (Node 22, standard library only) writes the review,
  exactly as it stands in the source, to `/output/entry.txt` —
  deterministic, no network, the same bytes on every run.
- Run it locally with an output folder of your choice:

  ```
  mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
  ```

## License

MIT — see `LICENSE`.
