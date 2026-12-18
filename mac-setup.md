# Run Qwen4 on the MacBook

Goal: see how fast the MacBook runs the same Qwen4 model as the PC, then decide whether to give it a real coding job.

**Status (2026-12-18): not tried yet.** The steps come from Strata's own guides. Strata has no published results for an
M5 with 24 GB, so the speed is unknown.

## Before you start

| Needed | This Mac |
|---|---|
| Apple chip (M1 or newer) | M5 |
| macOS 26 or newer for full speed | 27.2.1 |
| At least 16 GB of memory | 24 GB |
| About 40 GB of free disk space | 287 GB |

If this is a work computer, check that you're allowed to install this kind of software.

## 1. Install Strata

It goes in your home folder and doesn't need an administrator password.

```sh
curl -fsSL --connect-timeout 15 --max-time 120 https://github.com/Niko1221/Strata/releases/latest/download/install.sh -o install.sh && sh install.sh
```

## 2. Start it

Close heavy apps first, because the model needs most of the free memory.

```sh
strata launch
```

If it says "command not found", use `~/.local/bin/strata launch`.

## 3. Choose the model

Pick **Qwen4-35B-A3B**, then **Strata Compact**. The download should be about 30 GB.

Don't pick Balanced or Ultra: they are too big to fit in this Mac's memory. If Compact isn't in the list, stop there.

## 4. Test the speed

Leave Strata running, open a second Terminal window and paste this:

```sh
curl -s -w '\nseconds: %{time_total}\n' http://127.0.0.1:8080/v1/chat/completions -H 'Content-Type: application/json' -d '{"model":"qwen4-35b-a3b-compact","reasoning_effort":"low","max_tokens":1500,"messages":[{"role":"user","content":"Write a Go function that merges overlapping intervals, with table-driven tests."}]}'
```

Run it twice and keep the second result, since the first can include warm-up time.

**Rough speed = `completion_tokens` divided by `seconds`.** The PC writes about 108 tokens per second.

## 5. Write down the result

| Date | Strata version | completion_tokens | seconds | Tokens per second |
|---|---|---|---|---|
| | | | | |

## What next

- **Usable speed:** give the Mac a coding job the PC has already done, and compare them.
- **Very slow:** stop there and delete the model.

The Mac gets a newer Strata version than the PC has, so the comparison is close but not exact.

## Stop it or remove it

- **Stop:** press Ctrl+C in the window where Strata is running. If the model keeps running, use
  `strata runtime stop`.
- **Remove:** Strata's program files are in `~/.local/share/strata`, with a link at `~/.local/bin/strata`. Check where the
  model was saved before deleting anything: the installer may offer another folder.

## Sources

- [Strata](https://github.com/Niko1221/Strata)
- [Strata's Mac guide](https://github.com/Niko1221/Strata/blob/main/docs/MAC.md)
