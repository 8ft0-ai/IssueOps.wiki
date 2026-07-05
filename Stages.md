# Stages and Tracks

The project now has two active documentation tracks.

Track 1 is the canonical documentation track: a MkDocs / GitHub Pages site built from repository docs. Track 2 is this wiki: project memory, research notes, article context, decision notes, and broader governance background.

The split is intentional. The project needs one stable surface that tells people what to follow today, and one working surface that preserves how the thinking is evolving.

## Track 1: Canonical Docs Site

GitHub issue #19 owns the first MkDocs / GitHub Pages task:

```text
Stage 2.1: Publish canonical documentation with MkDocs and GitHub Pages
```

The docs site should contain the stable, public guidance:

- project thesis;
- current workflow;
- execution-contract issue model;
- pull request evidence-pack model;
- contract verification;
- safe tool-operation protocol;
- label model;
- examples;
- release notes;
- roadmap.

The docs site should be treated as the source of truth for current practice. It should avoid speculative material unless that material is clearly labelled as roadmap or future work.

## Track 2: Wiki Project Memory

The wiki should contain supporting material:

- project reports;
- decision notes;
- article and publication context;
- research notes;
- broader IssueOps governance references;
- product ideas that may guide later stages;
- historical notes about why decisions were made.

The wiki can be more exploratory than the docs site. It can preserve rejected ideas, stale assumptions, product questions, and lessons from incidents. That material is useful, but it should not be mistaken for current operating guidance.

## Completed Baseline

Stage 1 established the manual execution-contract baseline.

The Stage 1 loop is:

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

The `v0.1.0` tag exists at:

```text
57080cca5dfd5e8704bfecec023dea239ad7f42a
```

## Next Maturity Stages

### Stage 2: Agent-ready repository model

Make the repository easier for Codex and other agents to operate in safely.

Possible scope:

- strengthen agent task bootstrap guidance;
- define how agents should read repository context before implementation;
- document how implementation plans should be posted and reviewed;
- clarify what agents should do when a contract is unclear;
- add examples of good and bad execution contracts;
- decide which validation checks are worth automating later.

This stage should still avoid automatic agent execution.

### Stage 3: Lightweight automated checks

Add small checks that enforce hygiene without replacing human judgement.

Possible scope:

- require pull requests to link an issue;
- check that PR bodies include evidence-pack sections;
- validate issue-form YAML and docs navigation;
- warn when validation evidence is missing;
- check label names against the documented taxonomy.

The goal is to support the manual process, not to run Codex automatically.

### Stage 4: Controlled agent-triggered implementation

Introduce tightly controlled triggers only after the manual and documentation models are stable.

Possible trigger forms:

```text
/codex plan
/codex implement
contract/ready
```

Controls needed before this stage:

- permission checks;
- branch-only execution;
- no direct merge;
- clear status reporting;
- explicit human review;
- safe tool-operation boundaries;
- failure and cancellation behaviour.

### Stage 5: Stronger governance

Add higher-confidence controls once the workflow is proven.

Possible scope:

- required status checks;
- CODEOWNERS;
- security scanning;
- change-size warnings;
- stricter evidence requirements;
- release and deployment governance;
- audit-oriented reporting.

## What Not To Do Next

Do not jump directly to automatic Codex execution or auto-merge.

The useful progression is:

```text
manual baseline
-> canonical docs
-> wiki memory and research
-> agent-ready structure
-> lightweight automated checks
-> controlled agent execution
-> stronger governance
```

Automation should support a proven contract model. It should not define the model prematurely.
