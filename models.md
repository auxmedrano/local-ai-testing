# Models and versions tried

A model often comes in several compressed versions (Q3, IQ3, Q4...). Smaller numbers take less memory and lose some quality.

## Tested

| Model | Version | Size | Ran with | Verdict |
|---|---|---|---|---|
| **Muse Glimmer 1.5** (30B, Meta) | unsloth UD-Q3_K_XL | 13.4 GB | llama.cpp b13494, Vulkan | **Best local model for coding so far:** passed 9 of 9 real jobs, one run each |
| **Qwen4-35B-A3B** | Strata Compact (q4-lite) | 11 GB on the card + 20 GB off it | Strata | Fastest at writing. Good on small jobs, struggles with medium-sized ones. Plain-looking web pages |
| **Haiku 5.5** (cloud) | n/a | n/a | Claude Code | Best results and fastest. Used as the reference |
| Qwen3.8-27B | unsloth Q3_K_L | 14 GB | Ollama | Best-looking landing page, slow. Splits to the CPU at 64K context |
| Qwen3.8-27B | ISTA-DASLab GSQ-RCO IQ3_S | 12 GB | Ollama, llama.cpp | Fits at 64K context. Careful and correct on a practice job; changed nothing on the real one |
| Qwen3.8-27B | AtomicChat IQ4_XS/IQ3_S mix, with built-in drafting | not recorded | llama.cpp | Most elaborate page, but the slowest to finish |
| Qwen3.8-27B | Q6_K_XL, Q8_0 | 26 GB, 29 GB | Ollama, rented cards | Too big for the PC. Q6 changed nothing on the real job; Q8 was never graded |
| Qwen3.6-35B-A3B | unsloth UD-IQ3_S | 14 GB | Ollama | Fast, but wrong while claiming to be right |
| Qwen3.6-35B-A3B | Q4_K_XL | 23 GB | Ollama, rented card | Changed nothing on the real job |
| gpt-oss:20b | MXFP4 | 13 GB | Ollama | Best September model on a practice job; failed the real one |
| qwen2.5-coder:14b | Ollama default | 9 GB | Ollama, llama.cpp | Small, safe edits that didn't solve the job |
| granite4.1:8b | Ollama default | 5.3 GB | Ollama | Skipped code instead of writing it out; no usable edit |
| gemma4:12b | Q4_K_M | 7.6 GB | Ollama, llama.cpp | Good page. Did only the easy half of a coding job |
| gemma4:latest | Q4_K_M | 9.6 GB | Ollama | Good, fast page. Not tested on coding |
| deepseek-r1:14b | Q4_K_M | 9 GB | Ollama | Weakest landing page |
| qwen3:14b, qwen3.5:9b | Ollama default | 9.3 GB, 6.6 GB | Ollama, llama.cpp | Speed only |

## Looked at, not run

| Model | Why not |
|---|---|
| Noema-1.5 (27B, by Sabi) | Smallest official file is 16.6 GB, so it won't fit fully on the PC's card. Needs a patched engine. Its maker's own numbers put it slightly behind Haiku 5.5 and Qwen4 on two code-repair benchmarks |
| Qwen3.8-Flash-Next | Decided against the download (2026-12-08) |
| Qwen2.5-Coder-32B, Devstral-Small-2-24B, Codestral-22B | Too big for the PC's card without heavy compression |
| Inkling 2 Mini (26.4B) | Not decided yet. Mixed reviews: some people report loops, and reading without editing. No results found for 16 GB cards |
| Training Qwen4 at home (Unsloth) | Unproven on this card, and it doesn't address the problems we saw |

## Removed from the PC (2026-12-19)

Deleted to free disk space. The results above stay valid, but these need a new download to run again:

- Qwen4-35B-A3B (Strata), after Muse Glimmer 1.5 did better on the coding jobs
- Every Qwen3.8-27B version, including the one that made the best-looking landing page
- Both Qwen3.6 models (27B and 35B-A3B), granite4.1:8b and deepseek-r1:14b

**Still installed:** Muse Glimmer 1.5, gpt-oss:20b, gemma4, gemma4:12b, qwen2.5-coder:14b, qwen3:14b and qwen3.5:9b.
