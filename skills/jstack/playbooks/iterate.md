# Playbook: iterate

Goal: change a project that jstack already built (a feature, a fix, a balance or
polish pass) without losing the contract or the checks.

## Phases

### 1. Load
Read `.jstack/STATE.md` and the contract it names. Run the test command so you know
the starting point.

If there is no state file, **adopt** the project first: read the code and any
design document, write a contract from `templates/contract.md` that describes what
exists (reuse a design document that already serves as one), write acceptance
checks for the current behaviour, and create `.jstack/STATE.md` with phase `done`.
Tell the user in two lines that you did this, then carry on.

### 2. Decide (director)
State the change in one line and decide its design yourself. Name what it touches:
which rules, which interfaces, which owners. If it is a few lines with a known
cause, make it directly and skip to phase 5.

### 3. Amend the contract
Edit the contract before anyone codes: changed rules and numbers, changed or new
interfaces, and new or changed acceptance checks for the behaviour you want.
Record the decision and its reason in the state file.

### 4. Build
Send each part to the role that owns those files.

- If the agent that built the module is still reachable in this session, resume
  it; it already knows the code.
- Otherwise start a fresh builder and point it at the contract, the state file
  and its files.

Give targets as checks the builder can measure ("mean trees per side between 6 and
14 at ten minutes"), not as adjectives. One owner per file still holds; parts that
touch different owners run in parallel.

### 5. Verify
Run the tests yourself. Have a `jstack:verifier` run the new and changed acceptance
checks, plus every check that touches the same area, against the real product.
Look at the change yourself. A fix that breaks an old check is not done.

### 6. Report
State-file phases for this playbook are `iterate: build`, `iterate: verify` and
`done`. Update the ledger, open problems, next steps and lessons in the state file. Close
with `templates/report.md`, covering only what changed and the checks that were
re-run.
