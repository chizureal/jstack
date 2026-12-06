<!-- The closing message to the user. Plain sentences, most important first. -->
**<Product> is <built and running | built but failing A3 | …>.** <One sentence on
what it is. The command to run it, in its own code block.>

**How it works** — three to five lines a newcomer can follow.

**Who did what** — director, each builder, verifier, chore: one line each.

**Checks**

| ID | Check | Result | How it was checked |
|---|---|---|---|
| A1 | … | PASS | verifier, in the browser |
| A2 | … | FAIL | director: <what happened> |
| A3 | … | NOT RUN | <why> |

**What is weak** — the problems you saw, including any safety net a builder added
and any design change made along the way. Mark each claim measured, inferred or
guessed where it is not obvious.

**Next** — one or two steps, the most valuable first. State lives in
`.jstack/STATE.md`; `/jstack continue` picks it up.
