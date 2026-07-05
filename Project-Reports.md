# Project Reports

Project reports capture historical state, implementation progress, decisions, incidents, and release readiness.

They are project memory. They may include stale assumptions from the time they were written, so each report should either preserve its historical context or include a current-status note when facts have changed.

## Reports

- [IssueOps Project Report 01](IssueOps-Project-Report-01.md) - Stage 1 manual execution-contract baseline.

## Report conventions

Future reports should include:

- reporting period or date;
- repository state;
- completed work;
- important decisions;
- incidents or process learnings;
- current caveats;
- recommended next steps;
- relationship to canonical docs or wiki research.

Sequential or indexed report names should use leading-zero padding so they sort predictably:

```text
Project-Report-01-Stage-1-Baseline.md
Project-Report-02-Docs-Site-Launch.md
Project-Report-03-Agent-Ready-Repository.md
```

Use two digits by default. Move to three digits only if the sequence is likely to exceed 99 entries.

## Current baseline

The Stage 1 baseline is tagged as:

```text
v0.1.0
57080cca5dfd5e8704bfecec023dea239ad7f42a
```

The baseline is documentation and process only. It is not an automation release.
