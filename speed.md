# Speed and memory

Writing speed in tokens per second. All on the PC (RX 9070 XT, 16 GB) unless noted.

## Qwen4-35B-A3B Compact on Strata 0.1.75.2

| Measured in | Writing speed |
|---|---|
| Coding on SpecGraph, middle value of 175 replies (2026-12-10) | **108** (range 86 to 152) |
| Landing page (2026-12-08) | 135 |
| Five coding jobs, counting all model time (2026-12-08) | about 69 |

- **Reading:** about 2,400 tokens per second (29 large reads).
- **Video memory:** 16.85 of 17.10 GB, so nothing else fits on the card.
- **Context:** 131,072 tokens. **Loading:** about 1 to 2 minutes.

## Ollama (ROCm) against llama.cpp (Vulkan), 2026-09-11

| Model | Ollama | llama.cpp + Vulkan | Better |
|---|---|---|---|
| Qwen3.8-27B IQ3_S | 28.4 | 39.5 | Vulkan, +39% |
| qwen2.5-coder:14b | 50.6 | 62.5 | Vulkan, +24% |
| gemma4:12b | 52.7 | 65.6 | Vulkan, +24% |
| qwen3:14b | 50.3 | 3.3, then froze | Ollama. **Don't use Vulkan** |
| gpt-oss:20b | 100.8 | doesn't load | Ollama |
| qwen3.5:9b | 74.9 | doesn't load | Ollama |

With a long request (about 11,900 tokens), qwen2.5-coder:14b wrote at 52.0 on Vulkan and 40.6 on Ollama. Both read at about
1,585 tokens per second.

**Changing the engine can change the answer, not only the speed.** Compare results only within the same engine.

## Context size matters

If the context is too big for the card, part of the model moves to the CPU and slows down.

| Model | Context | On the card | Tokens/s |
|---|---|---|---|
| Qwen3.8-27B IQ3_S | 16K | 100% | 29.1 |
| Qwen3.8-27B IQ3_S | 64K | 100% | 28.9 |
| Qwen3.8-27B IQ3_S | 262K (this PC's Ollama default) | 62% | 5.7 |
| Qwen3.8-27B Q3_K_L | 64K | 93% | 18.0 |
| Qwen3.6-35B-A3B IQ3_S | 64K | 100% | 71.0 |

## Rented cards, with Ollama (2026-09-24)

| Card | Model | Tokens/s |
|---|---|---|
| RTX A6000, 48 GB | Qwen3.6-35B-A3B Q4_K_XL | 41.9 |
| RTX A6000, 48 GB | Qwen3.8-27B Q8_0 | 19.6 |
| RTX 5090, 32 GB | Qwen3.8-27B Q6_K_XL | 19.7 |

The RTX 5090 was only 24 to 31% busy. Ollama seemed to be holding it back, but no other engine was tried to confirm it.

## MacBook Pro M5, 24 GB

Not measured yet. See [mac-setup.md](mac-setup.md).

## Muse Glimmer 1.5 30B on the PC (2026-12-18)

File: unsloth UD-Q3_K_XL, 13.4 GB. llama.cpp b13494 with Vulkan, every layer on the card, 120K context, no image support loaded.

| Measure | Result |
|---|---|
| Writing, short prompt | 41.0 tokens per second |
| Writing, after a 54K-token prompt | 39.3 tokens per second |
| Reading, 54K-token prompt | 1,086 tokens per second |
| Card memory | 15.4 of 17.1 GB |

Server options: `-ngl 999 --fit off -c 120000 -np 1 -fa on --no-mmproj --jinja --temp 1.0 --top-p 0.95 --top-k 64
--reasoning-effort high --reasoning-budget 8000`. Its optional speed-up model (1.9 GB) hasn't been tried.
