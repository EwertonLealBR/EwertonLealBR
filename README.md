# Ewerton Leal

[Português do Brasil](https://github.com/EwertonLealBR/EwertonLealBR/blob/main/README.pt-BR.md) · [My work in digital marketing](https://ewertonleal.com.br/)

I work in digital marketing in Brazil. Here I build small, offline tests for AI applications. I use the Portuguese word `ação` as a test case. Four letters, six bytes, and two chances to break a character when reading a stream.

## Try a bug in your browser

- **HTTP 200, but the stop event is missing.** [Try a stream with one byte missing](https://ewertonlealbr.github.io/sse-shatter/stop.html#en-LF-1) and switch from LF to CRLF. The same JSON reaches the browser both times. Only one stop event gets through.
- **A word breaks in the middle.** Move the cut from [byte 52](https://ewertonlealbr.github.io/sse-shatter/#en-52) to [byte 53](https://ewertonlealbr.github.io/sse-shatter/#en-53). Watch what happens to `ç` when each chunk is decoded separately.
- **A tool result loses its call.** [Keep the last two messages](https://ewertonlealbr.github.io/toolturn-check/#en/openai-parallel-reversed/2), then try four. Both parallel calls and their results fit again.
- **An image changes a Claude turn.** Compare the same image [after both results](https://ewertonlealbr.github.io/toolturn-check/#en/anthropic-image-after-results/2) and [between them](https://ewertonlealbr.github.io/toolturn-check/#en/anthropic-image-between-results/2). This came from a [contributor’s test](https://github.com/EwertonLealBR/toolturn-check/pull/3).
- **A tab closes after you click Submit.** [Check what happened](https://ewertonlealbr.github.io/before-retry/#en) before trying again.

## Tests in other projects

**[Pydantic AI #19925](https://github.com/pydantic/pydantic-ai/pull/19925)** · The answer appeared on screen, then disappeared from the saved conversation. I suggested comparing a copy of the streamed turn with the end of the reloaded history. [The maintainer included that check](https://github.com/pydantic/pydantic-ai/blob/181a0fc05c0fcc6757a77c836b635ac545a560b7/tests/test_conversation_store.py#L642-L676). To try the failure offline, extract the [toolturn-check 0.6.0 ZIP](https://github.com/EwertonLealBR/toolturn-check/releases/tag/v0.6.0) and run `python -m unittest -v test_pydantic_stream` in the folder with the README.

**[AG-UI #3448](https://github.com/ag-ui-protocol/ag-ui/pull/3448#issuecomment-7995137739)** · When should a streaming client deliver `ação`? [I checked the timing](https://github.com/ag-ui-protocol/ag-ui/pull/3448#issuecomment-7992525266) with [sse-shatter](https://github.com/EwertonLealBR/sse-shatter/releases/tag/v0.5.0). The PR author added a [test that splits the two bytes of `ç`](https://github.com/ag-ui-protocol/ag-ui/commit/45c89db9586eebae3d3f44e73e817b3c766c60ad). It expects one event before the stream closes and no duplicate afterward.

**[NimbleBrain #68](https://github.com/NimbleBrainInc/nimblebrain-agent/pull/68)** · What if an agent stops after only one of two tools replies? I used [toolturn-check](https://github.com/EwertonLealBR/toolturn-check) to check the outgoing history. The fix keeps the real result and records which call was interrupted without running it again. [Try the Node test](https://github.com/EwertonLealBR/toolturn-check/blob/main/examples/repair.test.mjs).

**[Free Model Aggregator #43](https://github.com/AryanPatelx/free-model-aggregator/pull/43)** · A reader returned the right text, but only when the connection closed. I replayed 768 synthetic cases with [sse-shatter](https://github.com/EwertonLealBR/sse-shatter). Five exposed that delay and 19 lost output. [Test when the first event arrives](https://github.com/EwertonLealBR/sse-shatter/blob/main/examples/delivery.mjs).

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
