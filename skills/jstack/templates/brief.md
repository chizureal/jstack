<!-- Fill in and send as the subagent's prompt. Delete lines that do not apply. -->
Goal: <one line: what this agent delivers and why it matters to the product>.

Project: <absolute path>. Read <contract file> there first; it is the full design
and the build contract.

You own: <files>. Other agents are writing <their files> at the same time against
the same contract. Do not create or edit their files. Contracted names, signatures
and shapes are fixed; you may add, never rename or remove.

Done means:
1. <a check the agent can run itself>
2. <…>

Do not: start servers or browsers, install dependencies, commit or push<, …>.
<!-- For a verifier, replace the three paragraphs above with: the run command, the
address or usage of the running product, the tools to drive it with, and "run
every acceptance check in the contract; edit no project files". -->

Report back briefly: what you built by file; every deviation from or addition to
the contract by exact name; what you ran and the numbers; known weaknesses and
anything unverified.
