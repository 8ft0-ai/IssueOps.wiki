# Publication Context: Jira, Humans, and AI Agents

This page connects the article thesis to the IssueOps project.

It is not the canonical workflow documentation. It is publication context: why this project exists, what problem it is trying to make concrete, and how the repository can support a broader article series about humans, planning systems, and AI coding agents.

## Article thesis

The core argument is:

```text
Jira for human planning.
GitHub Issues for agent execution.
Pull requests for proof.
```

Jira remains useful for human coordination. It helps teams manage roadmaps, dependencies, ownership, priorities, delivery governance, and portfolio visibility.

That is not the same as giving an AI coding agent a precise implementation task.

An agent needs a small, scoped, verifiable execution slice. It should know which repository matters, what change is expected, what is out of scope, which files are likely relevant, what tests should run, and what the pull request must prove.

## How this repository responds

This repository turns the article argument into a practical operating model.

The current baseline says:

```text
Issue = execution contract
Branch = implementation workspace
Pull request = evidence pack
Human review = contract verification
```

The issue is not a vague ticket. It is the contract that bounds agent behaviour.

The pull request is not merely a diff. It is the evidence pack that lets a human reviewer decide whether the contract was fulfilled and whether the work stayed inside its boundaries.

## Planning vs execution

Planning artefacts and execution artefacts answer different questions.

| Question | Better surface |
| --- | --- |
| Why does this matter? | Jira or portfolio planning |
| Who cares about the outcome? | Jira or product planning |
| Where does this fit in the roadmap? | Jira |
| Which repository should change? | GitHub Issue |
| What exactly should change? | GitHub Issue |
| What is out of scope? | GitHub Issue |
| What validates the work? | GitHub Issue and PR |
| What proof exists? | Pull request |

The agent should not be asked to interpret the organisation. It should be asked to change the code within a precise boundary.

## Why GitHub Issues

GitHub Issues are useful for agent execution because they sit beside the implementation system:

- repository;
- branches;
- pull requests;
- tests;
- actions;
- review history;
- commit history.

That proximity reduces translation loss. The agent does not need to cross from a planning system into a development system and infer missing context along the way.

The point is not that GitHub Issues are a better planning tool than Jira. The point is that they are a better execution contract for repository-local agent work.

## Why the PR is proof

For agentic coding, the useful output is not a status update.

The useful output is:

- a branch;
- a diff;
- validation evidence;
- a pull request;
- a clear explanation of what changed;
- a clear statement of what was not changed;
- a human review decision.

That makes the pull request the centre of gravity for execution. The issue defines the contract. The PR proves what happened.

## Product implications

This suggests a product direction:

- planning systems can remain human-centred;
- agent execution should use smaller implementation contracts;
- the handoff from planning to execution should be deliberate;
- the agent should operate in the repository context;
- the review surface should be the pull request;
- governance should focus on evidence and boundaries, not just activity.

Future product work should make this handoff easier without pretending that one artefact can serve every audience equally well.

## Open questions for the article series

- What is the right boundary between planning intent and implementation contract?
- Should the handoff from Jira to GitHub Issues be manual, semi-automated, or fully automated?
- How much context should be copied from Jira, and how much should be rewritten for execution?
- What makes an issue too broad for an agent?
- What validation evidence should be required before human review?
- When should labels become workflow state rather than advisory markers?
- What controls are needed before an agent can be triggered from an issue?
- How should organisations audit agentic coding work without slowing it to a halt?

## Relationship to canonical docs

The canonical docs should explain what to do today.

This page explains why the project is shaped this way and what questions may guide future articles and product decisions.
