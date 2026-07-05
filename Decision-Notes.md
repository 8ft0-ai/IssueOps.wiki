# Decision Notes

Decision notes record why the project took a particular direction.

They are not the canonical workflow. They explain the reasoning behind the workflow.

## Decision note format

```markdown
## Decision: <Name>

Status:
Date:
Context:
Decision:
Consequences:
Related pages:
```

## Decision: Manual before automated

Status: Accepted

Date: Stage 1 baseline

Context:

The project could have started with GitHub Actions, agent triggers, labels as workflow state, or automatic PR creation. That would have made the system look more complete but would also have hardened assumptions before the manual loop was proven.

Decision:

Start with a manual execution-contract workflow. Define the language, templates, evidence model, and review model before adding automation.

Consequences:

- Stage 1 is honest about its maturity.
- The repository does not overclaim automation.
- Future automation can support a documented process instead of inventing one.
- Manual discipline remains important until lightweight checks exist.

Related pages:

- [IssueOps Project Report 01](IssueOps-Project-Report-01.md)
- [Stages](Stages.md)

## Decision: Issue as execution contract

Status: Accepted

Date: Stage 1 baseline

Context:

Agentic coding needs more precision than a vague ticket or planning note. A human engineer can infer missing context from meetings, team memory, and informal discussion. An agent should not be asked to infer that intent.

Decision:

Treat the issue as the execution contract. It must define the problem, expected outcome, scope, non-goals, acceptance criteria, expected validation evidence, change risk, and agent instructions.

Consequences:

- Agents have clearer boundaries.
- Reviewers can judge PRs against a concrete contract.
- Weak issues should be clarified before implementation starts.
- The issue becomes part of the evidence chain.

Related pages:

- [Publication Context: Jira, Humans, and AI Agents](Publication-Context-Jira-Humans-and-AI-Agents.md)
- [Agentic IssueOps](Agentic-IssueOps.md)

## Decision: Pull request as evidence pack

Status: Accepted

Date: Stage 1 baseline

Context:

For AI coding agents, the useful deliverable is not a status update. It is a branch, a diff, validation evidence, and a reviewable pull request.

Decision:

Treat the pull request as the evidence pack. It should explain what changed, what was deliberately excluded, how acceptance criteria were satisfied, what validation was performed, and what uncertainty remains.

Consequences:

- Human review stays grounded in code and evidence.
- PRs become easier to approve or reject against the issue contract.
- The review question becomes: did this fulfil the contract and stay inside it?

Related pages:

- [IssueOps Project Report 01](IssueOps-Project-Report-01.md)

## Decision: Wiki as memory, MkDocs as canonical docs

Status: Accepted

Date: July 5, 2026

Context:

The project now needs both polished public documentation and a place to preserve thinking, reports, research, and article context. Mixing those surfaces would make the docs either too speculative or the wiki too authoritative.

Decision:

Use MkDocs / GitHub Pages for canonical public documentation. Use the GitHub wiki for project memory, publication context, decision notes, research notes, and broader background.

Consequences:

- Readers get a stable public documentation site.
- The wiki can stay exploratory.
- Research and future product ideas do not look like current commitments.
- The wiki should link back to canonical docs for current workflow guidance.

Related pages:

- [Home](Home.md)
- [Stages](Stages.md)
- [Research Notes](Research-Notes.md)

## Decision: Safe tool-operation check as its own control

Status: Accepted

Date: Stage 1.3

Context:

During Stage 1, an intended branch creation step accidentally invoked issue creation. The issue contract was not the failure point. The failure happened at the tool-operation layer.

Decision:

Add a safe tool-operation protocol. Before mutating repository state, the agent should identify the phase, intended operation, selected tool, target, expected side effect, and forbidden side effects.

Consequences:

- Repository mutation becomes an explicit control point.
- Wrong-tool risks are documented.
- If an unintended mutation happens, the workflow now has a circuit breaker.

Related pages:

- [IssueOps Project Report 01](IssueOps-Project-Report-01.md)

## Decision: Jira remains planning system, not agent execution substrate

Status: Working thesis

Date: Publication context, July 2026

Context:

Jira is good at human planning and organisational coordination. It is less precise as a direct execution substrate for AI coding agents, because the agent must translate planning intent into repository-local implementation work.

Decision:

Use the article framing as the project narrative:

```text
Jira for human planning.
GitHub Issues for agent execution.
Pull requests for proof.
```

Consequences:

- The project does not argue that Jira should disappear.
- The project focuses on the handoff from planning to execution.
- Future product work can explore how to make that handoff cleaner.

Related pages:

- [Publication Context: Jira, Humans, and AI Agents](Publication-Context-Jira-Humans-and-AI-Agents.md)
- [Research Notes](Research-Notes.md)
