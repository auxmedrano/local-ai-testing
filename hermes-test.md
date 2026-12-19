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
