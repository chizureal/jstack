# Playbook: resume

Goal: continue a jstack project in a new session, from the state file alone.

1. Read `.jstack/STATE.md` and the contract it names. If there is no state file but
   the directory holds a project, run `playbooks/iterate.md`, which adopts it. If
   the directory is empty, say there is nothing to continue and stop.
2. Read the playbook the state file records (`playbooks/mvp.md`, plus
   `playbooks/game-mvp.md` for a game). Its phases are the ones you continue.
3. Check that reality matches the file: the listed files exist, the test command
   runs, the product starts. Note any difference in the state file.
4. Tell the user in three or four lines where things stand: phase, failing or
   unrun checks, open problems, and the next step you are about to take.
5. Continue from the recorded phase of that playbook:
   - **look, design or contract**: finish it and go on.
   - **build**: agents from the earlier session are gone. For each owner whose
     done-checks in the state file do not pass, start a fresh builder pointed at
     the contract, the state file and its files.
   - **integrate, verify or report** (also `iterate: …` phases): carry on from
     that phase.
   - **done**: take the first item under Next steps and run
     `playbooks/iterate.md` on it.
6. Keep the state file current as you go, and close with `templates/report.md`.
