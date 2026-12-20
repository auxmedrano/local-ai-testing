# Muse Glimmer cheat sheet

How to run Muse Glimmer 1.5 on the PC. `muse`, `muse-code` and `dsh` are small scripts of my own on that PC, so they don't come with the model.

## Code with it

```
cd my-project
muse-code
```

This turns Muse on if it's off, and opens Claude Code on it in that folder. When you finish:

```
muse off
```

**Muse stays on until you run `muse off`,** even after you close the coding tool.

## Pick the coding tool

| Command | Opens | Asks before editing? | Time for 3 test jobs |
|---|---|---|---|
| `muse-code` | Claude Code | Yes | 31 min 8 s |
| `muse-code opencode` | OpenCode | Yes | 23 min 48 s |
| `muse-code qwen` | Qwen Code | Yes | 28 min 19 s |
| `muse-code deepseek` | DeepSeek Harness, in the browser | **No**, not inside the folder | 24 min |
| `muse-code deepseek "task"` | DeepSeek Harness, one task, no browser | **No**, not inside the folder | |

All four passed the same three jobs, one run each, so pick the one you like. For DeepSeek Harness, save your work in git first. In the browser version,
press Ctrl+C in the terminal to close it.

## Chat with it in Hermes

```
muse on
hermes -m muse
```

Turn Muse on first. With Muse off, Hermes just hangs.

## Turn it on and off

| Command | What it does |
|---|---|
| `muse on` | Turns it on with the Hermes settings |
| `muse off` | Turns it off and frees the graphics card |
| `muse status` | Says `on`, `loading` or `off` |
| `muse log` | Shows the last messages, if something fails |
| `muse-code --help` | Short reminder of the coding commands |

## Two settings: coding and Hermes

| | Coding | Hermes |
|---|---|---|
| Started by | `muse-code` | `muse on` |
| Context | 120,000 tokens | 64,000 tokens |
| Thinking | high | medium |

To start the coding settings by hand: `CTX=120000 EFFORT=high muse on`

## If something goes wrong

| Message or problem | What to do |
|---|---|
| "Ollama has a model on the graphics card" | If nothing is using it: `muse-code --free` or `muse on --free` |
| "Muse is on with the smaller Hermes settings" | If Hermes isn't using it: `muse off`, then `muse-code` |
| "The graphics card is busy" | Close whatever is using it, such as a game or another model |
| "Muse is still loading" | Wait a minute and try again |
| It failed to start | `muse log` |

## Good to know

- Only one model fits on the graphics card at a time.
- Muse answers one request at a time, so use one tool at a time.
- It writes about 40 tokens per second. The coding jobs I tested took 2 to 16 minutes each.
- It's free, and the model runs on the PC, so your code isn't sent to a cloud model.
- It can't turn thinking fully off. The lowest level is low.
