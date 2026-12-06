# jstack and pstack

[pstack](https://github.com/cursor/plugins/tree/main/pstack) is the inspiration.
This page says where the two differ and where each is the better choice. It is
based on a read of pstack's entry skill, three playbooks, five routed skills, its
guide and its Claude Code notes in December 2026, not on running it.

## Different jobs

| | pstack | jstack |
|---|---|---|
| Built for | Engineering work in an existing codebase: features, bugs, refactors, PR stacks, overnight runs | Taking an idea to a running product, then iterating on it |
| Size | About 22 playbooks, 50 skills, 24 principles | 1 command, 5 playbooks, 5 templates, 3 agents, 2 rule files |
| Entry | `/poteto-mode`, then playbooks and routed skills | `/jstack <what you want>` |
| Home harness | Cursor, with a generated Claude Code copy | Claude Code, with a Cursor manifest over the same files |

## Where jstack does more

| Topic | pstack | jstack |
|---|---|---|
| New project from an idea | No greenfield playbook; unmatched work goes to a general figure-it-out skill | `mvp` and `game-mvp` playbooks: design, stack defaults, scope cuts, build, run |
| Interface contract before parallel work | File scopes and data shapes per brief; no single required contract document | One contract file with file ownership and interfaces as code, required before any agent starts |
| Definition of done | Verification per playbook; "inconclusive is not a pass" | Numbered acceptance checks written before the build; each ends as PASS, FAIL or NOT RUN in a ledger |
| Who verifies | A separate verifier agent | The builder's test, a separate verifier agent, and the director using the product itself |
| State across sessions | Plan files, a session-pickup playbook, an optional decision log | `.jstack/STATE.md` always written: phase, owners, decisions, check ledger, next steps; `/jstack continue` reads it |
| Project setup | `/setup-pstack` configures models per user; optionally generates a project verification skill with a feature map | `/jstack setup` adopts the project: contract, acceptance checks, state file and a verify recipe proven by a verifier. No model setup step; jstack works without setup |
| Domain playbooks | None | Games now; iOS planned |
| Standard final report | Reply shape varies by playbook | One template: checks table, who did what, what is weak |
| Learning curve | A guide in ten parts | One command and five ideas |

## Where pstack does more

Use pstack, or borrow from it, when you need these. jstack does not have them.

- **Breadth for existing code**: bug-fix, refactoring, performance, investigation,
  forensics and visual-parity playbooks.
- **Shipping**: PR stacks, landing order, per-PR verdicts, babysitting CI.
- **Design tools**: `arena` (several candidates, cross-vendor judge, graft the
  best parts) and `interrogate` (adversaries who must prove a break by running it).
- **A principles library**: 24 named engineering principles the agent cites.
- **Unattended runs**: autopilot and pause-safely playbooks.
- **Model setup**: a setup command with model detection, budgets, effort levels
  and cross-vendor review panels. jstack has a role table and a one-file override.
- **Maturity**: many releases and real use. jstack is at 0.3; the workflow it
  encodes has built one game, and jstack itself has not yet been run end to end.

## What jstack took from pstack

- An independent verifier that did not write the code.
- "Inconclusive is not a pass."
- Settle a fork with a prototype instead of a question.
- Label claims as measured, inferred or guessed.
- One entry command that routes to playbooks.
- A per-project recipe for launching and driving the product, proven by running it
  once (pstack generates a verification skill; jstack writes `.jstack/VERIFY.md`).

## How to tell whether jstack is getting better

Claims on this page should be checked by use, not by reading. For each release, run
the same three prompts in an empty folder and record:

1. Did it produce a running product without a follow-up prompt?
2. How many acceptance checks passed, failed and were not run?
3. Did the verifier or the director find something the builders' tests missed?
4. Could a new session continue from `.jstack/STATE.md` alone?
5. Wall-clock time and number of agents used.
