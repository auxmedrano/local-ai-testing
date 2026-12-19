# Everyday tasks in Hermes (2026-12-18)

Hermes Agent 1.0.2 on the PC. Four tasks on made-up files, three times per model, graded by a script. Both models had 64K of
context, medium thinking, the same instructions and a 10-minute limit. I also read every answer.

| Task | gpt-oss:20b (Ollama) | Muse Glimmer 1.5, 3-bit (llama.cpp) |
|---|---|---|
| Find the current decision in 62 notes, where an older one was replaced | 3 of 3 | 3 of 3 |
| List the assigned tasks from meeting minutes in Spanish | 3 of 3 | 3 of 3 |
| Add up 400 expenses by category, skipping cancelled ones | 2 of 3 | 3 of 3 |
| Move invoices into folders by month, leaving other files alone | 2 of 3 | 3 of 3 |
| **Total** | **10 of 12** | **12 of 12** |
| **Average time per task** | **18 s** (10 to 32) | 39 s (33 to 49) |

**gpt-oss's two mistakes**
- It said it had written the totals file, but the file didn't exist. Hermes showed a warning about the failed edit.
- It left a stray folder with its own script among the invoices, and said everything else was untouched.

**Limits**
- Twelve short tasks per model. A gap of 2 is a hint, not proof.
- Each model kept the same temporary Hermes folder for its 12 tasks, so a script left by one round was still there in the next.
  Muse Glimmer ran into this twice and still got the right totals.
- Muse Glimmer wrote at 41 tokens per second here.

# Web search and long conversations in Hermes (2026-12-19)

Same two models, this time in the real Hermes 1.0.2 install. Each test ran once per model, graded by a script.

| Test | gpt-oss:20b | Muse Glimmer 1.5, 3-bit |
|---|---|---|
| Web search: newest Python, Node.js LTS and PostgreSQL, with the page address | 3 of 3, average 9 s | 3 of 3, average 24 s |
| Long conversation, 16 messages | 16 of 16, 2 min 14 s in total | 16 of 16, 3 min 53 s in total |
| Pause while Hermes shortened the conversation | 8 s | 49 s |

**How the long conversation worked:** three facts, then a correction to one of them, then 12 files of about 34,000 characters to
read, then recall the facts and save them to a file. The log shows that Hermes shortened each conversation once, at about 60,000 tokens.

**Limits**
- One run per model, so this shows that both work, not which one is better.
- Hermes is set to protect the first messages when it shortens a chat, and the facts were in those messages. Facts given in the
  middle of a long chat were not tested.
- The web answers were checked against endoflife.date. The page addresses were not opened to confirm them.
- A first attempt was discarded: Hermes rejected every message before it reached a model. It worked after removing the
  `--source test` option from the script.
- Starting Hermes by itself after a PC restart was not tested.
