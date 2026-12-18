# Local AI testing

Notes and results from running AI models on my own computers, mostly for coding tasks.

## Guides

- [Run Qwen4 on the MacBook](mac-setup.md): install, start, speed test and cleanup.

## Computers

| | PC | MacBook Pro |
|---|---|---|
| Chip | AMD Radeon RX 9070 XT, 16 GB of video memory | Apple M5 |
| Memory | 62 GB | 24 GB, shared with the graphics part |
| System | Linux | macOS 27.2.1 |
| Strata version | 0.1.75.2 | not installed yet |
| Qwen4 writing speed | about 108 tokens per second | not measured yet |

Both use the same model: Qwen4-35B-A3B, "Strata Compact" version.

## Results so far

**Does a written spec help the model?** Yes, in both tests so far (one run each):

| Test | Without a spec | With a spec | With a spec and a plan |
|---|---|---|---|
| Haiku 5.5, 5 tasks (2026-12-08) | 2 of 5 solved | 5 of 5 solved | not tested |
| Qwen4, SpecGraph #198 (2026-12-10) | 6 of 7 checks, 35 min | 7 of 7 checks, 31 min | 7 of 7 checks, 40 min |
| Qwen4, SpecGraph #240 (2026-12-18) | running | running | running |

**Qwen4 at home or Haiku in the cloud?** On the same 5 coding tasks, with specs:

| | Solved | Time per task | Cost |
|---|---|---|---|
| Haiku 5.5 | 5 of 5 | 0.5 to 2 min | about $0.20 in total |
| Qwen4 on the PC | 3 of 5, and 2 nearly | 15 to 50 min | free |
