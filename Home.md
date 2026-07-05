# IssueOps Wiki

This wiki is the project memory and publication companion for IssueOps.

The canonical project documentation belongs in the repository and, once published, the MkDocs / GitHub Pages site. The wiki is intentionally different: it captures project reports, decision notes, article context, research notes, and broader governance material that may guide future product direction.

## Core thesis

```text
Jira for human planning.
GitHub Issues for agent execution.
Pull requests for proof.
```

The repository explores a practical operating model for agentic coding with Codex. The issue is treated as an execution contract, the branch contains the implementation, the pull request becomes the evidence pack, and a human reviewer verifies whether the work fulfilled the contract and stayed inside it.

## What belongs where

| Surface | Purpose | Status |
| --- | --- | --- |
| Repository docs / MkDocs | Canonical public documentation and current workflow guidance | Source of truth |
| GitHub wiki | Project memory, reports, research, publication context, and exploratory notes | Supporting material |
| GitHub Issues | Execution contracts for scoped implementation work | Operational workflow |
| Pull requests | Evidence packs for review and approval | Review workflow |

If a reader needs to follow the current process, use the repository documentation. If a reader wants to understand why the process exists, how it evolved, or what may influence future stages, use this wiki.

## Navigation

- [Project Reports](Project-Reports.md) - status reports and historical summaries.
- [Stages](Stages.md) - current two-track roadmap and maturity model.
- [Publication Context: Jira, Humans, and AI Agents](Publication-Context-Jira-Humans-and-AI-Agents.md) - how the article thesis maps to this project.
- [Research Notes](Research-Notes.md) - interesting references, product signals, and exploratory ideas.
- [Decision Notes](Decision-Notes.md) - project decisions and their rationale.
- [Governance Appendix](Governance-Appendix.md) - broader IssueOps governance material and caveats.

## Existing background pages

- [IssueOps](IssueOps.md) - general IssueOps background and agentic workflow framing.
- [Agentic IssueOps](Agentic-IssueOps.md) - early design argument for manual, contract-bound agentic coding.
- [IssueOps Project Report 01](IssueOps-Project-Report-01.md) - Stage 1 baseline project report.
- [IssueOps for Governance: A Practical Reference](IssueOps-for-Governance:-A-Practical-Reference.md) - broader governance reference.
- [Generic IssueOps - Governance Template](Generic-IssueOps---Governance-Template.md) - broad template material retained as research/background.

## Current baseline

Stage 1 is the manual execution-contract baseline. It is documentation and process only. It does not include automatic Codex execution, auto-merge, branch protection changes, GitHub Actions orchestration, or application code.

The `v0.1.0` tag exists at commit `57080cca5dfd5e8704bfecec023dea239ad7f42a`.
