# jstack

One command that takes an idea to a running, verified product by directing a small
team of models.

```
/jstack create an MVP of <idea>
/jstack create a game MVP of <game description>
/jstack improve <what to change>      in any existing project
/jstack setup                         adopt a project: contract, checks, verify recipe
/jstack continue                      pick up in a new session
/jstack status                        where the project stands
/jstack help
```

The session model is the **director**: it designs, writes the contract, splits the
work, integrates and verifies. **Opus** builds. **Sonnet** verifies independently
and does chores. Run it on the strongest model you have (Fable) so the best thinker
makes the decisions and cheaper models do the typing.

## How it works

```mermaid
flowchart TB
    U(["<b>You</b><br/>/jstack create a game MVP of …"])

    subgraph DIRECT["DIRECTOR · session model (Fable)"]
        direction TB
        R["<b>1 · Load rules</b><br/>model-roles · orchestration"]
        P{"<b>2 · Route</b>"}
        G["playbooks/<b>game-mvp.md</b>"]
        M["playbooks/<b>mvp.md</b>"]
        D["<b>3 · Design</b><br/>core loop · scope · big decisions"]
        C[/"<b>4 · Contract</b><br/>file ownership · interfaces<br/>acceptance checks A1…An"/]
        R --> P
        P -- "a game" --> G
        P -- "anything else" --> M
        G --> D
        M --> D
        D --> C
    end

    subgraph BUILD["5 · BUILD · in parallel, one owner per file"]
        direction LR
        A["<b>Builder · Opus</b><br/>logic · rules · AI<br/>headless test + tuning"]
        B["<b>Builder · Opus</b><br/>rendering · HUD · input<br/>screens"]
        S["<b>Chore · Sonnet</b><br/>README · package<br/>run config"]
    end

    subgraph CHECK["VERIFY · three layers"]
        direction TB
        I["<b>6 · Integrate</b> · director<br/>read reports · reconcile seams<br/>run the tests"]
        V["<b>7a · Verifier · Sonnet</b><br/>did not write the code<br/>runs every acceptance check"]
        L["<b>7b · Director's own look</b><br/>uses the product · judges quality"]
        I --> V
        I --> L
    end

    ST[("<b>.jstack/STATE.md</b><br/>phase · owners · decisions<br/>check ledger · next steps")]
    O(["<b>8 · Report</b><br/>every check: PASS · FAIL · NOT RUN<br/>who did what · what is weak"])

    U --> R
    C --> A & B & S
    A -- "report" --> I
    B -- "report" --> I
    S -- "report" --> I
    V -- "FAIL + evidence:<br/>back to the owning builder" --> BUILD
    V --> O
    L --> O
    C -.-> ST
    I -.-> ST
    O -.-> ST
    ST -. "/jstack continue · improve" .-> P

    classDef user fill:#1f2937,stroke:#111827,color:#f9fafb
    classDef director fill:#6d28d9,stroke:#4c1d95,color:#ffffff
    classDef playbook fill:#ede9fe,stroke:#6d28d9,color:#2e1065
    classDef contract fill:#b45309,stroke:#78350f,color:#ffffff
    classDef opus fill:#1d4ed8,stroke:#1e3a8a,color:#ffffff
    classDef sonnet fill:#047857,stroke:#064e3b,color:#ffffff
    classDef state fill:#fef3c7,stroke:#b45309,color:#451a03

    class U,O user
    class R,P,D,I,L director
    class G,M playbook
    class C contract
    class A,B opus
    class S,V sonnet
    class ST state
```

Purple is the director thinking and checking, amber is the contract and the state
every agent and every later session reads, blue is Opus building, green is Sonnet
verifying and doing chores.

## The ideas

1. **Contract first.** Before any agent starts, the director writes one file:
   who owns each file, the interfaces as code, and numbered acceptance checks.
   Parallel agents never see each other; the contract is what makes their halves fit.
2. **Done is decided up front.** Acceptance checks are written before the build and
   each one ends the run as PASS, FAIL or NOT RUN, with who checked it and how.
3. **Three layers of verification.** The builder's own test, an independent
   verifier that did not write the code, and the director using the product.
4. **State lives in the project.** `.jstack/STATE.md` holds the phase, decisions,
   check ledger and next steps, so a new session or a different tool can continue.
   `.jstack/VERIFY.md` is a proven recipe for launching and driving the product.
5. **Spend on thinking, save on typing.** The strongest model writes the contract
   once; cheaper models execute it. Override any role in `.jstack/models.md`.

How this compares with pstack, honestly: [docs/vs-pstack.md](docs/vs-pstack.md).

## Layout

```
.claude-plugin/plugin.json        Claude Code plugin manifest
.claude-plugin/marketplace.json   lets this repo be added as a marketplace
.cursor-plugin/plugin.json        Cursor plugin manifest
skills/jstack/SKILL.md            the /jstack command: loads rules, routes
skills/jstack/playbooks/          mvp · game-mvp · iterate · setup · resume
skills/jstack/templates/          contract · brief · state · verify · report
agents/builder.md                 Opus builder        (jstack:builder)
agents/verifier.md                Sonnet verifier     (jstack:verifier)
agents/chore.md                   Sonnet chore agent  (jstack:chore)
rules/model-roles.mdc             who does what, and how to override it
rules/orchestration.mdc           contract, briefs, state, verification, report
docs/vs-pstack.md                 comparison with pstack
```

## Install in Claude Code

```bash
claude plugin marketplace add chizureal/jstack
claude plugin install jstack@jstack-marketplace
```

Add `--scope project` to the install to record it in the project's
`.claude/settings.json`. A local clone works too: give its absolute path instead of
`chizureal/jstack`. To try it without installing:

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

1. Add `skills/jstack/playbooks/<name>.md`: defaults, the split, the acceptance
   checks that domain always needs, how to verify.
2. Add a row to the routing table in `skills/jstack/SKILL.md`.

Planned: `ios-app.md`, to bootstrap an iOS project from scratch.
