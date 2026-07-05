# Governance Appendix

This appendix collects broader IssueOps governance material.

It is relevant background, but it is not the current Stage 1 operating model for this repository.

## Boundary

The current repository is narrow:

```text
agentic coding
execution contracts
pull request evidence
human contract verification
manual process first
```

The governance material is broader:

```text
access requests
release approvals
policy exceptions
infrastructure changes
state-machine labels
approval workflows
automation triggers
audit records
```

Both are related, but they should not be collapsed too early.

## Existing governance pages

- [IssueOps for Governance: A Practical Reference](IssueOps-for-Governance:-A-Practical-Reference.md)
- [Generic IssueOps - Governance Template](Generic-IssueOps---Governance-Template.md)
- [IssueOps](IssueOps.md)

## How to use this material

Use these pages as research and pattern references.

They can help answer questions such as:

- How do issue timelines support auditability?
- When should labels become workflow state?
- What approval patterns matter for controlled operations?
- What permissions should automation have?
- What evidence should be retained?
- How should exceptions expire?

Do not treat the governance pages as implemented capability in this repository.

## Current caveats

Stage 1 does not include:

- automatic Codex execution;
- GitHub Actions orchestration;
- label-triggered automation;
- required status checks;
- branch protection changes;
- auto-merge;
- production-grade approval workflows;
- access request automation;
- policy exception automation.

Some governance pages describe patterns that may be useful later, but those patterns remain future-stage possibilities until they are explicitly implemented through issue contracts and pull requests.

## Future relevance

The governance material may become more important when the project reaches later maturity stages:

- Stage 3 lightweight automated checks;
- Stage 4 controlled agent-triggered implementation;
- Stage 5 stronger governance.

At that point, the project can decide which governance patterns should become canonical documentation and which should remain background research.
