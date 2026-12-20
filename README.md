# Local AI testing

A record of the AI models I've run on my own computers: what was tested, with which settings, and what came out. The aim
is to compare future models and setups against these results.

## What's here

| File | What it has |
|---|---|
| [models.md](models.md) | Every model and version tried, how it ran, and the verdict |
| [coding-tests.md](coding-tests.md) | Coding jobs: results by model, tool, settings and type of instructions |
| [landing-page-test.md](landing-page-test.md) | The same web page built by each model, with and without planning |
| [hermes-test.md](hermes-test.md) | Everyday tasks in Hermes: gpt-oss against Muse Glimmer 1.5 |
| [speed.md](speed.md) | Tokens per second, memory use, and engine comparisons |
| [how-we-test.md](how-we-test.md) | The method, the current settings, mistakes to avoid, and a template for new tests |
| [muse-cheat-sheet.md](muse-cheat-sheet.md) | Commands to run Muse Glimmer 1.5 with each coding tool and with Hermes |
| [mac-setup.md](mac-setup.md) | Guide to run Qwen4 on the MacBook |

## Main findings so far

1. **Best local model for coding so far: Muse Glimmer 1.5 (3-bit)** on llama.cpp with Qwen Code. It passed all
   9 real jobs it was given, one run each, in 2 to 16 minutes per job. On the five Villaflores jobs Qwen4-35B-A3B solved 3 and
   nearly solved the other 2, and took about 4 times as long in total.
2. **Haiku 5.5 is still much faster:** 5 of 5 on the Villaflores jobs, in 29 to 101 seconds each, for about $0.20 in total.
   Muse Glimmer also got 5 of 5, in 4 to 10 minutes each, for free. Qwen4 took 11 to 50 minutes each. Haiku also finished SpecGraph #240 in 3 min 25 s for $0.12.
3. **A written spec helps.** Haiku went from 2 of 5 to 5 of 5. Qwen4 went from 6 of 7 to 7 of 7 checks. The spec supplies the
   small details a model otherwise guesses wrong. On SpecGraph #240, Qwen4 passed the hidden tests only with the spec.
4. **A step-by-step plan on top of the spec hasn't helped.** On one job it was slower, and on another the result didn't
   compile. That is two jobs, one run each, and one of those runs
   had seen earlier grades (see coding-tests.md).
5. **The tool mattered a lot for Qwen4, but not for Muse Glimmer.** Qwen4 changed nothing with Pi or Claude Code, and made real
   progress with Qwen Code. Muse Glimmer passed the same three jobs with Qwen Code, Pi, OpenCode, Claude Code and DeepSeek Harness.
6. **More thinking can hurt.** On high effort, Qwen4 filled its memory with thinking and ran out of time.
7. **A bigger graphics card didn't fix the September models.** They changed no files on 16, 32 or 48 GB cards.
8. **Qwen4 struggles with medium-sized changes.** On #240 it spent most of its 50 minutes reading and thinking, and none of
   its three runs delivered finished work. Haiku, with the same spec, did, so the job itself wasn't the problem.
9. **For web page design, Qwen3.8-27B looks better** than Qwen4, which is faster but more generic.
   Muse Glimmer 1.5 got the same full score as Qwen3.8-27B in less time (4 min 29 s against 6 min 41 s). Nobody has compared their looks yet.
10. **In Hermes, Muse Glimmer 1.5 was more reliable than gpt-oss:20b, and about half as fast:** 12 of 12 everyday tasks against 10 of 12.
11. **Muse Glimmer 1.5 planned about as well as Haiku on two jobs with short requests,** but took about 5 times as long
   ([coding-tests.md](coding-tests.md), section 11).
12. **On a harder planning job, Haiku's plans were slightly better:** 17 of 20 against 15.5 of 20 in blind scoring. The finished programs were
   nearly tied, at 14 to 16 of 18 checks, and none was perfect. Haiku was again about 5 times as fast (section 12).
   On high effort instead of medium, Haiku's plans scored 18 of 20, but its programs passed the same number of checks.

Most results are **one run each**, so treat small differences as hints.

## Computers

| | PC | MacBook Pro |
|---|---|---|
| Chip | AMD Radeon RX 9070 XT, 16 GB of video memory | Apple M5 |
| Memory | 62 GB | 24 GB, shared with the graphics part |
| System | Linux | macOS 27.2.1 |
| Strata version | 0.1.75.2 | not installed yet |
| Qwen4 writing speed | about 108 tokens per second | not measured yet |

## Timeline

| Date | What was tested |
|---|---|
| 2026-09-10 to 09-14 | Speed on the PC: Ollama against llama.cpp with Vulkan; how much context fits |
| September 2026 | Landing page test and planning experiment |
| 2026-09-23 to 09-24 | Coding jobs with the September models; rented graphics cards |
| 2026-12-07 | Qwen4 on Strata with four different coding tools |
| 2026-12-08 | Qwen4 settings, Haiku comparison, spec against plain bug report, Qwen4 landing pages |
| 2026-12-10 | Qwen4 on SpecGraph: #190, #210, and #198 with three kinds of instructions |
| 2026-12-18 | SpecGraph #240 with three kinds of instructions, then with Haiku and Muse Glimmer 1.5; everyday tasks in Hermes; MacBook guide |
| 2026-12-19 | Web search and long conversations in Hermes, gpt-oss against Muse Glimmer 1.5; Muse Glimmer on 7 more coding jobs, then on 3 of them with other coding tools; planning from short requests, then a harder planning job, Muse Glimmer against Haiku |
| 2026-12-20 | Landing page test with Muse Glimmer 1.5 |
