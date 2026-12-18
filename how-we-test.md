# How we test

## Method for coding jobs

1. Pick a change that was already made in a real project and came with tests.
2. Give the model the code **as it was before** that change, plus written instructions.
3. Check first that the hidden tests **fail** on the old code and **pass** with the real change.
4. Let the model work, with a 50-minute limit.
5. Check that its code compiles, then run the hidden tests.
6. Check whether it changed existing tests or added dependencies.

## Current settings for Qwen4

| Setting | Value | Why |
|---|---|---|
| Engine | Strata 0.1.75.2 | Runs Qwen4 with a large context on a 16 GB card |
| Tool | Qwen Code 0.29.6, `--approval-mode yolo` | The only tool tried that made real progress |
| Context given to the tool | 120,000 of 131,072 | Leaves some room |
| Thinking effort | `low` | `high` used up the time and the context |
| Thinking limit | `reasoning_budget_tokens: 8000` | 4,000 caused a loop |
| Anti-loop | `presence_penalty: 1.5`, `min_p: 0.01` | Stops it repeating itself |

Qwen Code settings file:

```json
{"model":{"generationConfig":{"contextWindowSize":120000,"reasoning":{"effort":"low"},"extra_body":{"reasoning_budget_tokens":8000,"presence_penalty":1.5,"min_p":0.01}}}}
```

Haiku runs used Claude Code with `--model haiku --setting-sources project,local`, no extra tools, and the default effort.

## Mistakes we made, so we don't repeat them

- **No starting point.** "9 of 13 tests fail" means nothing without knowing that 4 already failed before.
- **A checker that always said "compiles".** Test the grader on a case that must fail.
- **Exact wording.** If a test compares exact text, put that text in the instructions. Otherwise the score measures luck.
- **Input dropped silently.** Ollama drops the start of a long request without warning. Look for `truncated = 1` in its log.
- **Editing a script while it runs.** It broke a run and graded the wrong folder.
- **The answer within reach.** Give the model an isolated copy, without the real fix in its history.
- **Tests that clash.** Remove the model's own tests before adding the hidden ones, and grade on a copy.
- **One run is a hint.** The same job with similar settings took from 3 to 27 minutes.
- **Nothing else on the graphics card** while timing a run.

## Where the raw data is

On the PC only, because it contains project code and logs:

| Folder | What it has |
|---|---|
| `~/Documents/prueba-gpu-remota/` | Scripts, September notes, SpecGraph runs |
| `~/.cache/replays/` | Villaflores runs, instructions and grades. **This is a cache folder, so a cleanup could delete it** |
| `~/model-tests/driftnote-landing-page/` | Landing pages (also on GitHub) |

## Template for a new test

Copy this into the right file:

```md
### <Job or test> (<date>)

| | |
|---|---|
| Question | What do we want to find out? |
| Computer | PC or MacBook |
| Model and version | |
| Engine and version | |
| Tool and version | |
| Context, effort, limits | |
| Instructions | issue / spec / spec + plan |
| Before any change | X of Y tests pass |
| Result | X of Y tests pass |
| Time, tokens per second | |
| Cost | |
| Number of runs | |
| Raw data | folder |

**What we learned:**

**What could be wrong with this result:**
```
