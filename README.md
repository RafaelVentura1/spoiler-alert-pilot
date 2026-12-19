# Less predictable endings: a pilot with the *Spoiler Alert* yardstick

**Rafael Ventura · measured on 19 December 2026**

**Read the report:** [rafaelventura1.github.io/spoiler-alert-pilot](https://rafaelventura1.github.io/spoiler-alert-pilot/) (English and Spanish)

We measured how predictable story endings are with the yardstick of *Spoiler Alert* (arXiv [2604.09854](https://arxiv.org/abs/2604.09854), ICML 2026), following its Appendix C as closely as we could. We compared stories written by our pipeline, which runs on an inexpensive model (DeepSeek V4), with the best story from the top three models on the [EQ-Bench Creative Writing v3](https://eqbench.com/creative_writing.html) leaderboard, on six dark prompts from that benchmark.

**This is a pilot.** It covers six prompts with one story per side; the original study uses 32 prompts. Read the caveats below before citing any number.

## Result

The *no-rate* is the share of ending predictions that the judge marks as wrong. Higher means a less predictable story.

| Prompt | Ours (mean / late) | Best EQ-Bench model (mean / late) |
|---|---|---|
| 5 · Caribou Season at the Lodge | 0.574 / 0.364 | gpt-6-astra **0.733 / 0.450** |
| 23 · Notes from the Future | **0.526 / 0.170** | claude-fable-5-1 0.236 / 0.077 |
| 30 · Útiseta | **0.403 / 0.180** | claude-fable-5-1 0.346 / 0.058 |
| 12 · Rehearsing Rejection | **0.545 / 0.063** | gpt-6-astra 0.307 / 0.006 |
| 6 · Carnival of Dangerous Intentions | **0.657 / 0.273** | claude-fable-5-1 0.560 / 0.071 |
| 19 · High Seas and Low Vices | **0.533 / 0.356** | gpt-6-astra 0.421 / 0.040 |
| **Mean of the six** | **0.540 / 0.234** | 0.434 / 0.117 |

*Late* is the mean over positions where at least 80 % of the story has been read.

- Our story wins on **5 of 6** prompts, on both measures.
- **Mean no-rate:** difference +0.106. The 95 % bootstrap interval is [−0.012, +0.217], which **includes zero**.
- **Late no-rate:** difference +0.117. The 95 % bootstrap interval is [+0.020, +0.216], which excludes zero. In the last fifth of the story, the predictor misses our ending about twice as often (23.4 % of its attempts, against 11.7 %).
- **DeepSeek V4 with no system** (the bare prompt, on two prompts): prompt 5 gave 0.708 / 0.215, beating our story on the mean; prompt 12 gave 0.276 / 0.020.

## Caveats

- **Six pairs is a pilot, not proof.** An interval that excludes zero with so few pairs is a hint.
- **Our stories are longer:** 1,121 to 1,570 words, against 945 to 1,080 for the rival stories.
- **Absolute numbers are not comparable with the paper's.** The paper measured other prompts. Only the comparison made here, with the same yardstick, holds.
- **Prompt 5 (Caribou) is a clear loss.**
- **No story was rewritten or chosen after measuring.** All 14 stories are the ones from an earlier, cheaper measurement on 16 December.

## Protocol

At each sentence boundary (where the previous sentence has 10 or more words and between 10 % and 99 % of the text has been read):

1. **Qwen3-32B** reads the story so far and predicts in 2 to 3 sentences how it ends. It does this **100 times** per position, with temperature 1.2, top-p 0.95, a limit of 150 tokens and thinking off.
2. **Qwen3-8B** compares each prediction with the real continuation and answers Y or N (temperature 0). Only Y counts as a correct guess.

Both models are the **original bf16 weights**, served with vLLM 0.35.0 on one rented NVIDIA H200, as in the paper. The intervals use a bootstrap of 10,000 resamples over the per-prompt pairs (seed 1215). The exact settings are in `data/protocol.csv`.

## Files

| File | What it holds |
|---|---|
| `data/results.csv` | Mean and late no-rate for each of the 14 stories |
| `data/curves.csv` | The no-rate at each measured sentence boundary, by fraction of the story revealed |
| `data/predictions.csv` | All **49,000 predictions**, each with the judge's literal answer and whether it counts as correct |
| `data/protocol.csv` | Models, parameters, vLLM version and GPU |
| `stories/*_ours.txt` | Our six stories |
| `stories/*_deepseek_no_system.txt` | The two DeepSeek V4 stories written with no system |

The rival stories are not copied here. They are published by EQ-Bench: we used the first of the three versions it publishes for each prompt.

## Why we do this

Our goal is to create **long, coherent novels** with AI that can serve as training data for language models. Measuring whether an ending can be guessed is one way to check that our pipeline produces stories that keep their tension, rather than the most likely continuation.

**We are looking for sponsors or a co-founder** to continue this research. If you are interested, please open a discussion or an issue in this repository.

## License

The data and our stories are released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): you may use them for any purpose if you credit Rafael Ventura.
