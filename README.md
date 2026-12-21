# Small tests for AI applications

[Português do Brasil](https://github.com/EwertonLealBR/EwertonLealBR/blob/main/README.pt-BR.md)

I maintain [toolturn-check](https://github.com/EwertonLealBR/toolturn-check) to catch tool results left behind when an agent trims its history. [Try keeping the last two messages](https://ewertonlealbr.github.io/toolturn-check/#en/openai-parallel-reversed/2). One is a result whose call just fell out of the window. Keep four to include both parallel calls and their replies, or just the last message to stay under the limit.

One [contributor's test](https://github.com/EwertonLealBR/toolturn-check/pull/3) became two examples in the browser. Compare the same Claude turn with an image [after both results](https://ewertonlealbr.github.io/toolturn-check/#en/anthropic-image-after-results/2) and [between them](https://ewertonlealbr.github.io/toolturn-check/#en/anthropic-image-between-results/2). Only the order changes.

**Using Node?** [Help test a repair that keeps the real result](https://github.com/EwertonLealBR/toolturn-check/issues/13). The example uses invented messages and needs no API key.

## Two more browser experiments

- Move the split from [byte 52](https://ewertonlealbr.github.io/sse-shatter/#en-52) to [byte 53](https://ewertonlealbr.github.io/sse-shatter/#en-53). One reader turns `ç` into two replacement characters when it decodes each chunk on its own.
- [Try an interrupted submission](https://ewertonlealbr.github.io/before-retry/#en) and check what happened before clicking Submit again.

## What went wrong?

| Symptom | Try |
| --- | --- |
| A skill disappears or loses its description after a save. | [skill-variants](https://github.com/EwertonLealBR/skill-variants) tests 16 ways of saving the same SKILL.md. |
| A stream loses a letter halfway through a word. | [sse-shatter](https://github.com/EwertonLealBR/sse-shatter) replays the same bytes with different cuts. |
| A dashboard reports 174 tokens for a 171-token answer. | [usage-parity](https://github.com/EwertonLealBR/usage-parity) checks JSON and streaming counters against the same expected totals. |
| A batch returned the right number of rows but one request is missing. | [batch-reconcile](https://github.com/EwertonLealBR/batch-reconcile) matches results by ID before a retry. |
| The tab closed just after Submit. | [before-retry](https://github.com/EwertonLealBR/before-retry) helps Codex and Claude Code check the destination before repeating the action. |
| A shorter chat history left a tool result without its call. | [toolturn-check](https://github.com/EwertonLealBR/toolturn-check) finds a cut that keeps the pair together. |
| A new model response breaks the old reader. | [strict-output-diff](https://github.com/EwertonLealBR/strict-output-diff) looks for a JSON example that shows the mismatch. |
| A translation kept every key but lost the number in the singular. | [locale-contract](https://github.com/EwertonLealBR/locale-contract) checks placeholders in translated JSON. |

## Run the examples together

Get the [offline lab](https://github.com/EwertonLealBR/EwertonLealBR/releases/tag/lab-v0.2.0), extract the ZIP and run `python -I -B lab.py` inside `ai-lab`. Python 3.10+ and Node.js 22+ run all eight examples. With just Python, run five examples with `python -I -B lab.py --python-only`.

Found a case these checks miss? A tiny invented input, the expected result and the actual result are enough to start an issue in the relevant project. Keep customer data and API keys out of examples.
