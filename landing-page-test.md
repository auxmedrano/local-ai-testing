# Landing page test

Every model gets the same request: build a landing page for an invented app called Driftnote, in one HTML file. All runs were on
the PC.

**See the pages:** https://auxmedrano.github.io/driftnote-bakeoff/ ·
**Full details:** [results](https://github.com/auxmedrano/driftnote-bakeoff/blob/main/results.md) and
[planning experiment](https://github.com/auxmedrano/driftnote-bakeoff/blob/main/planning-experiment/results.md)

## One try, no thinking

| Model | Version | Ran with | Context | Page size | Tokens | Time | Tokens/s | Screen-size rules | Accessibility labels |
|---|---|---|---|---|---|---|---|---|---|
| Qwen3.8-27B | unsloth Q3_K_L | Ollama | 32K | 33.4 KB | 11,265 | 6 min 41 s | 28.1 | 8 | 42 |
| Qwen3.8-27B | ISTA IQ3_S | llama.cpp, Vulkan | 32K | 39.8 KB | 13,014 | 5 min 43 s | 38.1 | 6 | 60 |
| Qwen3.8-27B | AtomicChat mix, drafting | llama.cpp, Vulkan | 64K | 49.9 KB | 52,292 | 15 min 41 s | 55.6 | 12 | 88 |
| gpt-oss:20b | MXFP4 | Ollama | 131K | 7.9 KB | 2,457 | 28 s | 100.6 | 3 | 18 |
| gemma4:latest | Q4_K_M | Ollama | 131K | 23.6 KB | 6,172 | 1 min 28 s | 73.6 | 3 | 37 |
| gemma4:12b | Q4_K_M | Ollama | 262K | 16.3 KB | 4,270 | 1 min 27 s | 51.6 | 3 | 10 |
| deepseek-r1:14b | Q4_K_M | Ollama | 32K | 9.4 KB | 2,792 | 1 min 1 s | 48.6 | 3 | 0 |
| **Qwen4-35B-A3B** | Strata Compact | Strata | 131K | 14.1 KB | 4,853 | **36 s** | **135.4** | 4 | 42 |
| **Muse Glimmer 1.5** | unsloth UD-Q3_K_XL | llama.cpp, Vulkan | 64K | 34.5 KB | 11,044 | 4 min 29 s | 41.1 | 6 | 64 |

The AtomicChat version didn't finish the page when limited to 32K of context.

gpt-oss:20b and Muse Glimmer 1.5 have no true "off" for thinking, so they ran on low. deepseek-r1:14b still did some thinking with it turned off.

## Does thinking or planning help?

Score out of 23 checks. **Thinking** means higher effort. **Plan first** means writing a plan, then building from it.

| Model | No thinking | Thinking | Plan first |
|---|---|---|---|
| Qwen3.8-27B Q3_K_L | 23, 6 min 41 s | 23, 20 min 37 s | 23, 8 min 9 s |
| gpt-oss:20b | 20, 28 s | 23, 4 min 27 s | **23, 49 s** |
| gemma4:latest | 22, 1 min 28 s | 23, 1 min 33 s | 23, 2 min 4 s |
| gemma4:12b | 23, 1 min 27 s | 23, 2 min 5 s | 23, 2 min 8 s |
| Qwen4-35B-A3B (high) | 22, 36 s | 22, 39 s | 22, 1 min 2 s |
| Qwen4-35B-A3B (xhigh) | | 22, 6 min 42 s | |
| Muse Glimmer 1.5 (2026-12-20) | **23, 4 min 29 s** | 23, 8 min 30 s | 22, 4 min 8 s |

- gpt-oss:20b building from a plan written by Qwen3.8-27B: 23, 2 min 56 s. No better than its own plan, and slower.
- Two scores were corrected by hand from 1 point lower, after confirming the checker was wrong: Qwen4 with a plan, and
  gpt-oss:20b with Qwen3.8's plan.
- Qwen4 always misses the same check: remembering the chosen theme. The request never asks for it.

- Muse Glimmer's plan-first page lost its point for a real reason: it shows the phone menu up to 900 px, and the request says below 768.

## What we learned

- **The score doesn't measure looks.** By eye, Qwen3.8-27B makes the best pages. Qwen4's are correct but generic, and neither
  thinking nor planning changed that.
- **Muse Glimmer 1.5 got full marks on the first try,** in less time than any Qwen3.8 version. Its three pages also worked in a real
  browser on phone, tablet and desktop sizes. Each has a small visible flaw that the score misses, such as an unreadable label in dark mode.
- **Planning helps when the first try has gaps.** It closed them cheaply for gpt-oss:20b.
- **Tokens per second isn't time to finish.** The AtomicChat version writes quickly but was the slowest to finish.
