# Playbook: setup

Goal: make an existing project ready for jstack, then stop. Nothing about the
product changes. Safe to run again: read what exists first and update it.

Setup is optional. `playbooks/iterate.md` runs these same steps the first time it
meets a project with no state file.

## Phases

### 1. Look
Read the README, any design document, the package or build files and the source
layout. Work out: what the product is, what kind of surface it has (web page,
command line, API, mobile app, library), how to run it and how to test it.

### 2. Make it start
Run the test command and start the product. If it does not build or start, fix
that first with the smallest change, and say what you changed. If you cannot make
it start, stop and report why; do not write a recipe for a product that does not
run.

### 3. Adopt
- **Contract.** If a design document already works as a contract, reuse it and add
  what is missing. Otherwise write `DESIGN.md` from `templates/contract.md`,
  describing what exists: files and the owner role each would have, the main
  interfaces, and the run and test commands.
- **Acceptance checks.** Write 6 to 12 checks for current behaviour, with how to
  reach each one and its gotchas.
- **State.** Create `.jstack/STATE.md` from `templates/state.md` with phase `done`.

### 4. Verify recipe
Write `.jstack/VERIFY.md` from `templates/verify.md`: how to launch the product,
confirm it is up, drive it, capture evidence and clean up. Every line comes from
what you actually ran in phase 2; no placeholders.

### 5. Prove it
Launch a `jstack:verifier` with only the contract path and the recipe path. It
follows the recipe and runs the acceptance checks. A recipe the verifier could not
follow is not done: fix the recipe and run it again, twice at most. Record the
results in the state file's ledger. Checks that fail describe existing bugs: list
them under Open problems; do not fix them here.

### 6. Report
Close with `templates/report.md`: what the project is, the files you wrote, the
check results, anything you had to fix to make it start, and the commands the user
can run next (`/jstack improve …`, `/jstack status`).
