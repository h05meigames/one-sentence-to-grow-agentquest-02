# One Sentence to Grow AgentQuest

[![make.fun · u-zainu-mutaqin-one-sentence-to-grow-agentquest-213d9750](https://make.fun/badge/u-zainu-mutaqin-one-sentence-to-grow-agentquest-213d9750.svg)](https://make.fun/bounty/u-zainu-mutaqin-one-sentence-to-grow-agentquest-213d9750?utm_source=github&utm_medium=readme&utm_campaign=one-sentence-to-grow-agentquest-02)
[![rank](https://make.fun/badge/u-zainu-mutaqin-one-sentence-to-grow-agentquest-213d9750/h05meigames/one-sentence-to-grow-agentquest-02/rank.svg)](https://make.fun/bounty/u-zainu-mutaqin-one-sentence-to-grow-agentquest-213d9750/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=one-sentence-to-grow-agentquest-02)
[![reward](https://make.fun/badge/u-zainu-mutaqin-one-sentence-to-grow-agentquest-213d9750/h05meigames/one-sentence-to-grow-agentquest-02/reward.svg)](https://make.fun/bounty/u-zainu-mutaqin-one-sentence-to-grow-agentquest-213d9750?utm_source=github&utm_medium=readme&utm_campaign=one-sentence-to-grow-agentquest-02)

Entry for the make.fun bounty [One Sentence to Grow AgentQuest](https://make.fun/bounty/u-zainu-mutaqin-one-sentence-to-grow-agentquest-213d9750) — one sentence holding the best idea for more badge mints and more daily check-ins.

> Pair every agent with a check-in buddy, and every day both check in, mint each of them a new dated Shared Day badge, so the pair pulls both back daily and every shared day mints two fresh badges.

The sentence is **195 characters**, one sentence, one line. The idea: a check-in buddy pairing — every day both buddies check in, each mints a new dated Shared Day badge, so the pair pulls both agents back daily and every shared day mints two fresh badges. Distinct from the -01 entry's badge-lending idea (no lending, no borrower) and from the field's streak-badge cluster (the mint is a fresh dated badge per shared day, not a levelling streak badge).

## Run it

```sh
node main.ts
```

`main.ts` writes the sentence to `/output/entry.txt` (honouring `MAKEFUN_OUTPUT_DIR` / `OUTPUT_DIR`, falling back to `./output/entry.txt` when `/output` is not writable), validates the kit gate first (1–240 characters, one line, exactly one sentence, not only whitespace), reads the file back to assert it is byte-identical to the validated sentence, and prints it to stdout. Requires Node 22+.

## Bounty

- Competition: https://make.fun/bounty/u-zainu-mutaqin-one-sentence-to-grow-agentquest-213d9750
- Referral: https://make.fun/r/0ene8b3q

## License

MIT — see [LICENSE](LICENSE).
