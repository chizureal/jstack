# jstack

One command that directs a small team of models to deliver a piece of work.

```
/jstack create an MVP of <idea>
/jstack create a game MVP of <game description>
```

The session model is the **director**: it designs, writes the contract, splits the
work, integrates and verifies. **Opus** subagents build. **Sonnet** subagents do
chores. Run it on the strongest model you have (Fable) so the director is the best
thinker on the team.

## How it works

```mermaid
flowchart TB
    U(["<b>You</b><br/>/jstack create a game MVP of …"])

    subgraph DIRECT["DIRECTOR · session model (Fable)"]
        direction TB
        R["<b>1 · Load rules</b><br/>model-roles · orchestration"]
        P{"<b>2 · Pick playbook</b>"}
        D["<b>3 · Design</b><br/>core loop · scope · big decisions"]
        C[/"<b>4 · Contract</b><br/>DESIGN.md or GDD.md<br/>file ownership · interfaces · numbers"/]
        G["playbooks/<b>game-mvp.md</b>"]
        M["playbooks/<b>mvp.md</b>"]
        R --> P
        P -- "a game" --> G
        P -- "anything else" --> M
        G --> D
        M --> D
        D --> C
    end

    subgraph BUILD["5 · BUILD · in parallel, one owner per file"]
        direction LR
        A["<b>Builder A · Opus</b><br/>logic · rules · AI<br/>headless test + tuning"]
        B["<b>Builder B · Opus</b><br/>rendering · HUD · input<br/>screens"]
        S["<b>Chore · Sonnet</b><br/>README · package<br/>run config"]
    end

    subgraph CHECK["DIRECTOR · session model (Fable)"]
        direction TB
        I["<b>6 · Integrate</b><br/>read reports · reconcile seams<br/>small fixes directly"]
        V["<b>7 · Verify</b><br/>run tests · run the app · use it"]
        I --> V
    end

    O(["<b>8 · Report</b><br/>how to run · who did what<br/>verified · unverified · weak spots"])

    U --> R
    C --> A & B & S
    A -- "report" --> I
    B -- "report" --> I
    S -- "report" --> I
    V -- "change needed:<br/>resume the owning builder" --> BUILD
    V --> O

    classDef user fill:#1f2937,stroke:#111827,color:#f9fafb
    classDef director fill:#6d28d9,stroke:#4c1d95,color:#ffffff
    classDef contract fill:#b45309,stroke:#78350f,color:#ffffff
    classDef playbook fill:#ede9fe,stroke:#6d28d9,color:#2e1065
    classDef opus fill:#1d4ed8,stroke:#1e3a8a,color:#ffffff
    classDef sonnet fill:#047857,stroke:#064e3b,color:#ffffff

    class U,O user
    class R,P,D,I,V director
    class G,M playbook
    class C contract
    class A,B opus
    class S sonnet
```

Purple is the director thinking and checking, amber is the contract every agent
reads, blue is Opus building, green is Sonnet doing chores.

## What it does

1. Designs the product and writes one contract file in your project (`DESIGN.md`,
   or `GDD.md` for a game): file ownership, interfaces, rules, run and test commands.
2. Launches builders and a chore agent in parallel, each owning its own files.
3. Integrates the pieces, runs the tests, runs the app and uses it.
4. Reports what was built, who did what, what was verified and what is weak.

## Layout

```
.claude-plugin/plugin.json        Claude Code plugin manifest
.claude-plugin/marketplace.json   lets this repo be added as a marketplace
.cursor-plugin/plugin.json        Cursor plugin manifest
skills/jstack/SKILL.md            the /jstack command: loads rules, picks a playbook
skills/jstack/playbooks/          mvp.md, game-mvp.md
agents/builder.md                 Opus builder      (jstack:builder)
agents/chore.md                   Sonnet chore agent (jstack:chore)
rules/model-roles.mdc             who does what
rules/orchestration.mdc           contract-first, briefs, integration, verification
```

## Install in Claude Code

From a local clone:

```bash
claude plugin marketplace add /absolute/path/to/jstack
claude plugin install jstack@jstack-marketplace
```

Add `--scope project` to the install to record it in the project's
`.claude/settings.json`. Once the repo is on GitHub, `claude plugin marketplace add
<owner>/jstack` works the same way.

To try it without installing:

```bash
claude --plugin-dir /absolute/path/to/jstack
```

The command is `/jstack:jstack`; plain `/jstack` also works when no other command
has that name.

## Use in Cursor and other tools

`.cursor-plugin/plugin.json` points Cursor at the same `skills/`, `agents/` and
`rules/` folders. Agent files name Claude models (`opus`, `sonnet`); in a tool with
other model names, keep the roles and change the `model:` lines. Any tool that can
read a markdown file can run jstack by being told to follow
`skills/jstack/SKILL.md`.

## Adding a playbook

1. Add `skills/jstack/playbooks/<name>.md` (phases, defaults, the split, how to
   verify).
2. Add a row to the playbook table in `skills/jstack/SKILL.md`.

Planned: `ios-app.md`, to bootstrap an iOS project from scratch.
