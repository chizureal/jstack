# Playbook: MVP

Goal: take an idea to a working first version the user can run today, with every
acceptance check accounted for.

## Ask first (only these)

Ask one question, then proceed, only if:

- the idea could mean two very different products and a wrong guess wastes the build;
- it needs something only the user has (an account, an API key, real data);
- the target platform is unclear and matters (web, iOS, CLI).

Otherwise choose defaults and say what you chose.

## Defaults

- The smallest stack that runs with no install and no build step. For anything
  visual: plain HTML, CSS and JavaScript modules served by a small static server
  script in the project. For a command-line tool: Node if it is installed,
  otherwise Python, standard library only.
- No frameworks, accounts, databases or external services unless the idea is
  impossible without them.
- One core loop done properly beats five features sketched. Cut scope, not quality,
  and write what you cut into the contract.
- Create the project in the working directory if it is empty, otherwise in a new
  subfolder named after the product.

## Phases

### 1. Look
Check the working directory and available runtimes in one or two commands.

### 2. Design (director)
Decide the product: who it is for, the core loop, the three to five things the user
can do, what "works" means, the architecture and its seams. Make every big decision
here, yourself.

### 3. Contract (director)
Write `DESIGN.md` in the project root from `templates/contract.md`, including the
acceptance checks. Keep it under about 200 lines. Then create `.jstack/STATE.md`
from `templates/state.md`.

### 4. Build (parallel)
Write each brief from `templates/brief.md` and launch in one message:

- **builder-logic.** State, rules, data, no UI access. Owns a headless test and
  uses it to check invariants and tune.
- **builder-ui.** Rendering, input, screens. Codes against the contract.
- **chore.** README, package file, run config, ignore file, and the server script
  when the contract gives its content exactly.

Record each owner's done-checks in the state file. Tell the user in a few lines
what the design is and who is building what. Fit the
split to the product: a CLI tool may need one builder and one chore. Do not add
agents to fill the pattern.

### 5. Integrate (director)
Read the reports. Reconcile deviations. Run the tests yourself. Fix small seams
directly; send real changes back to the owning builder. Rule on any safety net a
builder added.

### 6. Verify
1. Start the product from a plain shell and confirm it answers. Write
   `.jstack/VERIFY.md` from `templates/verify.md` with what you just did.
2. Launch a `jstack:verifier` with the contract path and the recipe path. It returns a result and evidence for each.
3. While it runs, use the main path yourself and judge quality.
4. Send each FAIL to the owning builder with the evidence, then re-check it. Two
   rounds at most per check. If the verifier could not follow the recipe, fix the
   recipe.

Skip the verifier only when the product has no surface a second agent can drive;
then run the checks yourself and say so in the report.

### 7. Report
Write the lessons and the final ledger into the state file, then close with
`templates/report.md`.

Do not commit, push or publish unless the user asked.
