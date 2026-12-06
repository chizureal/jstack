# Playbook: game MVP

Read `playbooks/mvp.md` first. This playbook follows the same phases and changes what goes
into the design, the contract, the split and the verification. The state file,
templates and report are the same.

Build original games: new designs, a genre, a mechanic, the user's own ideas and
assets. Do not recreate a specific existing game's name, characters, levels or look.

## Design (director)

Turn the pitch into a game a person can lose. Decide and write down:

- **Fantasy and goal**: who the player is, how they win, how they lose.
- **Core loop**: the 30-second cycle of what the player does, and why it stays
  interesting (a pressure, a trade-off, an opponent).
- **Resources and verbs**: at most three resources and five player actions.
- **Opposition**: what pushes back (rivals, a timer, scarcity), playing by rules
  the player can read.
- **Arc and pacing targets** in minutes: first meaningful choice, first threat,
  typical game length. A player who does nothing must lose.
- **Controls**: mouse and a few hotkeys. Every action reachable both ways.
- **Look**: procedural art drawn in code, no asset files, one coherent palette.

Where the pitch is vague, choose the version with the clearest core loop. If the
pitch implies something that does not work as stated (a character that cannot
move, say), invent the mechanic that makes it playable and say so.

## Contract: `GDD.md`

Name the contract `GDD.md` instead of `DESIGN.md`; it may run to about 300 lines.
Unless the user names another platform, the game is a web page drawn on a canvas.
In addition to the standard
contract contents it specifies:

- the world (size, generation, terrain) and every rule with starting numbers;
- a **pure simulation API**: create a game from a seed, advance it by a fixed time
  step, check whether an action is allowed (with a short human-readable reason and
  the cost), perform an action, and read out scores;
- the full **state shape** that rendering reads and never mutates;
- an append-only **event list** the interface uses for effects and the log;
- difficulty as a single multiplier, not separate rule sets.

## Split

- **builder-logic (Opus): simulation and opponents.** Config with every tunable,
  simulation, AI that uses the same action API as the player (no cheats), and a
  headless test that: runs several seeds with an idle player; runs several seeds
  with the AI playing the player's side; asserts invariants; reports winners, game
  length and pacing against the targets. It tunes until games end, no side wins
  every seed, and a step is cheap enough for 4× speed.
- **builder-ui (Opus): rendering, HUD and input.** Fixed-timestep loop with pause
  and speed controls, canvas that scales to the window, HUD that never covers the
  play area, live costs and disabled-reason tooltips from the action check, start
  screen with a five-line how-to and difficulty, end screen with stats and replay.
  Exposes the live state on `window` for debugging.
- **chore (Sonnet).** README (how to run, controls, win and lose), package file,
  run config, ignore file.

## Acceptance checks

Include at least: a game starts from the start screen; each player action works by
mouse and by hotkey; a disabled action explains why; pause and speed controls work;
a win and a loss each reach the end screen; replay starts a fresh game; the console
stays free of errors through a full game.

## Verify

The verifier runs the acceptance checks. The director, beyond the standard look:

- Start a game and perform each core action by hand at least once.
- Fast-forward by stepping the simulation from the page with the AI playing the
  player's side, then look at a mid-game screen and an end screen.
- Judge the game, not only the code: Is one strategy dominant? Does any resource
  stop mattering? Is defeat sudden or readable? Does the stated win condition
  actually get reached, or does a safety net end most games?

## Report

Add to the standard report: how it plays in five lines, pacing numbers from the
headless test, and the balance problems you saw. Offer a balance pass as the next
step when you found any, and send it to the builder that owns the simulation.
