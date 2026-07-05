# Research Notes

Research notes collect interesting material that may guide the product later.

They are deliberately exploratory. A research note can describe an idea, reference, tool, failure mode, governance pattern, or product question without making it current project doctrine.

## Boundary

Canonical docs say:

```text
This is what the project recommends today.
```

Research notes say:

```text
This may influence what the project becomes later.
```

Use research notes for useful thinking that is not ready for the MkDocs / GitHub Pages site.

## Suggested note format

```markdown
# Research Note: <Topic>

## Why this matters

## Source / reference

## Key takeaways

## Relevance to IssueOps

## Possible product implications

## Open questions

## Status

Exploratory / Promising / Adopt later / Rejected
```

## Initial research topics

These are candidate notes, not commitments.

### Jira vs GitHub Issues for AI agents

Explore where planning artefacts end and execution contracts begin.

Questions:

- What context should stay in Jira?
- What context should be rewritten into GitHub Issues?
- What gets lost in translation?
- What can be automated safely?

### Linear vs GitHub Issues

Compare Linear as a planning and execution surface for small teams using AI coding agents.

Questions:

- Is Linear closer to execution than Jira?
- Does it still require a translation layer?
- How does it handle repository proximity?

### Repo-local markdown task files

Evaluate the appeal and cost of tracking agent work in repository markdown files.

Questions:

- When is version-controlled task state useful?
- When does it become another mini-system?
- How does it compare with GitHub Issues and PRs?

### Issue comments as audit trail

Study how comments, labels, state changes, and linked PRs create a durable timeline.

Questions:

- What should be posted back to an issue?
- What belongs only in the PR?
- What evidence is useful for review or audit?

### Labels as state machine

Explore whether labels should remain manual markers or become enforced workflow state.

Questions:

- Which labels are advisory?
- Which labels should eventually trigger automation?
- What invalid transitions should be blocked?

### Controlled Codex execution

Research when and how Codex could be triggered from an issue.

Questions:

- What permissions should the agent have?
- What branch and PR limits are required?
- What status should the agent report?
- How should cancellation work?

### MCP and connector risks

Capture risks from connecting agents to planning systems, repositories, and operational tools.

Questions:

- Where can intent be misread?
- Which tools can mutate repository state?
- What checks prevent wrong-tool operations?

### Governance and approval patterns

Collect patterns from IssueOps, change management, access requests, and release approvals.

Questions:

- What governance patterns translate to agentic coding?
- Which are too heavyweight for code review?
- What evidence should be retained?

### Human review as contract verification

Explore the reviewer role when agents create the implementation.

Questions:

- How does review change when the agent wrote the code?
- What does the reviewer need to verify?
- How should uncertainty be recorded?

### Failure modes

Track recurring risks:

- vague tickets;
- broad scope;
- missing validation;
- unreviewable PRs;
- over-automation;
- wrong tool mutation;
- hidden assumptions;
- stale project context.

## Status labels for research notes

Use these statuses at the end of individual notes:

| Status | Meaning |
| --- | --- |
| Exploratory | Interesting, but not yet evaluated. |
| Promising | Likely relevant to future product direction. |
| Adopt later | Accepted direction, but not current scope. |
| Rejected | Considered and deliberately not pursued. |
