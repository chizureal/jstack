# Playbook: MVP

Goal: a working first version of the idea that the user can run today, with an
honest account of what is and is not proven.

## Ask first (only these)

Ask one question, then proceed, only if:

- the idea could mean two very different products and a wrong guess wastes the build;
- it needs something only the user has (an account, an API key, real data);
- the target platform is unclear and matters (web, iOS, CLI).

Otherwise choose defaults and say what you chose.

## Defaults

- The smallest stack that runs with no install and no build step. For anything
  visual: plain HTML, CSS and JavaScript modules served by a small static server
  script in the project.
- No frameworks, accounts, databases or external services unless the idea is
  impossible without them.
- One core loop done properly beats five features sketched. Cut scope, not quality.
- New folder: create the project in the current working directory if it is empty,
  otherwise in a new subfolder named after the product.

## Phases

### 1. Look
Check the working directory and which runtimes are available. Keep it to one or two
commands.

### 2. Design (director)
Decide the product: who it is for, the core loop, the three to five things the user
can do, what "works" means. Decide the architecture and the seams between modules.
Make every big decision here, yourself.

### 3. Contract (director)
Write `DESIGN.md` in the project root, following the contract rules: design in
brief, file ownership, interfaces as code, tunable numbers, run and test commands.
Keep it under about 200 lines. This is the only planning document.

### 4. Build (parallel)
Launch in one message:

- **Builder A (Opus): logic.** State, rules, data, no UI access. Owns a headless
  test and uses it to check invariants and tune.
- **Builder B (Opus): interface.** Rendering, input, screens. Codes against the
  contract; does not start servers or browsers.
- **Chore (Sonnet).** README, package file, run config, ignore file, server script
  if the contract specifies its content exactly.

Tell the user in a few lines what the design is and who is building what. While
agents run, do not duplicate their work.

Adjust the split to the product. A CLI tool may need one builder and one chore. Do
not add agents to fill the pattern.

### 5. Integrate (director)
Read the reports. Reconcile deviations. Run the tests yourself. Fix small seams
directly; send real changes back to the owning builder.

### 6. Verify (director)
Start the app and use it: the main path by hand, console clean, an end state
reached. Fast-forward through the logic layer where a full run would take too long.

### 7. Report
What it is and the command to run it. Who did what. What you verified by hand, what
only automation covered, what is unverified. The weaknesses you saw. One or two
next steps, the most valuable first.

Do not commit, push or publish unless the user asked.
