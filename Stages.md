I would treat the merge as the end of the **foundation** and the beginning of **dogfooding**.

The next mistake would be to rush into a GitHub Action that triggers Codex. We have not yet proven the manual contract loop end-to-end with the new artefacts. The next stage should make the process real, visible and slightly more disciplined, without making it automated too early.

## Recommended next step: Stage 1.1 — Dogfood the contract loop

Before Stage 2, create one small issue using the new model and take it through the full manual flow.

The goal is not to add capability. The goal is to prove the operating model:

```text
Issue = execution contract
Readiness check = contract check
Implementation plan = proposed execution path
Codex = contract-bound implementer
Pull request = evidence pack
Human review = contract verification
Merge = approval decision
```

A good next issue could be:

> Stage 1.1: Dogfood the execution-contract workflow

Scope could include:

* create the documented labels in GitHub;
* use the new issue form or equivalent issue body;
* add a small `docs/examples/` example showing a good execution contract;
* add a small `docs/reviews/` or `docs/examples/contract-verification.md` example;
* update the workflow only if the dogfood run exposes a gap.

This would let others see the first real use of the model after the foundation merge.

## Why not automate yet?

Because automation will harden whatever assumptions we currently have. If the issue form, labels, PR template or review language are still slightly wrong, automation will make those flaws more expensive to change.

At this point, the highest-value learning is:

* Does the issue form produce useful contracts?
* Does the readiness step add value or feel ceremonial?
* Does Codex have enough context to implement without guessing?
* Does the PR template create a useful evidence pack?
* Does the contract verification section help the reviewer make a better decision?

Once we have one or two examples, we will know which parts are worth automating.

## The next few iterations I would suggest

### Stage 1.1 — Dogfood and tighten

Use the process manually on a small repository change.

Likely work:

* create the documented labels;
* add one or two example contracts;
* add one example PR evidence pack;
* refine wording if any part feels unclear.

This is about learning from the first real run.

### Stage 1.2 — Add lightweight validation

Still manual-first, but add simple repository checks if useful.

Possible scope:

* Markdown formatting check;
* YAML validation for issue forms;
* link check for internal docs;
* possibly a small script-free GitHub checklist in the PR template.

I would keep this modest. The validation should support the evidence pack, not become the main story.

### Stage 2 — Agent-ready repository

This is where we make the repo easier for Codex to work in.

Possible scope:

* strengthen `AGENTS.md`;
* add a `docs/codex-operating-model.md`;
* define how Codex should produce a plan;
* define how Codex should report assumptions;
* define what “stop and ask” means when a contract is unclear;
* add examples of good and bad contracts.

This is still not automatic execution. It makes the repository agent-ready.

### Stage 3 — Semi-automated gates

Only after the manual model works, add small gates.

Examples:

* require PRs to link an issue;
* check that issue forms include required sections;
* validate YAML and Markdown;
* warn if PR body is missing evidence-pack sections;
* check that labels follow the documented taxonomy.

This would be the first meaningful automation, but it should enforce hygiene, not run Codex.

### Stage 4 — Codex-triggered implementation

Only then would I introduce a label or command such as:

```text
/plan
/codex plan
/codex implement
```

or a label like:

```text
contract/ready
```

At that point, the agent trigger has a mature contract to work from.

## My recommendation

The next issue should be small and process-focused:

> **Stage 1.1: Dogfood the execution-contract workflow**

Acceptance criteria should be something like:

* documented labels exist or are explicitly confirmed as manual-only;
* at least one example execution contract is added;
* at least one example contract-verification review is added;
* the docs are updated only where the dogfood run reveals ambiguity;
* no automation is introduced.

That gives the repository a visible second step and avoids making Stage 2 theoretical.
