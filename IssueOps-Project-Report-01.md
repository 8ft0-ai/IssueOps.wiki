# IssueOps Project Report - 01

## Stage 1 Manual Execution-Contract Baseline

## Executive summary

The IssueOps repository has moved from an initial idea into a coherent Stage 1 operating model for agentic coding with Codex.

The core thesis is now explicit: an agent does not need a vague ticket, it needs an execution contract. The issue defines the problem, scope, non-goals, acceptance criteria and validation evidence. The pull request becomes the evidence pack. Human review verifies whether the contract was fulfilled and whether the work stayed inside its boundaries.

Over the course of the work so far, the repository has gained the following foundations:

* a manual execution-contract workflow;
* agent operating rules for Codex and other coding agents;
* a contract-oriented issue form;
* an evidence-pack pull request template;
* example execution contracts and contract-verification reviews;
* a safe tool-operation protocol;
* lightweight validation guidance;
* Stage 1 release notes;
* the `v0.1.0` Stage 1 baseline tag.

The repository now has its first baseline tag: `v0.1.0`, titled **Stage 1: Manual Execution-Contract IssueOps**. The tag points at merge commit `57080cca5dfd5e8704bfecec023dea239ad7f42a`.

## Current status note

As of July 5, 2026, this report should be read as the Stage 1 baseline project record. Some sections below preserve the release-readiness framing from before the tag was created. The current status is:

```text
v0.1.0 exists
tag target: 57080cca5dfd5e8704bfecec023dea239ad7f42a
baseline: Stage 1 manual execution-contract IssueOps
```

If a separate GitHub Release object is created later, that should be recorded in a follow-up report or release note.

## Repository context

The work has been carried out in:

```text
8ft0-ai/IssueOps
```

The project has been deliberately kept small, manual and documentation-first. That was an important design decision. Rather than jumping directly to automation, GitHub Actions, auto-merge, required checks or branch protection, the repository first establishes the operating language and visible human/agent contract.

This matters because premature automation would freeze assumptions before the process had been tested. The Stage 1 goal was not to automate IssueOps. The goal was to define the manual loop clearly enough that automation can be introduced later with evidence.

## Current operating model

The current Stage 1 loop is:

```text
Issue = execution contract
Readiness check = contract check
Implementation plan = proposed execution path
Tool-operation check = safe actuation gate
Codex = contract-bound implementer
Validation check = evidence hygiene
Pull request = evidence pack
Human review = contract verification
Merge = human approval decision
```

This loop is now reflected in the main workflow documentation and in the README. The README describes Stage 1 as deliberately manual and says it establishes the language, templates, safety checks and review model before adding automation.

The main workflow document also includes the full loop, including the tool-operation check and lightweight validation step.

## Work completed so far

## Stage 1 — Establish agentic execution-contract IssueOps

The first stage created the basic manual IssueOps foundation. The repository started with a broad IssueOps concept, but the work quickly sharpened into a more specific model: the issue is not just a tracking record, it is the execution contract between the human, the agent and the reviewer.

The initial pull request established the core documentation and templates:

* `README.md`
* `docs/issueops.md`
* `AGENTS.md`
* `docs/labels.md`
* `.github/ISSUE_TEMPLATE/agent-execution-contract.yml`
* `.github/pull_request_template.md`

The README introduced the central thesis:

> The Agent Does Not Need a Ticket. It Needs an Execution Contract.

It explained that Codex needs a bounded contract containing the problem, expected outcome, scope, non-goals, acceptance criteria and validation evidence, and that the pull request becomes the evidence pack used by a human reviewer.

The first Stage 1 PR was merged as:

```text
PR #2 — Stage 1: Establish agentic execution-contract IssueOps
```

That PR is part of the closed/merged PR history for the repository.

## Stage 1.1 — Dogfood the execution-contract workflow

After Stage 1, the next question was whether the model could be used in practice. Rather than moving directly to automation, the decision was to dogfood the manual workflow first.

Stage 1.1 added examples under `docs/examples`:

* an example execution contract;
* an example contract-verification review;
* a README explaining how to use the examples.

The purpose was to make the workflow concrete. A contributor should be able to see what a good issue contract looks like and how a reviewer should verify a pull request against that contract.

The contract-verification example reinforced an important point: review is not just “does the diff look reasonable?” It is “did the PR fulfil the contract and stay within its boundaries?”

This was merged as:

```text
PR #9 — Stage 1.1: Dogfood the execution-contract workflow
```

That PR is also present in the merged PR history.

## Tool-operation incident and process learning

During the attempt to implement Stage 1.2, an important failure occurred. The intended operation was branch creation, but issue creation was invoked instead. That produced accidental dummy issues, which were then closed as not planned.

The practical root cause was not the issue contract itself. The issue was clear enough, and the implementation plan was reasonable. The failure happened at the repository actuation layer: the selected tool did not match the intended operation.

This exposed a missing control point in the workflow. The model already covered:

```text
Issue = execution contract
Implementation plan = proposed execution path
PR = evidence pack
Review = contract verification
```

But it did not explicitly cover:

```text
Tool call = repository mutation
```

That became a key Stage 1 learning. Even a clear issue contract can fail if the agent invokes the wrong repository tool.

This led to Stage 1.3 being prioritised before returning to Stage 1.2.

## Stage 1.3 — Safe tool-operation protocol

Stage 1.3 added a safe tool-operation protocol. This became the missing safety layer between implementation planning and repository mutation.

The new document `docs/tool-operations.md` defines the core rule:

> Before any mutating repository operation, verify that the selected tool matches the intended operation.

It introduces a pre-mutation check with:

* phase;
* intended operation;
* selected tool;
* target;
* expected side effect;
* forbidden side effects.

It also defines phase boundaries for:

* issue setup;
* branch setup;
* implementation;
* pull request creation.

Most importantly, it adds a circuit-breaker rule: if an unintended repository mutation occurs, the agent should stop further writes, perform only the minimum remediation needed to make the accidental mutation safe, report what happened and wait for explicit instruction before continuing.

This rule was also added to `AGENTS.md`, which now instructs agents to perform the safe tool-operation check before mutating repository actions and to stop after unintended mutations.

The Stage 1.3 work was merged as:

```text
PR #15 — Stage 1.3: Add safe tool-operation protocol
```

That PR is part of the closed/merged PR history.

## Stage 1.2 — Add lightweight validation

After the safe tool-operation protocol was merged, the project returned to Stage 1.2.

The purpose of Stage 1.2 was to add validation hygiene without turning validation into the main story. The repository needed a modest, repeatable way for contributors and agents to record evidence for documentation and template changes.

The implementation added lightweight validation into the workflow and PR template rather than introducing tooling.

The workflow now includes a validation step:

```text
Validation check = evidence hygiene
```

The workflow document says validation should support the evidence pack and should not become the main workflow. It defines useful manual checks for documentation and template changes, including reading changed files back from the feature branch, reviewing Markdown, reviewing issue-form YAML if changed, checking internal documentation links by inspection, and confirming no automation or application code was added.

The pull request template was also updated with a small validation checklist covering:

* changed files read back from the feature branch;
* Markdown reviewed for clarity and structure;
* issue-form YAML reviewed, if changed;
* internal documentation links checked by inspection;
* confirmation that no automation or application code was added.

This was deliberately manual-first. No GitHub Actions workflow, required status check, branch protection, auto-merge, validation tooling or application code was added.

This work was merged as:

```text
PR #16 — Stage 1.2: Add lightweight validation
```

That PR appears in the merged PR history.

## Stage 1.4 — Prepare Stage 1 baseline release

After Stage 1.2 and Stage 1.3 were complete, the repository had a coherent operating model, but the README still reflected the earlier loop and did not include the safe tool-operation or validation steps.

Stage 1.4 prepared the repository for a baseline release.

It updated `README.md` so the front-door documentation now matches the current Stage 1 workflow. The README now includes:

```text
Issue = execution contract
Readiness check = contract check
Implementation plan = proposed execution path
Tool-operation check = safe actuation gate
Codex = contract-bound implementer
Validation check = evidence hygiene
Pull request = evidence pack
Human review = contract verification
Merge = human approval decision
```

It also links readers to:

* `docs/issueops.md`
* `AGENTS.md`
* `docs/tool-operations.md`
* `docs/examples/README.md`
* `docs/labels.md`

The README now states that the recommended first baseline release is `v0.1.0`: Stage 1 manual execution-contract IssueOps.

Stage 1.4 also added `docs/releases/stage-1.md`, which documents the release title, recommended tag, summary, inclusions, exclusions and release recommendation.

This work was merged as:

```text
PR #18 — Stage 1.4: Prepare Stage 1 baseline release
```

PR #18 is confirmed merged.

## Current release status

The repository has been tagged:

```text
v0.1.0
```

Recommended release title:

```text
Stage 1: Manual Execution-Contract IssueOps
```

The release notes already exist in the repository. They were written as release-prep notes for tagging `v0.1.0` as the first manual execution-contract IssueOps baseline; the tag now exists at the Stage 1.4 merge commit.

The tag now exists locally at the Stage 1.4 merge commit. If a GitHub Release object is also desired, it should be created as a separate explicit release action.

The merge commit from PR #18 is:

```text
57080cca5dfd5e8704bfecec023dea239ad7f42a
```

## What Stage 1 includes

The Stage 1 baseline includes:

* execution-contract issue model;
* manual readiness review before implementation;
* manual implementation plan before file changes;
* safe tool-operation check before repository mutation;
* one branch per issue;
* Codex as the contract-bound implementer;
* lightweight validation evidence for documentation and template changes;
* pull request evidence-pack template;
* contract verification before approval;
* example execution contracts and verification reviews;
* manual label model.

These inclusions are documented in the Stage 1 release notes.

## What Stage 1 excludes

Stage 1 deliberately excludes:

* automatic Codex execution;
* GitHub Actions orchestration;
* required status checks;
* branch protection changes;
* auto-merge;
* application code;
* release automation.

These exclusions are also recorded in the release notes.

This boundary is important. The release is not a claim that the repository has automated IssueOps. It is a claim that the repository now has a manual, inspectable operating baseline for agentic coding.

## Key design decisions

## 1. Manual before automated

The strongest design choice has been to keep Stage 1 manual.

This was not a limitation; it was intentional. The project needed a clear process language before adding automation. By first defining the execution contract, evidence pack, review model, safety check and validation evidence, the repository now has something automation can later support rather than invent.

## 2. Issue as execution contract

The issue is not treated as a generic work item. It is the contract that bounds agent behaviour.

That means the issue must define:

* problem;
* expected outcome;
* scope;
* non-goals;
* acceptance criteria;
* validation evidence;
* change risk;
* instructions for Codex or other agents.

If the issue is unclear, the correct response is not to guess. The correct response is to stop and clarify.

## 3. Pull request as evidence pack

The pull request is not just a diff summary. It is the evidence that the contract was fulfilled.

The PR template asks for:

* what changed;
* what was deliberately excluded;
* how acceptance criteria were satisfied;
* validation evidence;
* assumptions and caveats;
* contract verification;
* final recommendation.

This is the main mechanism by which human review remains meaningful in an agentic workflow.

## 4. Safe tool operation as a separate control

The tool-operation incident showed that planning and implementation are not enough. The repository now treats mutating tool use as its own control point.

The new safety model asks:

```text
What phase are we in?
What operation is intended?
What tool is selected?
What is the target?
What side effect should happen?
What side effects are forbidden?
```

This is one of the most important learnings so far.

## 5. Validation as evidence hygiene

Validation was deliberately framed as evidence hygiene, not as a heavyweight gate.

For Stage 1, the right level of validation is:

* read back changed files;
* review Markdown;
* inspect internal links;
* review YAML if issue forms change;
* confirm no automation or application code was added;
* record anything not checked.

This keeps the process practical without pretending that automation exists.

## Known caveats

There are several caveats worth recording.

First, the repository contains some accidental closed dummy issues from earlier tool-operation failures. They are closed as not planned and should be treated as historical noise. They are also the reason the safe tool-operation protocol exists.

Second, the Stage 1 baseline tag now exists as `v0.1.0`. A separate GitHub Release object may still need to be created explicitly if the project wants a published release page. The earlier connector limitation remains useful process context: we should not misuse branch/ref operations to fake a release tag.

Third, the Stage 1 baseline is documentation and process only. There is no enforcement yet. Labels are documented as manual markers, not created or enforced as automation. GitHub Actions are not present. Branch protection is not configured as part of this stage.

Fourth, `docs/validation.md` was considered during Stage 1.2, but file creation was blocked by the connector safety layer. The validation model was instead embedded directly into `docs/issueops.md` and the PR template. This was acceptable for Stage 1.2 because the issue asked for lightweight validation guidance, not necessarily a dedicated validation document.

## Overall assessment

The repository is in a good state for a first baseline release.

The current system is coherent, bounded and honest about its maturity. It does not overclaim automation. It does not pretend that validation is stronger than it is. It preserves human ownership of merge decisions. It also contains a concrete learning from failure: tool-operation safety is now part of the workflow.

The strongest outcome so far is that the project is no longer a generic IssueOps repository. It has a distinct point of view:

> Agentic coding does not need better tickets. It needs executable contracts, evidence packs and human-owned verification.

That point of view is now reflected across the README, workflow documentation, agent guidance, examples, PR template and release notes.

## Recommended next steps

## Immediate next step

Publish or link the canonical documentation surface.

The next documentation track is:

```text
Stage 2.1: Publish canonical documentation with MkDocs and GitHub Pages
```

That work is tracked by GitHub issue #19. It should make the repository docs / GitHub Pages site the canonical public documentation surface, while this wiki remains project memory, research, publication context and broader background.

If a separate GitHub Release object for `v0.1.0` has not been created, it can still be created later using the contents of `docs/releases/stage-1.md`.

## Next project stage

After the canonical documentation track, the next major repository phase should probably be:

```text
Stage 2: Agent-ready repository model
```

Stage 2 should not jump straight to full automation. It should likely focus on making the repository easier for Codex and other agents to operate safely within the documented process.

Possible Stage 2 scope:

* strengthen issue templates based on Stage 1 usage;
* add a clearer agent task bootstrap flow;
* define how agents should read repository context before implementation;
* add a small documentation index or contributor guide;
* consider whether labels should be created manually in GitHub;
* decide which validation checks are worth automating later;
* define the minimum safe conditions for introducing GitHub Actions.

## What not to do next

Do not immediately add auto-merge or automatic Codex execution.

The next maturity step should be controlled. The manual baseline is now clear, but the repository has only just reached release readiness. The right progression is:

```text
Manual baseline
→ agent-ready structure
→ lightweight automated checks
→ controlled agent execution
→ stronger gates
→ possible auto-merge later
```

## Final recommendation

Treat `v0.1.0` as the completed Stage 1 baseline and proceed with the two documentation tracks.

The repository is ready to use Stage 1 as the manual execution-contract IssueOps baseline. Any release or docs page should clearly state that it is not an automation release. It is the first stable baseline for how agentic coding work should be described, executed, evidenced and reviewed in this repository.

Use this report as the project record. Use the MkDocs / GitHub Pages track for canonical public documentation. Use the wiki for project memory, research notes, publication context and broader governance background.
