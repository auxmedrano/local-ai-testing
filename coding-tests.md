# Coding tests

Each real job is a change that was already made in one of my projects. The model starts from the code as it was before, and
is graded with the tests that came with the real change, which it never sees. See [how-we-test.md](how-we-test.md).

Unless noted, every result is **one run**.

## The jobs

| Short name | Project | What it asks for | Hidden tests |
|---|---|---|---|
| Gym (`2bd3ca0`) | Villaflores, Java | Don't charge a month twice | 24 |
| Rates (`e591677`) | Villaflores, Java | Reject a new rate that starts on a day already charged | 7 |
| Insurance (`fddce04`) | Villaflores, Java | Use the year's rate for all three payments | 20 |
| Bank file (`4e2f78a`) | Villaflores, Java | Unusual names must not block the file | 67 |
| PDF (`812b0a9`) | Villaflores, Java | Correct totals and labels on statements | 13 (4 fail before any change) |
| #190 (`c153642`) | SpecGraph, Go | One-line fix | 1 |
| #210 (`fd8f0e4`) | SpecGraph, Go | Respect a setting in 7 places | 4 |
| #198 (`796640b`) | SpecGraph, Go | Let an option be given several times | 7 |
| #240 (`2268ab6`) | SpecGraph, Go | Warn when a rule finds nothing in its files | 8 new tests, plus 1 new case in an existing one |

## 1. Qwen4 settings (2026-12-08)

Qwen4-35B-A3B Compact, Strata, Qwen Code, 120K context, 50-minute limit, spec as instructions. Cells show tests passed and time.

| Job | High effort | Low effort | Low + 4,000 thinking limit | **Final: low + 8,000 limit + anti-loop** |
|---|---|---|---|---|
| Gym | 24/24, 3 min | 24/24, 27 min | 24/24, 5 min | **24/24, 25 min** |
| Rates | 3/7, 50 min (cut off) | 3/7, 13 min (1) | 7/7, 13 min (2) | **7/7, 18 min** |
| Insurance | doesn't compile, 50 min (cut off) | 20/20, 5 min | not run | **20/20, 29 min** |
| Bank file | 66/67, 16 min | not run | not run | **65/67, 11 min** |
| PDF | not finished | not run | no changes, stuck in a loop (3) | **12/13, 50 min** (4) |

1. The logic was right. The tests compare an exact message that the instructions didn't give.
2. From here on, the instructions include that exact message, so columns before and after aren't fully comparable.
3. The saved log shows 10/13 for this run. **That number is wrong:** the grader looked at another job's folder.
4. An earlier PDF run with a limit of 8,000 ended after 37 minutes with code that didn't compile.

**What we learned:** on high effort Qwen4 spent 15,000 to 22,000 tokens thinking per reply. That filled its context, so the
tool kept summarizing and rereading files. Gym times vary from 3 to 27 minutes, which shows how much single runs can differ.

The grader flagged that test files were touched in three runs: Gym on high effort, Gym with the 4,000 limit, and Rates in the
final setup. Grading uses the real tests, so those scores stand.

**Final setup, all five jobs:** 274 requests, 16.0M tokens read (66% from cache), 532K written (72% thinking), 129 minutes
of model time, about 69 tokens per second overall.

## 2. Qwen4 against Haiku 5.5 (2026-12-08)

Same jobs, instructions and grader. Haiku ran in Claude Code with its default effort and none of my personal settings.

| Job | Qwen4, final setup | Haiku 5.5 |
|---|---|---|
| Gym | 24/24, 25 min | 24/24, 44 s |
| Rates | 7/7, 18 min | 7/7, 60 s |
| Insurance | 20/20, 29 min | 20/20, 29 s |
| Bank file | 65/67, 11 min | 67/67, 75 s |
| PDF | 12/13, 50 min | 13/13, 101 s |
| **Fully solved** | **3 of 5** | **5 of 5** |
| **Cost** | free | about $0.20 |

Each model used a different tool, so this compares two complete setups and not only the models.

## 3. Does a spec help? Haiku 5.5 (2026-12-08)

The plain report gives the symptom and one sentence on what should happen. The spec adds the cause, scenarios and limits.

| Job | With the spec (OpenSpec) | With a plain bug report |
|---|---|---|
| Gym | 24/24, 44 s | 24/24, 38 s |
| Rates | 7/7, 60 s | 6/7, 52 s |
| Insurance | 20/20, 29 s | 19/20, 43 s |
| Bank file | 67/67, 75 s | 63/67, 59 s |
| PDF (5) | 13/13, 101 s | 13/13, 102 s |
| **Fully solved** | **5 of 5** | **2 of 5** |
| **Cost** | about $0.20 | about $0.18 |

5. The PDF job's "spec" was a detailed validation note, not an OpenSpec change.

All 6 failures were small details that only the spec stated. The specs were written after someone had studied each bug, so they
are better than a first draft would be.

## 4. Issue, spec or plan? Qwen4 on SpecGraph

### #198 (2026-12-10)

| Instructions | Hidden tests | Time | Size of change |
|---|---|---|---|
| Issue only | 6/7 | 35 min | 405 lines |
| Issue + spec | **7/7** | **31 min** | **211 lines** |
| Issue + spec + plan | 7/7 (not a clean result, see below) | 40 min | 497 lines |

The miss: the same options in a different order should give the same result. Only the spec said so.

The model's folder was linked to the full repository, so the real fix was technically within reach. The chat histories of
these three runs show no command or file read that reached it. The histories of #190 and #210 weren't found, so those two
can't be checked.

**The third run isn't clean.** Near the end it opened the log with the earlier runs' grades. That showed it the hidden tests'
names and the one the first run had failed, and it edited its main file again afterwards. It didn't see the tests' code. The
#240 runs show no reads outside their own folder.

### #240 (2026-12-18)

Same three kinds of instructions, 50-minute limit. Each run works in an isolated copy without the real fix.

| Instructions | Hidden tests | Time | First code edit | What it delivered |
|---|---|---|---|---|
| Issue only | Failed | 50 min (cut off) | never | No changes |
| Issue + spec | **All passed** | 50 min (cut off) | after 46 min | Working feature, but its own new test file is broken |
| Issue + spec + plan | Failed | 41 min (ended by itself) | after 9 min | 2 files, doesn't compile |

- **Issue only:** 131 file reads and 53 searches, and not one edit.
- **With the spec:** it wrote the whole feature in the last 4 minutes. The new test file contains the model's own notes
  instead of finished code, so the project's test suite fails until that file is fixed or deleted. The grader removes the
  model's tests before running the hidden ones, which is why they still pass.
- **With the plan:** it wrote the main file but never connected it to the program, never tried to compile it, and stopped in
  the middle of a long stretch of thinking.

**Haiku 5.5 on the same job, with the issue + spec:**

| | Qwen4 | Haiku 5.5 |
|---|---|---|
| Hidden tests | All passed | All passed |
| Project's full test suite, with the model's own tests | Fails (its test file is broken) | Passes |
| Time | 50 min (cut off) | **3 min 25 s** |
| Cost | free | $0.12 |

Haiku ran in Claude Code with its default effort and none of my personal settings, in an isolated copy kept away from earlier
grades. Its log shows no web use and no attempt to find the real fix. It changed 8 files, 3 of them new test files.

**Muse Glimmer 1.5 on the same job, with the issue + spec:** all hidden tests passed, and so did the project's full suite with
the model's own tests. It finished by itself in **15 min 32 s**, for free, and also changed 8 files, 3 of them new tests.
It used Qwen Code, like Qwen4, with high thinking and the same 8,000 limit per reply. Haiku was about 4.5 times faster.

**Read this with care:** the spec and plan were written after seeing the real fix, and some hidden tests check details that
only the spec gives. One run each.

## 5. Other SpecGraph jobs (Qwen4 on 2026-12-10, Muse Glimmer on 2026-12-18)

| Job | Instructions | Result | Time |
|---|---|---|---|
| #190 | Symptom and expected behaviour | Passed, with the same fix as the real one | 2 min 52 s |
| #190, **Muse Glimmer 1.5** | Same, with corrected folder paths | Passed, same fix, plus its own working test | 2 min 23 s |
| #210 | Behaviour and exact names, with the project's full guide (about 24K tokens) | Passed | 19 min 21 s |
| #210 | Same, with a short guide (about 350 tokens) | Passed, but was still writing extra tests at the limit | 50 min |

## 6. Which coding tool? Qwen4 on the PDF job (2026-12-07)

Before any change, 9 of 13 tests pass. These runs used the default high effort.

| Tool | Context | Result |
|---|---|---|
| Pi | 64K | No files changed, 9/13 |
| Claude Code | 64K | No files changed, 9/13; stopped with an error after 8 min |
| Claude Code | 128K | No files changed, 9/13; only read files for 50 min |
| mini-swe-agent | not recorded | Changed 2 files, doesn't compile, 30 min |
| **Qwen Code 0.29.6** | 128K | **Changed 4 files, 11/13, broke nothing, 44 min** |

## 7. September models on the real PDF job (2026-09-24)

| Model | Tool and edit style | Result |
|---|---|---|
| gpt-oss:20b | Pi | Changed 1 file, doesn't compile, 3 min |
| gpt-oss:20b, one scenario only | Pi | Right files, doesn't compile, 3.5 min; said it couldn't finish |
| gpt-oss:20b | aider, `diff` | No changes, stuck in a loop |
| gpt-oss:20b | aider, `whole` | 3 files, compiles, **4/13: broke 6 tests that used to pass** |
| Qwen3.8-27B | Pi | No changes in 50 min |
| Qwen3.8-27B IQ3_S | aider, `architect` | No changes; part of the input was silently dropped |
| qwen2.5-coder:14b | aider, `whole` | 2 files, compiles, 9/13; part of the input was silently dropped |
| **qwen2.5-coder:14b** | **aider, `architect`** | **2 files, +15/-1 lines, compiles, 9/13. Broke nothing, fixed nothing** |
| qwen2.5-coder:14b on Vulkan | aider, `architect` | 3 files, doesn't compile |
| granite4.1:8b | aider, `whole` | No usable edit |

### On rented graphics cards

| Card | Model | Result |
|---|---|---|
| RTX A6000, 48 GB | Qwen3.6-35B-A3B Q4_K_XL | No changes, 11 min. One-scenario version: no changes, 4 min |
| RTX A6000, 48 GB | Qwen3.8-27B Q8_0 | Never graded: the rented machine went offline |
| RTX 5090, 32 GB | Qwen3.8-27B Q6_K_XL | No changes in 40 min |

Total spent on rentals: $1.36. **Decision: don't buy a bigger card for this.** These runs all used Pi, which later turned out
to be part of the problem, so they don't prove that the models can't do the work.

## 8. Practice job in Go (2026-09-23 and 09-24)

An invented job with several parts: fix a race, add expiry, add a method, change an interface. All at 64K context.

| Model | Tool | Time | Result |
|---|---|---|---|
| **gpt-oss:20b** | Pi | **85 s** | All correct |
| gpt-oss:20b | DeepSeek Harness | 194 s | All correct |
| Qwen3.8-27B IQ3_S | Pi | 370 s | All correct, and wrote its own tests |
| Qwen3.6-35B-A3B IQ3_S | Pi | 69 s | Crashes in one case it said was safe |
| gemma4:12b | Pi | 393 s | Did only half the job |

**A practice job doesn't predict real work.** gpt-oss:20b won here and failed the real job.

A smaller test, fixing one broken Go test with DeepSeek Harness: gpt-oss:20b 16 to 17 s, Qwen3.6-35B-A3B 48 s, Qwen3.8-27B 198 s.

## 9. Muse Glimmer 1.5 on seven more jobs (2026-12-19)

Muse Glimmer 1.5 (UD-Q3_K_XL) on llama.cpp b13494 with Vulkan, Qwen Code, 120K context, high thinking with an 8,000 limit per
reply, 50-minute limit, spec as instructions. One run per job. Qwen4 and Haiku are the earlier results from sections 2, 4 and 5.

| Job | Muse Glimmer 1.5 | Qwen4 | Haiku 5.5 |
|---|---|---|---|
| Gym | **24/24**, 3 min 44 s | 24/24, 25 min | 24/24, 44 s |
| Rates | **7/7**, 6 min 18 s | 7/7, 18 min | 7/7, 60 s |
| Insurance | **20/20**, 4 min 25 s | 20/20, 29 min | 20/20, 29 s |
| Bank file | **67/67**, 5 min 39 s | 65/67, 11 min | 67/67, 75 s |
| PDF | **13/13**, 9 min 59 s | 12/13, 50 min | 13/13, 101 s |
| #198, issue + spec | **All passed**, 12 min 41 s | 7/7, 31 min | not run |
| #210 | **All passed**, 15 min 6 s | Passed, 19 min 21 s | not run |
| **Cost** | free | free | about $0.20 for the five it ran |

- **All seven finished by themselves**, compile, and left the existing tests alone. The five Villaflores jobs took 30 minutes
  in total, against 133 for Qwen4.
- On #198 and #210 the project's full test suite passes too, including the tests Muse wrote.
- On the bank file, Muse reported that one existing test now fails because it checks the old rule. It left the test alone, as
  told. The real change updated that test.
- **Speed over the 7 jobs:** 39 tokens per second writing and about 1,000 reading. 196 requests, 94,000 tokens written.

**Checks before the run:** for all seven jobs, the hidden tests fail on the old code and pass with the real fix.
**Checks after:** the saved chats show no web use and no attempt to find the real fix. Each job ran in an isolated one-commit copy.

**What could be wrong with this result**
- One run per job.
- The specs are detailed and were written after each bug had been studied. A plain bug report would be harder.
- For Villaflores only the hidden tests ran, not the project's full test suite.
- Qwen4 ran the Villaflores jobs in a folder linked to the full project, and Muse in an isolated copy.
- Qwen4 ran on low thinking and Muse on high. Each had the settings that had worked for it.

## 10. Muse Glimmer 1.5 with other coding tools (2026-12-19)

Does Muse Glimmer depend on Qwen Code? Same model, server settings, instructions, graders and 50-minute limit as section 9. Every
tool had 120K of context, up to 32K tokens per reply, private settings and no web tools. One run per job and tool.

| Job | Qwen Code 0.29.6 | Pi 0.85.1 | OpenCode 1.18.30 | Claude Code 2.1.353 | DeepSeek Harness 0.3.0-rc.4 |
|---|---|---|---|---|---|
| PDF | 13/13, 9 min 59 s | 13/13, 9 min 45 s | 13/13, 8 min 4 s | 13/13, 12 min 32 s | 13/13, 10 min 10 s |
| #198, issue + spec | All passed, 12 min 41 s | All passed, 9 min 11 s | All passed, 9 min 55 s | All passed, 12 min 28 s | All passed, 7 min 27 s |
| Bank file | 67/67, 5 min 39 s | 67/67, 6 min 10 s | 67/67, 5 min 49 s | 67/67, 6 min 8 s | 67/67, 6 min 23 s |
| **Total time** | 28 min 19 s | 25 min 6 s | 23 min 48 s | 31 min 8 s | 24 min 0 s |
| Tokens written | not split out | 48,000 | 43,000 | 58,000 | 41,000 |

- **All 15 passed**, and no run changed an existing test. On #198 the project's full test suite passes too.
- **Claude Code was the slowest here** and made the model write the most. With one run each, the gaps between tools are small
  enough to be luck.
- **Qwen4 had changed nothing on the PDF job with Pi and Claude Code** (section 6). Those runs used other settings (in some a
  smaller context, shorter replies, no thinking limit), so the model isn't the only difference.
- The saved logs show no web use and no run opening an earlier solution or the original projects.

**Setup notes**
- Claude Code talks to llama.cpp directly through its Anthropic-style address (`ANTHROPIC_BASE_URL`). Everything ran on the PC.
- OpenCode downloads npm packages into its settings folder on first use and freezes meanwhile. Making that folder read-only
  stopped it, and OpenCode still worked.
- DeepSeek Harness needs one setting changed for a 120K model. It keeps 65,536 tokens free by default, on top of the 32K reserved
  for the reply, so it starts summarizing the conversation at about 22K. A first try, on the older 0.1.7-rc.1 with that default,
  summarized over and over, read the same files again and failed the PDF job at the 50-minute limit. It was stopped during the
  second job and isn't in the table. With `compaction-basic` set to `headroomTokens: 8192`, summaries start at about 80K. The
  version changed at the same time, but the server log shows the early summaries were what used up the time.
- DeepSeek Harness 0.3.0 needs Node 24.22.3 or newer.

**What could be wrong with this result:** one run each, only three jobs, and detailed instructions. The Qwen Code runs were done
a few hours earlier, and the DeepSeek Harness runs a few hours later.

## 11. Can a local model plan? Muse Glimmer 1.5 against Haiku 5.5 (2026-12-19)

Most earlier jobs came with detailed instructions, so most of the planning was already done. Here each model got only a two or three sentence
request, wrote a plan without changing code, and then a fresh session built from that plan. The plans were also swapped. Both models used
Claude Code 2.1.353. The hidden tests were changed to check behavior, not wording or names the request never mentioned; they failed on
the old code and passed with the real fix.

**Hidden tests: the same result whoever planned or built**

| Plan by | Built by | #198 (18 checks) | Build time | PDF (13 tests) | Build time |
|---|---|---|---|---|---|
| Haiku | Haiku | 17 | 1 min 43 s | 13 | 3 min 20 s |
| Muse | Muse | 17 | 7 min 3 s | 13 | 18 min 10 s |
| Haiku | Muse | 17 | 7 min 20 s | 13 | 10 min 48 s |
| Muse | Haiku | 17 | 1 min 45 s | 13 | 3 min 27 s |

All four #198 builds missed the same check: a single `--against` should keep its old scratch folder name. Both plans noticed this and
chose to change the name, because that folder is disposable. The request didn't mention it.

**The plans**, scored on a checklist written beforehand, by a reviewer (Codex) that didn't know who wrote them:

| | Muse Glimmer 1.5 | Haiku 5.5 |
|---|---|---|
| #198 | **7.5 of 9** | 5.5 of 9 |
| PDF | 7.5 of 9 | **9 of 9** |
| Total | 15 of 18 | 14.5 of 18 |
| Time to plan both | 18 min 57 s | 3 min 13 s |

- **#198: Muse's plan was better.** It saw that the new flag type would make every `clean` command fail, and said how to avoid it.
  Haiku's plan missed that, but both builders found it while building.
- **PDF: Haiku's plan was better.** It added a line explaining why the table and the total differ. Muse's plan left them different without
  explaining it on the page, and wrongly said the PDF text couldn't be read in tests with the libraries already there. The hidden tests
  don't check for that line.
- **Haiku was about 5 times as fast** from request to finished code (8 min 16 s against 44 min 10 s for both jobs), for about
  $0.33 at list prices.

**What could be wrong with this result:** two jobs and one run each. The PDF job was easier to plan than it looks, because the project's
own notes already described the causes and both models found them. Both projects are well documented. This doesn't show how either model
plans in a project without notes, or for a new feature with many open decisions.

## 12. Harder planning: a new feature with open decisions (2026-12-19)

Section 11 left harder planning untested. This job is a real SpecGraph feature that the project's notes don't explain (commit `9fe6ee6`).
Each model got only this request:

> Sometimes I want to leave some folders out of the index for one run only, without editing `specgraph.yaml`. Something like
> `specgraph index --exclude 'drafts/**'`. Anyone who uses that index later should be able to tell from `specgraph status` that
> something was left out.

Each model wrote two separate plans, and both models built from every plan. The 18 hidden checks run the finished program from
outside, so any design can pass. The old version passes 1 of 18 and the real feature passes all 18. A copy broken on purpose, so that the index
always looked out of date, failed the two checks meant to catch that.

**Hidden checks passed, out of 18**

| Plan by | Built by | Round 1 | Build time | Round 2 | Build time |
|---|---|---|---|---|---|
| Haiku | Haiku | 15 | 3 min 49 s | 16 | 4 min 54 s |
| Haiku | Muse | 14 | 15 min 23 s | 16 | 24 min 33 s |
| Muse | Haiku | 15 | 2 min 24 s | 15 | 3 min 27 s |
| Muse | Muse | 15 | 19 min 48 s | 15 | 21 min 47 s |

**The plans**, scored on a checklist written beforehand, by a reviewer (Codex) that didn't know who wrote them:

| | Muse Glimmer 1.5 | Haiku 5.5 |
|---|---|---|
| Round 1 | 7.5 of 10 | **8.5 of 10** |
| Round 2 | 8 of 10 | **8.5 of 10** |
| Time to plan | 9 min 55 s and 10 min 17 s | 1 min 13 s and 2 min 35 s |

- **All four plans saw the main trap:** the check for an out-of-date index must use the same exclusions, or it complains forever.
- **The plan mattered more than the builder.** In each round, both builds from the same plan shared most or all of their failures.
- **Muse's plans never said what happens when a pattern matches nothing.** All four builds from them accept a mistyped folder without a warning.
- **Haiku's plans covered that, but added problems of their own.** The first made it an error, which also rejected a plain folder name such as
  `drafts`. In both rounds, an excluded folder that can't be read stops the run.
- **No build passed everything.** All eight leave files behind after rejecting a bad pattern used with `--against`. Only Haiku's second plan
  asked to check the pattern before opening the index, which is early enough without `--against` but not with it.
- **Haiku was about 5 times as fast** from request to finished code: 12 min 31 s for both rounds against 61 min 47 s, for about
  $0.57 at list prices.

**What could be wrong with this result:** one job and two rounds, so a difference of one check or one point is only a hint. Muse ran on high
effort and Haiku on medium, which is what Claude Code sends when no level is set. Section 11 used the same settings. Haiku on high is below.

### Haiku again, on high effort

Same request, rules and checks, with two new plans, each built by Haiku. All six plans were then scored together, again without names. The four
earlier plans got exactly the same scores as the first time.

| | Haiku, medium | Haiku, high | Muse Glimmer 1.5, high |
|---|---|---|---|
| Plan scores | 8.5 and 8.5 | **9.5 and 8.5** | 7.5 and 8 |
| Checks passed, building from its own plan | 15 and 16 | 15 and 16 | 15 and 15 |
| Time, both rounds | **12 min 31 s** | 16 min 43 s | 61 min 47 s |
| Cost at list prices | $0.57 | $0.93 | free |

- **High effort didn't produce better programs here.** It took about a third longer and cost about 60% more.
- **The best-scored plan had a mistake the checklist didn't cover.** It claimed that a plain folder name such as `drafts` can't match a folder, so
  its build leaves nothing out for that name. It does say that nothing matched.
- **The same two checks failed in every Haiku build from a Haiku plan,** on both levels: the files left behind with `--against`, and the folder that
  can't be read.
- **Grader fix:** the second build reports "0 documents" when nothing matches, and the grader didn't count that as a warning, although it
  accepted "0 files". After the fix, that build went from 15 to 16. The eight earlier builds were graded again and didn't change.
