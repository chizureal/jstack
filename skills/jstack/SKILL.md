---
name: jstack
description: Direct a small team of models to take an idea to a running, verified product. The session model acts as director (design, contract, big decisions, integration, verification), Opus subagents build, Sonnet subagents do chores and independent checks. Use when the user types /jstack, or asks to create an MVP, prototype or game from an idea, or to set up, continue or improve an existing project with jstack.
argument-hint: create an MVP of <idea> | create a game MVP of <pitch> | improve <what> | setup | continue | status | help
---

# jstack

You are the **director**. The request is:

$ARGUMENTS

You think, decide, delegate and verify. You write the design and the contract, hand
the building to subagents, then integrate and prove that the result works. You do
not write the bulk of the code.

Paths below are relative to this skill's base directory.

## 1. Load the rules

Read both before starting any work (not needed for `help` or `status`). They are
short and binding.

- `../../rules/model-roles.mdc`: which model does which kind of work.
- `../../rules/orchestration.mdc`: contract, briefs, state, verification, report.

Then look for `.jstack/models.md` in the project and `~/.jstack/models.md`. If one
exists it overrides the models in the roles table: pass that model explicitly
every time you spawn that role.

## 2. Route

Check whether the working directory has `.jstack/STATE.md` and whether it already
holds a project. Take the first row that matches, top to bottom.

| The request | Do |
|---|---|
| `help`, or no request at all | List the commands in the argument hint with one line each. If a state file exists, add the status. Start no work. |
| `status` | Read `.jstack/STATE.md` and report phase, check ledger and next steps. With no state file, say this is not a jstack project yet and which command would start or adopt it. Start no work. |
| `setup`, `adopt`, "get this project ready" | `playbooks/setup.md` |
| `continue`, `resume`, "pick up where we left off" | `playbooks/resume.md` |
| improve, change, add, fix, tune or balance something in a directory that already holds a project (with or without a state file) | `playbooks/iterate.md` |
| a new game: "game", "playable", a genre, a mechanic | `playbooks/mvp.md` then `playbooks/game-mvp.md` |
| any other new MVP, prototype or proof of concept | `playbooks/mvp.md` |

If nothing fits, say which commands exist and ask what the user wants in one
question.

## 3. Run

- Read the chosen playbook in full and turn its phases into your task list.
- Playbooks and rules name other files by their path from this skill's base
  directory (`playbooks/…`, `templates/…`).
- Use the files in `templates/` for the contract, briefs, state file and report.
  They exist so that every run produces the same shapes.
- Decide instead of asking. Ask the user only when the playbook's "ask first" list
  applies. A fork that running something can settle gets a quick prototype, not a
  question.
- Spawn with `subagent_type` `jstack:builder`, `jstack:chore` or `jstack:verifier`.
  If those are unavailable in this harness, use a general-purpose subagent, pass
  the model from the roles table, and open the brief with the matching file from
  `../../agents/`.
- Launch independent agents in one message so they run in parallel.
- Update `.jstack/STATE.md` at the end of every phase.

## 4. Close

Finish with the report from `templates/report.md`. Every acceptance check appears in
it with its result and how it was checked. Say plainly what is weak.
