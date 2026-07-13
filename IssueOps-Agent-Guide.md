# IssueOps Agent Guide

## Execution Contracts, Evidence Packs and Human-Controlled Delivery

## 1. Purpose

Use this guide when making repository changes through GitHub issues, branches and pull requests.

IssueOps treats the GitHub issue as an **execution contract**, not merely a ticket or work-tracking record. The issue defines the durable intent and boundaries of the change. The implementation plan records the proposed execution path. The feature branch contains the implementation. The pull request becomes the evidence pack used to determine whether the contract was fulfilled.

The operating model is:

```text
Issue = execution contract
Readiness check = contract and dependency gate
Implementation plan = proposed execution path
Safe-operation check = mutation gate
Feature branch = bounded implementation
Validation = evidence of behaviour and quality
Pull request = evidence pack
Review = contract verification
Merge = authorised human acceptance decision
Post-merge verification = evidence that could not exist earlier
```

The repository record is authoritative. Do not depend on private chat history, unstated assumptions or memory to understand the work. The issue, comments, branch, pull request, checks and review records must carry enough information for another person or agent to reconstruct what happened.

---

## 2. Implemented boundary

This flavour of IssueOps is deliberately manual and human-controlled.

It does **not** inherently authorise:

* automatic agent execution from newly created issues;
* automatic lifecycle transitions;
* automatic readiness or approval decisions;
* repository-setting or branch-protection changes;
* automatic merging;
* automatic publication or deployment;
* autonomous product, architecture or governance decisions;
* a prompt generator or modular session framework;
* implementation of speculative future stages.

Any such capability requires its own explicit planning, execution contracts, validation and human review.

An AI agent may inspect, plan, implement and prepare evidence. Human authority remains responsible for approving risk, accepting the result and authorising merge, except where the repository owner has provided a specific and bounded delegation for a defined batch.

---

## 3. Core principles

### 3.1 Work from the issue contract

Before changing anything, identify:

* the exact issue being implemented;
* the problem being solved;
* the expected observable outcome;
* what is permitted to change;
* what is explicitly excluded;
* how success will be tested;
* which dependencies must already be satisfied;
* what authority the issue grants;
* what remains human-controlled.

Do not infer missing product intent, architecture, policy or permissions.

### 3.2 Plan before branching

Do not create a feature branch merely because an issue exists.

The sequence is:

```text
read issue
  -> inspect repository state
  -> assess readiness
  -> check dependencies
  -> identify safe starting point
  -> post implementation plan
  -> create feature branch
```

### 3.3 Make the smallest coherent change

Implement only what is necessary to satisfy the contract.

Do not combine unrelated cleanup, refactoring, tooling, documentation improvements or future-stage work into the same branch.

### 3.4 Evidence is not approval

Tests, builds, generated artefacts and agent analysis provide evidence. They do not independently decide whether the issue was satisfied or whether the residual risk is acceptable.

### 3.5 Do not hide uncertainty

State clearly:

* what was validated;
* what was not validated;
* what remains pending;
* what could only be verified after merge;
* what assumptions remain;
* what limitations affect confidence.

### 3.6 Preserve history honestly

Do not rewrite the original issue or implementation plan to make later discoveries look as though they were known from the beginning.

Record:

* intended work in the issue and original plan;
* actual work in the pull request;
* deviations and discoveries explicitly;
* final delivery separately from original roadmap intent.

---

# Part I — Preparing the Repository

## 4. Minimum repository setup

A repository adopting this model should provide the following control surfaces.

### 4.1 Agent instructions

Create a concise `AGENTS.md`, or equivalent repository instruction file, that tells an AI agent:

* which branch is stable;
* where repository-specific rules live;
* how to validate changes;
* how branches are named;
* what operations require human authority;
* what areas are protected;
* how pull requests should be prepared;
* whether delegated batch delivery is ever allowed.

The file should remain concise. Detailed procedures should live in focused documentation rather than turning `AGENTS.md` into a complete operating manual.

### 4.2 Issue template

The issue template should encourage executable contracts rather than vague requests.

### 4.3 Pull-request template

The PR template should require:

* a linked issue;
* changed scope;
* deliberate exclusions;
* acceptance-criteria evidence;
* validation status;
* assumptions and caveats;
* groundedness review;
* final recommendation.

### 4.4 Validation commands

Repository instructions should identify the canonical commands for relevant change types, such as:

```text
unit tests
integration tests
linting
type checking
build
documentation validation
generated-file freshness
workflow validation
security or policy checks
```

### 4.5 Branch and merge conventions

State:

* stable branch name;
* feature branch naming convention;
* allowed merge methods;
* required checks and reviews;
* whether branches are deleted after merge;
* whether direct commits to the stable branch are ever permitted.

---

## 5. Classify the work before implementation

Not every issue is an execution contract.

### 5.1 Planning issue

Use a planning issue when the repository must first discuss:

* whether work should proceed;
* competing approaches;
* architecture or governance decisions;
* target outcomes;
* authority boundaries;
* sequencing;
* whether a stage or backlog is justified.

A planning issue does not authorise implementation unless its body or later approved decision explicitly says so.

Do not create a branch or implementation PR for a planning-only issue.

### 5.2 Execution-contract issue

Use an execution-contract issue when the work is sufficiently bounded to implement without inventing missing intent.

### 5.3 Stage pack

Use a stage pack only when work:

* spans several dependent execution issues;
* changes autonomy, merge, publication, validation or governance boundaries;
* introduces a cross-cutting operating-model capability;
* requires end-to-end proof before adoption; or
* needs an explicit evidence-based close-out decision.

Ordinary maintenance and bounded changes should use normal execution-contract issues without stage-level ceremony. The implemented planning model deliberately applies stage packs proportionately.

A stage pack normally contains:

```text
approved roadmap intent
  -> parent stage issue
  -> bounded execution issues
  -> implementation PRs
  -> proof evidence
  -> delivery record
  -> Adopt / Adapt / Reject decision
```

---

# Part II — The Execution Contract

## 6. Required issue fields

Every executable issue should contain the following.

### Problem

Describe the current unsatisfactory condition and why change is needed.

Do not state only a preferred implementation.

### Expected outcome

Describe the observable state that should exist after completion.

A reviewer must be able to recognise success.

### Scope

Identify the behaviours, files, systems or documentation areas that may change.

### Non-goals

Name tempting adjacent work that must not be included.

### Acceptance criteria

Provide specific, observable conditions for completion.

### Validation evidence expected

State the checks, observations or artefacts the PR must provide.

### Change risk

Explain the likely consequences of error and the level of scrutiny required.

### Agent instructions

Provide repository-specific constraints, sequencing or safety guidance.

Add conditional fields when required:

* dependencies;
* parent stage or roadmap relationship;
* authority boundary;
* post-merge verification.

These fields form the implemented canonical contract model.

## 7. Execution-contract template

```md
## Problem

Describe the current problem and why it matters.

## Expected outcome

Describe the observable repository or user outcome.

## Scope

- Permitted behaviour, files or areas.
- ...

## Non-goals

- Explicitly excluded adjacent work.
- ...

## Acceptance criteria

- [ ] Observable criterion.
- [ ] Observable criterion.

## Validation evidence expected

- Exact tests, builds, inspections or artefacts expected.
- ...

## Change risk

Low / Medium / High

Explain the consequence of error and required scrutiny.

## Agent instructions

- Repository-specific constraints.
- Required ordering.
- Protected paths or authority boundaries.

## Dependencies

- None, or exact issue/PR/release/setting and required state.

## Relationship to parent or roadmap

- None, or governing initiative and this issue’s bounded contribution.

## Authority boundary

- What the agent may do.
- What remains human-controlled.

## Post-merge verification

- None, or exact check that genuinely cannot occur before merge.
```

## 8. Issue quality gate

An issue is ready for a formal readiness check only when:

* the expected outcome is unambiguous;
* scope and non-goals bound the work;
* acceptance criteria are observable;
* validation matches the risk and change type;
* dependencies can be verified;
* the work is small enough to review safely;
* the agent can proceed without inventing material intent.

The issue is not ready when implementation would require the agent to choose product direction, assume repository policy, make an unapproved architecture decision or hide a requirement inside the PR.

---

# Part III — Readiness and Planning

## 9. Refresh repository state

Before declaring an issue ready:

* fetch the current issue body and comments;
* inspect linked issues and PRs;
* check whether dependencies merged or changed;
* inspect relevant repository files;
* identify the current stable branch state;
* check for an existing branch or PR for the issue;
* confirm that the proposed work has not already been completed or superseded.

Repository state may have changed since the issue was written.

## 10. Post readiness evidence

Readiness is recorded on the issue before branch creation.

Use:

```md
## Planning readiness

- Expected outcome:
- Scope boundaries:
- Acceptance criteria:
- Validation expectations:
- Change risk:
- Decision: Ready to implement / clarification required.
```

Then record dependencies and the safe starting point:

```md
## Dependency check

Required prior work:

- Issue/PR/release:
- Required state:
- Current state:

Safe starting point:

- Base branch or commit:
- Reason this is safe:

Decision:

- Ready to implement
- Ready to implement with explicit pending environment validation
- Blocked pending dependency
- Clarification required
```

Only `Ready to implement`—or the narrowly qualified pending-environment form—permits planning to proceed toward branch creation. A blocked or unclear issue must not produce a feature branch.

## 11. Clarify instead of guessing

When the issue is unclear:

* post the exact ambiguity;
* explain why it affects safe implementation;
* identify the decision needed;
* do not create a branch;
* do not start implementation;
* do not create a speculative design and present it as the requested outcome.

## 12. Post the implementation plan

The plan must be posted after readiness and before branch creation.

Use:

````md
## Implementation plan

Proposed branch:

- `feature/<issue-number>-short-description`

Safe starting commit:

- `<commit SHA>` on `<stable branch>`.

Files or areas expected to change:

- ...

Intended behavioural or content change:

- ...

Compatibility, migration or link treatment:

- ... / Not applicable.

Implementation sequence:

1. ...
2. ...
3. ...

Validation commands:

```text
...
````

Additional validation:

* ...

Post-merge verification:

* ... / None.

Assumptions:

* ... / None.

Caveats:

* ... / None.

Explicit exclusions:

* ...

````

The plan exposes the proposed path; it does not grant authority beyond the issue. Material changes discovered later must be recorded rather than rewriting the original plan.  

---

# Part IV — Branching and Safe Operations

## 13. Create one branch per issue

After readiness and planning are complete, create one issue-scoped branch from the recorded safe starting point.

Preferred format:

```text
feature/<issue-number>-short-description
````

Rules:

* do not commit directly to the stable branch;
* do not mix multiple execution contracts into one branch;
* do not begin dependent work from a stale parallel branch;
* refresh the starting point after a prerequisite merges;
* keep the branch small and reviewable.

## 14. Perform a safe-operation check before every mutation

Before changing a repository object, verify:

```text
Phase: <current lifecycle phase>
Intended operation: <what should happen next>
Selected tool or command: <exact operation>
Target: <exact repository object>
Expected side effect: <one intended mutation>
Forbidden side effects: <what must not change>
```

For routine, low-risk and unambiguous operations, a compact check may be used:

```text
Safe operation: update the issue branch file; no main-branch, issue, PR or settings mutation.
```

The safe-operation check governs the mutation immediately about to occur. The issue controls intent; the implementation plan controls approach.

## 15. High-leverage operations

Use the full operation check for:

* pull-request creation;
* merge;
* workflow changes;
* repository permissions;
* repository settings;
* labels or lifecycle automation;
* production operations;
* release or publication operations;
* ambiguous targets;
* any operation following unexpected tool behaviour.

Never treat a high-leverage mutation as an incidental fix.

## 16. Circuit breaker

When an unintended mutation occurs:

1. stop normal write operations;
2. perform only the minimum remediation required to make the mistake safe;
3. record what happened, its impact and the remediation;
4. require explicit repository-owner direction before resuming normal writes.

Do not conceal the mistake or silently absorb it into the implementation.

---

# Part V — Implementation

## 17. Implement only the contract

During implementation:

* make the smallest coherent change satisfying the acceptance criteria;
* follow existing repository conventions;
* preserve compatibility unless the issue authorises breaking it;
* avoid unnecessary dependencies;
* keep helpers and components focused;
* handle external or user-provided data safely;
* update documentation when changed behaviour makes existing guidance inaccurate.

Do not:

* refactor unrelated code;
* redesign adjacent systems;
* introduce future-stage work;
* add automation not requested by the issue;
* change permissions, branch protection or repository settings incidentally;
* turn review suggestions into unapproved scope;
* mark incomplete work as finished.

## 18. When implementation reveals a problem

### Small implementation adaptation

Record the adaptation in the issue or PR when it changes the implementation path but not the contract.

### Scope expansion

Stop when a discovery requires:

* additional product intent;
* new architecture;
* new authority;
* materially broader files or behaviour;
* a non-goal to be violated;
* a different validation model.

Request clarification or propose a follow-up issue.

### Contradictory contract

Do not choose whichever requirement is easiest. Surface the contradiction.

---

# Part VI — Validation

## 19. Validation must match the change

Select validation based on:

* acceptance criteria;
* risk;
* changed behaviour;
* repository conventions;
* public or operational consequences.

Examples:

### Code change

* unit tests;
* integration tests;
* static analysis;
* type checking;
* build;
* runtime or browser behaviour;
* regression tests.

### Documentation change

* strict documentation build;
* link checking;
* generated-site inspection;
* command and path accuracy;
* documentation-currency review;
* compatibility-path review.

### Workflow change

* syntax and schema validation;
* path-filter analysis;
* permissions review;
* trigger testing;
* representative or temporary PR evidence when GitHub-only behaviour must be observed;
* full checks on the final workflow-changing head.

### Configuration change

* parser validation;
* environment-specific tests;
* compatibility checks;
* safe-failure behaviour.

## 20. Evidence priority

Use the strongest available validation in this order:

1. repository-native validation against the actual final branch or PR head;
2. repository-native validation against an equivalent controlled state;
3. representative fallback for a low-risk change when direct execution is unavailable;
4. explicit pending or not-performed status when no safe substitute exists.

Do not describe weaker evidence as equivalent to stronger evidence.

## 21. Tie evidence to the final state

Record the exact head commit when later changes could make evidence stale.

After material remediation:

* reread changed files;
* inspect the final diff;
* rerun affected validation;
* update the PR evidence;
* do not rely on results from an earlier head.

## 22. Representative fallback

Representative validation is acceptable only when:

* repository-native execution is unavailable;
* the change is low risk;
* the fallback meaningfully exercises the changed behaviour;
* no available validation is failing;
* limitations are explicit.

It is generally insufficient for:

* application behaviour not exercised by the fallback;
* workflow behaviour;
* permissions;
* deployment;
* branch protection;
* repository settings;
* security-sensitive changes.

## 23. Pending validation

Pending validation blocks approval when:

* it is necessary to determine correctness;
* implementation is incomplete;
* available validation is failing;
* the final head has not been validated;
* the PR would otherwise be misleading.

A draft PR may remain open with explicit pending validation when the implementation is complete, available checks are not failing and the remaining limitation is honestly recorded.

## 24. Post-merge verification

Use post-merge verification only when evidence genuinely cannot exist beforehand, such as:

* production-only deployment;
* a Pages publication created by merge;
* a repository setting observable only after the merged workflow runs;
* a live integration unavailable to the branch.

Do not defer tests, builds or inspections that can run before merge.

Use:

```md
## Validation status

Exact final head:

- `<commit SHA>`

Repository-native validation completed:

- ...

Representative fallback validation:

- None / exact fallback and limitation.

Validation not performed or pending:

- None / exact check and reason.

Post-merge verification required:

- None / exact check, owner and failure response.
```

---

# Part VII — Pull Request as Evidence Pack

## 25. Open the PR as a draft

Open a draft PR while:

* implementation is incomplete;
* required validation is pending;
* evidence is incomplete;
* material remediation is underway.

The PR should become ready only when the evidence represents the current final head and no known blocker remains.

## 26. Required PR contents

```md
## Execution contract

Closes #<issue-number>

## Parent or roadmap

- None / governing stage or initiative.

## Evidence pack

### What changed

- ...

### What was deliberately excluded

- ...

### How the acceptance criteria were satisfied

- Criterion:
  - Evidence:

## Validation status

Exact final head:

- `<commit SHA>`

Repository-native validation completed:

- ...

Representative fallback:

- None / ...

Validation not performed or pending:

- None / ...

Post-merge verification:

- None / ...

## Risks, assumptions and caveats

- ...

## Groundedness review

### Did we do what was needed?

- ...

### Did we only do what was asked?

- ...

### Issue alignment

- ...

### Scope control

- ...

### Validation evidence

- ...

### Risks and caveats

- ...

## Final recommendation

- Approve
- Approve after minor fixes
- Do not approve yet

## Merge authorisation

- Human approval required.
- Or exact bounded owner delegation, where applicable.
```

The PR must allow a human to compare the final implementation with the issue without relying on chat history. Repository-observed facts, contributor assertions and human decisions must remain distinct.

---

# Part VIII — Review and Remediation

## 27. Review the contract, not only the diff

The reviewer should separately determine:

1. Is the evidence present, current and trustworthy?
2. Does the implementation satisfy the issue contract?
3. Did the implementation stay inside the contract boundaries?
4. Is the remaining risk explicit and acceptable?

A technically plausible diff is not sufficient without evidence. A complete evidence pack does not rescue an implementation that failed the contract.

## 28. Groundedness review

The pre-approval groundedness review must answer:

### Did we do what was needed?

Check:

* expected outcome;
* acceptance criteria;
* required behaviour;
* compatibility;
* validation.

### Did we only do what was asked?

Check:

* changed files;
* unrelated refactoring;
* speculative improvements;
* non-goals;
* authority and governance changes;
* hidden scope.

Use exactly one recommendation:

* **Approve**
* **Approve after minor fixes**
* **Do not approve yet**

## 29. Merge blockers

Do not recommend approval or merge when:

* implementation is incomplete;
* acceptance criteria are unmet;
* unexplained out-of-scope work exists;
* a non-goal was violated;
* required validation is failing;
* unavailable validation is required to decide correctness;
* evidence is stale relative to the final head;
* material review findings remain unresolved;
* remediation was not revalidated;
* permissions, deployment or public claims remain uncertain;
* an authority boundary is weakened or ambiguous;
* repository policy is unsatisfied;
* merge authority has not been granted.

The implemented recommendation vocabulary and merge blockers are normative.

## 30. Classify feedback before editing

Classify each review item as:

### Required fix

A defect, missed criterion, broken link, inaccurate evidence, unsafe operation or failing validation.

Action: fix before approval or demonstrate that the finding is invalid.

### Optional improvement

Useful but not required by the issue.

Action: implement only when clearly small and inside scope.

### Clarification needed

The request is ambiguous or might change scope.

Action: resolve before editing.

### Out of scope

The request exceeds the execution contract.

Action: defer to a new or expanded issue.

When uncertain, use `Clarification needed` rather than guessing.

## 31. Refresh after remediation

After a material fix:

* read changed files from the branch;
* inspect the current diff;
* rerun affected checks;
* update the evidence pack;
* respond to review findings;
* resolve a thread only when the fix exists and validation is not failing.

---

# Part IX — Approval, Merge and Delegation

## 32. Human approval remains the default

An AI agent may:

* implement;
* validate;
* collect evidence;
* review against the contract;
* recommend approval.

The agent does not independently become the human approver merely because its review recommends `Approve`.

Repository policy, permissions, required reviews and owner authorisation still apply.

## 33. Delegated batch mode

A repository owner may explicitly authorise a bounded batch of low-risk work to proceed without routine manual confirmation for every qualifying PR.

This is not:

* GitHub auto-merge;
* standing merge permission;
* permission to skip review;
* independent human review;
* permission to widen scope.

Appropriate work may include:

* documentation-only changes;
* process guidance;
* small navigation changes;
* wording changes;
* evidence-template changes.

Every issue still requires:

* issue read-back;
* readiness;
* implementation plan;
* one branch;
* scoped implementation;
* changed-file read-back;
* available validation not failing;
* PR evidence pack;
* groundedness review;
* final recommendation of `Approve`.

Stop delegated mode when:

* validation fails;
* application code, workflows, permissions or settings appear unexpectedly;
* correctness is uncertain;
* the issue is unclear;
* required repository mutations are unavailable;
* the recommendation is not `Approve`;
* merge would be misleading.

Delegated batch mode is an implemented bounded owner delegation, not platform auto-merge.

## 34. Merge operation

Before merging, perform the full safe-operation check.

Confirm:

* correct repository;
* correct PR;
* correct final head;
* final recommendation is `Approve`;
* required validation is passing;
* no unresolved blockers remain;
* merge method matches repository policy;
* human authority or explicit delegation exists;
* expected issue-closing behaviour is understood;
* forbidden settings, branches or PRs will not be changed.

---

# Part X — Post-Merge Work

## 35. Verify the merge result

After merge:

* confirm the PR merged;
* confirm the expected commit exists on the stable branch;
* confirm the issue state;
* confirm branch cleanup where appropriate;
* inspect required workflow results;
* perform named post-merge checks;
* record success or failure.

Merge success alone is not proof that deployment, publication or environment-specific behaviour worked.

## 36. Record post-merge evidence

Add evidence to:

* the PR;
* the issue;
* a delivery record;
* another project record named in the contract.

Do not silently leave a pending check unresolved.

## 37. Handle post-merge failure

When post-merge verification fails:

* record the failure;
* assess user and repository impact;
* follow the failure response defined in the PR;
* create a bounded corrective issue when needed;
* do not edit unrelated files or conceal the failed proof.

---

# Part XI — Multi-Issue Initiatives

## 38. Planning and delivery must remain separate

For a stage-level initiative:

### Roadmap record owns intended outcome

It should define:

* problem;
* outcome to prove;
* non-goals;
* authority boundary;
* target state;
* acceptance gates;
* proposed slices;
* risks;
* definition of done.

### Execution issues own bounded delivery

Each issue must remain independently executable and reviewable.

### Delivery record owns actual results

It should explain:

* what shipped;
* what changed from the plan;
* what evidence proved it;
* limitations;
* preserved boundaries;
* final decision.

Do not rewrite the roadmap to make actual delivery appear pre-planned.

## 39. Stage lifecycle

Use:

```text
shaping
  -> approved
  -> delivering
  -> completed
```

Additional state:

```text
superseded
```

Do not create implementation issues before roadmap approval when the initiative changes cross-cutting autonomy or governance boundaries.

## 40. Close-out decision

Use:

### Adopt

The capability or model has sufficient evidence for its intended baseline use.

### Adapt

The core proposition has value, but limitations or design changes must be addressed before broader adoption.

### Reject

The proposition failed, introduced unacceptable risk or did not justify continued investment.

Close-out must record:

* intended versus actual delivery;
* implementation and proof links;
* unresolved limitations;
* compatibility decisions;
* preserved authority boundaries;
* the next decision question;
* no speculative execution work.

---

# Part XII — Documentation Ownership

## 41. Use clear documentation modes

When the repository has substantial contributor or operating documentation, separate:

### Tutorials

Guided learning experiences for a newcomer.

### How-to guides

Procedures for completing specific tasks.

### Reference

Exact fields, formats, statuses, rules, permissions and validation requirements.

### Explanation

Rationale, trade-offs, architecture and conceptual boundaries.

### Planning records

Roadmaps, delivery evidence, historical project records and close-out decisions.

### Root entry files

`README.md` and `AGENTS.md` should remain concise entry surfaces.

Canonical ownership should be:

```text
Reference owns normative facts.
How-to owns task sequence.
Tutorial owns guided learning.
Explanation owns rationale.
Planning owns intent and delivery history.
Examples illustrate but do not define rules.
```

This documentation architecture is implemented in IssueOps, but another repository should adopt it proportionately rather than reorganising documentation merely for symmetry.

---

# Part XIII — Agent Stop Conditions

## 42. Stop before implementation when

* the issue is planning-only;
* the expected outcome is unclear;
* acceptance criteria are not observable;
* dependencies are unresolved;
* the safe starting point is unknown;
* material product or architecture intent is missing;
* implementation would violate a non-goal.

## 43. Stop during implementation when

* required scope becomes materially broader;
* the implementation contradicts the contract;
* safe validation is impossible and correctness depends on it;
* a tool targets the wrong object;
* an unintended mutation occurs;
* repository permissions or settings would need to change without explicit authority.

## 44. Stop before merge when

* final recommendation is not `Approve`;
* validation is failing;
* required validation is unavailable;
* implementation is incomplete;
* evidence is stale;
* review findings remain unresolved;
* merge authority is absent;
* post-merge risk is being used to defer available pre-merge evidence.

## 45. Skip rather than conceal

When working through a delegated backlog, an issue may be skipped when:

* it is unclear;
* a dependency is blocked;
* required tooling is unavailable;
* implementation confidence is insufficient;
* available validation fails;
* the work would exceed the delegated boundary.

Record the reason and continue only where doing so is safe and authorised.

---

# Part XIV — Starting Instructions for an AI Agent

## 46. Standard session instruction

Use the following when asking an AI agent to implement an issue in a repository that has adopted this model:

```text
Work on issue #<number> in the current repository using the repository’s IssueOps process.

Before making any changes:

1. Fetch and read the issue and relevant comments.
2. Inspect repository instructions and relevant current files.
3. Determine whether the issue is a planning issue or an executable implementation contract.
4. Check the expected outcome, scope, non-goals, acceptance criteria, validation expectations, risk and dependencies.
5. Post a readiness and dependency decision.
6. If anything material is unclear or blocked, do not create a branch. Post the required clarification or dependency evidence.
7. If ready, post a detailed implementation plan before creating the branch.
8. Create one branch for the issue from the recorded safe starting point.
9. Perform a safe-operation check before every repository mutation.
10. Implement only the issue contract.
11. Read changed files back and run change-specific validation.
12. Open a draft PR as the evidence pack.
13. Review the final PR against the issue:
    - Did we do what was needed?
    - Did we only do what was asked?
14. Use one final recommendation:
    - Approve
    - Approve after minor fixes
    - Do not approve yet
15. Do not merge without repository-owner approval or explicit bounded delegation.
16. Record any required post-merge verification honestly.

Repository state and written GitHub records are authoritative. Do not rely on private chat history or invent missing intent.
```

---

# Part XV — Repository Adoption Checklist

## 47. Before the first IssueOps change

* [ ] Stable branch is defined.
* [ ] Agent instructions exist.
* [ ] Issue contract template exists.
* [ ] PR evidence template exists.
* [ ] Branch convention is defined.
* [ ] Validation commands are documented.
* [ ] Human approval and merge authority are explicit.
* [ ] Safe-operation and circuit-breaker rules are explicit.
* [ ] Planning-only issues can be distinguished from execution contracts.
* [ ] Post-merge evidence has an owner and recording location.

## 48. For every issue

* [ ] Problem and expected outcome are explicit.
* [ ] Scope and non-goals are explicit.
* [ ] Acceptance criteria are observable.
* [ ] Validation expectations match the change.
* [ ] Dependencies and safe starting point are checked.
* [ ] Readiness is recorded before planning.
* [ ] Implementation plan is posted before branching.
* [ ] One issue-scoped branch is used.
* [ ] Safe-operation checks precede mutations.
* [ ] Implementation remains inside scope.
* [ ] Changed files are read back.
* [ ] Validation represents the final head.
* [ ] PR evidence is complete and current.
* [ ] Review answers both groundedness questions.
* [ ] Final recommendation is evidence-supported.
* [ ] Human authority or bounded delegation exists before merge.
* [ ] Post-merge verification is completed and recorded.

---

# Compact Agent Rule

When uncertain, return to this rule:

> The issue bounds the work, the plan exposes the path, the operation check controls each mutation, the branch contains one contract, the pull request carries current evidence, and a human retains approval and merge authority.
