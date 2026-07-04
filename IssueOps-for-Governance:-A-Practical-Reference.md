# IssueOps for Governance: A Practical Reference

## 1. What IssueOps Is

IssueOps uses an issue tracker as the interface for a workflow. The issue is the request form, the approval record, the audit trail, and the automation trigger, combined into one artifact. Comments and label changes become the workflow's state transitions, so the visible history of the issue is also the governance record. No separate ticketing system or audit database is required.

This differs from ChatOps, which routes commands through a chat client. ChatOps optimizes for speed and real-time interaction. IssueOps optimizes for traceability: everything lives in a permanent, searchable, linkable record with built-in threading and permissions.

It also differs from a standard approval workflow tool (ServiceNow, Jira Service Management) in that it lives inside the same system engineers already use for code, so there's no context switch and no second source of truth to reconcile.

## 2. Core Components

| Component | Purpose | Typical Implementation |
|---|---|---|
| Structured intake | Force consistent, complete requests | Issue forms (YAML) |
| State representation | Encode workflow status | Labels |
| Access control | Restrict who can approve | CODEOWNERS, team membership checks in automation |
| Automation | React to state changes | GitHub Actions / GitLab CI / webhook listener |
| Audit trail | Record who did what, when | Issue comments + timeline (free, built-in) |
| Escalation | Handle stalled requests | Scheduled workflow checking issue age |

## 3. Structured Intake: Issue Forms

Instead of free-text issues, use a YAML-based issue form so every request has the same shape and required fields.

```yaml
# .github/ISSUE_TEMPLATE/access-request.yml
name: Access Request
description: Request elevated access to a production system
title: "[Access Request]: "
labels: ["governance", "pending-review"]
body:
  - type: dropdown
    id: system
    attributes:
      label: Target system
      options:
        - Production database
        - AWS production account
        - Customer support tooling
        - Feature flag console
    validations:
      required: true

  - type: dropdown
    id: risk-tier
    attributes:
      label: Risk tier
      options: ["Low", "Medium", "High"]
    validations:
      required: true

  - type: textarea
    id: justification
    attributes:
      label: Business justification
      description: Why is this access needed, and for how long?
    validations:
      required: true

  - type: input
    id: duration
    attributes:
      label: Access duration (e.g. "24h", "until 2026-07-10")
    validations:
      required: true

  - type: checkboxes
    id: acknowledgements
    attributes:
      label: Acknowledgements
      options:
        - label: I understand this access will be logged and reviewed
          required: true
```

The `required: true` fields do real work here: a request missing a justification or duration simply can't be submitted, which removes a whole category of back-and-forth that a free-text template invites.

## 4. State Machine via Labels

Labels double as workflow state. A typical progression:

```
pending-review → needs-approval → approved → implemented → closed
                                 ↘ rejected → closed
```

Rules a bot can enforce:
- An issue can only move to `approved` if a comment from a member of the designated approver team contains `/approve`.
- An issue can only move to `needs-approval` after all required form fields are non-empty (issue forms already guarantee this).
- Moving to `implemented` requires the triggering automation to report success.

This means the label list on an issue, at any moment, is a complete summary of where it sits in the process — useful for building a dashboard (a saved search like `label:needs-approval` is effectively a live queue).

## 5. Automation: Approve/Reject Workflow (GitHub Actions Example)

```yaml
# .github/workflows/issueops-approval.yml
name: IssueOps Approval Handler

on:
  issue_comment:
    types: [created]

jobs:
  handle-approval:
    if: contains(github.event.issue.labels.*.name, 'needs-approval')
    runs-on: ubuntu-latest
    steps:
      - name: Check approver membership
        id: check-approver
        uses: actions/github-script@v7
        with:
          script: |
            const { data: membership } = await github.rest.teams.getMembershipForUserInOrg({
              org: context.repo.owner,
              team_slug: 'production-approvers',
              username: context.payload.comment.user.login
            }).catch(() => ({ data: null }));
            core.setOutput('is_approver', membership?.state === 'active');

      - name: Process /approve
        if: steps.check-approver.outputs.is_approver == 'true' && contains(github.event.comment.body, '/approve')
        uses: actions/github-script@v7
        with:
          script: |
            await github.rest.issues.addLabels({
              owner: context.repo.owner,
              repo: context.repo.repo,
              issue_number: context.issue.number,
              labels: ['approved']
            });
            await github.rest.issues.removeLabel({
              owner: context.repo.owner,
              repo: context.repo.repo,
              issue_number: context.issue.number,
              name: 'needs-approval'
            }).catch(() => {});
            await github.rest.issues.createComment({
              owner: context.repo.owner,
              repo: context.repo.repo,
              issue_number: context.issue.number,
              body: `Approved by @${context.payload.comment.user.login} at ${new Date().toISOString()}`
            });

      - name: Reject unauthorized approval attempt
        if: steps.check-approver.outputs.is_approver == 'false' && contains(github.event.comment.body, '/approve')
        uses: actions/github-script@v7
        with:
          script: |
            await github.rest.issues.createComment({
              owner: context.repo.owner,
              repo: context.repo.repo,
              issue_number: context.issue.number,
              body: `@${context.payload.comment.user.login} is not a member of the approver team. This attempt has been logged.`
            });
```

The key governance property here: approval isn't a checkbox anyone can tick. It's gated on org/team membership checked at the moment the comment lands, and every attempt — successful or not — is written to the permanent issue log.

## 6. Triggering the Actual Change

Once `approved` is applied, a second workflow can perform the real action and report back:

```yaml
# .github/workflows/issueops-execute.yml
name: IssueOps Execute Approved Request

on:
  issues:
    types: [labeled]

jobs:
  execute:
    if: github.event.label.name == 'approved'
    runs-on: ubuntu-latest
    steps:
      - name: Grant access
        run: ./scripts/grant-access.sh "${{ github.event.issue.number }}"

      - name: Report result and close loop
        uses: actions/github-script@v7
        with:
          script: |
            await github.rest.issues.addLabels({
              owner: context.repo.owner,
              repo: context.repo.repo,
              issue_number: context.issue.number,
              labels: ['implemented']
            });
            await github.rest.issues.createComment({
              owner: context.repo.owner,
              repo: context.repo.repo,
              issue_number: context.issue.number,
              body: 'Access granted. Auto-revocation scheduled per requested duration.'
            });
```

This is the step that turns IssueOps from "a nice audit log" into actual operations: the label transition is the trigger, not just a status update.

## 7. Escalation for Stalled Requests

A scheduled job catches requests sitting too long in `needs-approval`:

```yaml
# .github/workflows/issueops-escalate.yml
name: Escalate Stale Approvals

on:
  schedule:
    - cron: '0 * * * *'  # hourly

jobs:
  escalate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/github-script@v7
        with:
          script: |
            const stale = await github.rest.search.issuesAndPullRequests({
              q: `repo:${context.repo.owner}/${context.repo.repo} label:needs-approval is:open`
            });
            const now = Date.now();
            for (const issue of stale.data.items) {
              const ageHours = (now - new Date(issue.created_at)) / 3600000;
              if (ageHours > 4) {
                await github.rest.issues.createComment({
                  owner: context.repo.owner,
                  repo: context.repo.repo,
                  issue_number: issue.number,
                  body: '⏰ This request has been pending for over 4 hours. Escalating to @production-approvers.'
                });
              }
            }
```

## 8. Worked Example: End-to-End Flow

1. An engineer opens an issue using the "Access Request" form, selects `High` risk tier, and states a 24-hour justification.
2. The form's `required` fields force completeness; the issue is created with labels `governance`, `pending-review`.
3. A triage workflow reads `risk-tier: High` and relabels to `needs-approval`, adding the `production-approvers` team as watchers.
4. An approver comments `/approve`. The approval workflow checks team membership, confirms it, relabels to `approved`, and logs the approver and timestamp.
5. The execute workflow fires on the `approved` label, runs `grant-access.sh`, relabels to `implemented`, and posts confirmation.
6. A separate scheduled workflow revokes access after 24 hours and comments the revocation back onto the same issue, then closes it.

The result: one URL contains the complete lifecycle of a production access grant — request, justification, approver identity, grant time, and revocation time — without a dedicated IAM ticketing system.

## 9. Common Governance Use Cases

- **Production access requests** — as above; time-boxed, logged, reversible.
- **Deployment/release approval gates** — a required human sign-off step inserted into an otherwise automated CI/CD pipeline, especially relevant where AI-assisted coding has sped up code generation and pushed the review/approval step into the critical path.
- **Policy exceptions** — e.g., "skip this security scan for this PR because X," with an expiry date attached so exceptions don't become permanent by default.
- **Infrastructure changes requiring a second approver** — Terraform plan posted as a comment, second engineer reviews and approves in-thread, apply triggers on approval label.
- **Data access / PII handling requests** — particularly useful where compliance requires demonstrable justification-and-approval pairing.

## 10. Pitfalls and Limits

- **It records decisions; it doesn't improve them.** The justification field can be filled in badly, and an approver can rubber-stamp `/approve` without reading it. IssueOps makes the bottleneck visible — it doesn't remove it. This matters more, not less, as more of the intake and drafting work is automated, since the human decision point becomes the only remaining variable step.
- **Team membership checks need care.** If the approver-team check is misconfigured (e.g., checking org membership instead of team membership), unauthorized approvals can slip through silently.
- **Label sprawl.** Without discipline, governance labels multiply and the "state machine" stops being enforceable by convention alone; a bot that rejects invalid label transitions is worth building early rather than late.
- **Not a substitute for a real identity/access system.** IssueOps is a good front end and audit trail for access changes, but the underlying grant/revoke mechanism still needs to be a real IAM integration — the issue automation should call that system, not reimplement it.
- **GitHub Actions cost and permissions.** Workflows triggered by `issue_comment` run with the permissions of the workflow file, not the commenter, which is exactly what makes the approver-check pattern necessary — but it also means the workflow file itself becomes a security-sensitive artifact requiring its own review controls.

## 11. Comparable Tooling

| Tool | Fit |
|---|---|
| GitHub Actions + issue forms | Best fit if already on GitHub; no extra infra |
| GitLab CI + issue templates | Same pattern, GitLab-native |
| Jira + Jira Automation | Works but heavier; better where Jira is already the system of record |
| Dedicated IssueOps frameworks (e.g., issue-ops action sets, Terraform Cloud VCS-driven runs) | Worth adopting once volume justifies a purpose-built layer rather than hand-rolled workflows |
