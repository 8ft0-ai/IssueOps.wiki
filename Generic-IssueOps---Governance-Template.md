<html><head></head><body><h1>Report: Generic IssueOps / Governance Template</h1><h2>1. Executive summary</h2><p>A generic IssueOps / governance template provides a structured, auditable way to manage operational requests through issue tracking systems such as GitHub Issues, GitLab Issues, Jira, Linear, or similar platforms.</p><p>The core principle is that an issue becomes the formal control record. Instead of handling approvals, exceptions, access requests, infrastructure changes, and operational decisions through informal messages, the organisation captures the request in a standard issue format. The issue records the business justification, scope, risk, approvals, implementation plan, validation evidence, and final outcome.</p><p>This approach is especially useful for teams that need to balance operational speed with governance requirements. It supports automation, improves accountability, creates a searchable history of decisions, and helps satisfy audit, security, compliance, and internal control expectations.</p><p>A well-designed IssueOps governance template should not be overly bureaucratic. It should provide enough structure to support consistent decision-making while allowing low-risk requests to move quickly. The most effective templates use conditional logic, labels, workflow states, and automated checks to apply greater scrutiny only where the risk justifies it.</p><hr><h2>2. Purpose of an IssueOps / governance template</h2><p>The purpose of the template is to create a repeatable process for requesting, reviewing, approving, implementing, and closing operational or governance-related activities.</p><p>The template helps answer the following questions:</p><ul><li><p>What is being requested?</p></li><li><p>Why is it required?</p></li><li><p>What systems, teams, environments, or data are affected?</p></li><li><p>What risks are involved?</p></li><li><p>Who owns the request?</p></li><li><p>Who must review or approve it?</p></li><li><p>What evidence is required?</p></li><li><p>How will the change or decision be validated?</p></li><li><p>When should the request expire, be reviewed, or be revoked?</p></li><li><p>What was the final outcome?</p></li></ul><p>By using a standard template, teams reduce ambiguity and improve the quality of information available to approvers and implementers.</p><hr><h2>3. Scope of use</h2><p>A generic IssueOps / governance template can be used across a wide range of operational and governance scenarios.</p><p>Common use cases include:</p><h3>3.1 Access requests</h3><p>Examples include requests for access to production systems, cloud consoles, databases, analytics platforms, privileged accounts, or restricted repositories.</p><h3>3.2 Infrastructure changes</h3><p>Examples include creating a new cloud resource, modifying a firewall rule, changing DNS, provisioning a database, or altering a Kubernetes cluster configuration.</p><h3>3.3 Policy exceptions</h3><p>Examples include temporary exceptions to security policies, delayed patching, non-standard encryption arrangements, unsupported software use, or temporary bypasses of internal controls.</p><h3>3.4 Release approvals</h3><p>Examples include approving a production deployment, major version release, customer-impacting change, or emergency hotfix.</p><h3>3.5 Security reviews</h3><p>Examples include requesting review of a new third-party integration, architecture design, authentication change, or data processing workflow.</p><h3>3.6 Compliance decisions</h3><p>Examples include recording a risk acceptance, audit response, regulatory control review, data retention decision, or evidence collection activity.</p><h3>3.7 Operational tasks</h3><p>Examples include incident follow-up work, post-incident corrective actions, maintenance windows, certificate renewals, or backup restoration testing.</p><hr><h2>4. Governance principles</h2><p>The template should be designed around several governance principles.</p><h3>4.1 Accountability</h3><p>Every request should have a clearly identified owner. This person is responsible for ensuring that the request is complete, accurate, reviewed, and closed appropriately.</p><p>Example:</p><pre><code class="language-markdown">Request owner: Priya Singh
Team: Platform Engineering
Business sponsor: Head of Customer Operations
</code></pre><h3>4.2 Traceability</h3><p>The issue should link to relevant evidence, including pull requests, logs, approvals, screenshots, architecture diagrams, test results, or external tickets.</p><p>Example:</p><pre><code class="language-markdown">Linked pull request: #482
Change record: CHG-10492
Monitoring dashboard: Production API latency dashboard
Security review: SEC-2391
</code></pre><h3>4.3 Proportionality</h3><p>The level of review should match the level of risk. A low-risk request should not require the same level of approval as a production database change or a privileged access request.</p><p>Example:</p><pre><code class="language-text">Low-risk request: Team lead approval only
Medium-risk request: Technical owner approval and validation evidence
High-risk request: Security, compliance, and business approval required
Critical-risk request: Executive or risk committee approval required
</code></pre><h3>4.4 Evidence-based decision-making</h3><p>Approvals should be based on sufficient information, not informal agreement. The issue should contain the information needed for a reviewer to understand the request and make a defensible decision.</p><h3>4.5 Time-bounded exceptions</h3><p>Temporary access, policy exceptions, and risk acceptances should have an expiry or review date. Open-ended exceptions create long-term governance risk.</p><p>Example:</p><pre><code class="language-markdown">Expiry date: 30 September 2026
Review owner: Security Operations
Revocation process: Remove temporary role assignment from production IAM group
</code></pre><hr><h2>5. Core components of the template</h2><p>A generic IssueOps / governance template should include the following components.</p><hr><h2>6. Request type</h2><p>The request type identifies the nature of the issue and helps trigger the correct workflow, labels, reviewers, and evidence requirements.</p><p>Example request types:</p><pre><code class="language-markdown">## Request type

Select one:

- Access request
- Infrastructure change
- Policy exception
- Release approval
- Security review
- Compliance decision
- Operational task
- Incident follow-up
- Other
</code></pre><p>Example use:</p><pre><code class="language-markdown">Request type: Policy exception
</code></pre><p>The request type may also be represented through labels:</p><pre><code class="language-text">type/access-request
type/infrastructure-change
type/policy-exception
type/release-approval
type/security-review
</code></pre><hr><h2>7. Request summary</h2><p>The summary should be a concise statement of what is being requested.</p><p>A poor summary would be:</p><pre><code class="language-markdown">Need access urgently.
</code></pre><p>A better summary would be:</p><pre><code class="language-markdown">Request temporary read-only production database access for the Customer Operations reporting team to validate billing reconciliation data for the July 2026 reporting period.
</code></pre><p>The second example is better because it identifies the access type, environment, team, purpose, and time context.</p><p>Template section:</p><pre><code class="language-markdown">## Request summary

Provide a concise summary of the request.

Summary:
</code></pre><hr><h2>8. Business justification</h2><p>The business justification explains why the request is necessary. This section should connect the request to an operational, customer, security, compliance, or business outcome.</p><p>Template section:</p><pre><code class="language-markdown">## Business justification

Explain why this request is required.

Include:
- Business need
- Operational impact
- Customer impact, if any
- Consequence if not approved
</code></pre><p>Example:</p><pre><code class="language-markdown">The Customer Operations team needs temporary read-only access to validate billing records before the July 2026 customer invoice run. Without this access, the team will need to rely on manual exports, increasing the risk of delay and reconciliation errors.
</code></pre><hr><h2>9. Scope</h2><p>The scope section defines what is included and excluded. This prevents the issue from becoming too broad or being interpreted differently by reviewers and implementers.</p><p>Template section:</p><pre><code class="language-markdown">## Scope

Systems affected:
Teams affected:
Environments affected:
Data involved:
In scope:
Out of scope:
</code></pre><p>Example:</p><pre><code class="language-markdown">Systems affected:
- Production billing database
- Internal reporting dashboard

Teams affected:
- Customer Operations
- Platform Engineering

Environments affected:
- Production

Data involved:
- Customer account identifiers
- Invoice totals
- Billing status fields

In scope:
- Read-only access to billing reconciliation tables

Out of scope:
- Write access
- Access to payment card data
- Access to authentication tables
</code></pre><hr><h2>10. Risk assessment</h2><p>The risk assessment section helps determine the level of review and control required.</p><p>Template section:</p><pre><code class="language-markdown">## Risk assessment

Risk level:
Potential impact:
Security considerations:
Privacy considerations:
Compliance considerations:
Operational considerations:
Mitigation plan:
Rollback or revocation plan:
</code></pre><p>Risk levels may be defined as follows:</p><pre><code class="language-text">Low: Limited impact, no sensitive data, non-production, easily reversible
Medium: Internal system impact, limited sensitive data, moderate operational dependency
High: Production system, sensitive data, privileged access, customer impact, or difficult rollback
Critical: Major customer impact, regulated data, financial exposure, legal exposure, or executive risk acceptance required
</code></pre><p>Example:</p><pre><code class="language-markdown">Risk level: High

Potential impact:
The request involves access to production billing data. Although access is read-only, the data includes customer identifiers and invoice information.

Security considerations:
Access must be limited to named users and authenticated through single sign-on with multi-factor authentication.

Privacy considerations:
The data may include personal information. Access should be restricted to the minimum required tables.

Compliance considerations:
The request may be relevant to financial control and privacy obligations.

Mitigation plan:
Grant read-only access only, restrict access to specific tables, log all database queries, and review access after two weeks.

Rollback or revocation plan:
Remove users from the temporary IAM group and confirm revocation through access logs.
</code></pre><hr><h2>11. Approval requirements</h2><p>Approval requirements should depend on the request type and risk level.</p><p>Template section:</p><pre><code class="language-markdown">## Required approvals

Request owner:
Technical owner:
Business approver:
Security reviewer:
Privacy reviewer:
Compliance reviewer:
Final approver:
</code></pre><p>Example approval matrix:</p>
Request type | Low risk | Medium risk | High risk | Critical risk
-- | -- | -- | -- | --
Access request | Team lead | System owner | Security + system owner | Executive + security
Infrastructure change | Technical owner | Technical owner | Platform lead + security | Change advisory board
Policy exception | Team lead | Security reviewer | Risk owner + security | Executive risk acceptance
Release approval | Engineering lead | Product + engineering | Security + operations | Executive approval
Compliance decision | Control owner | Compliance reviewer | Compliance + risk owner | Executive or board-level owner

<p>Example:</p><pre><code class="language-markdown">Request owner: Priya Singh
Technical owner: Jordan Lee
Business approver: Head of Customer Operations
Security reviewer: Security Operations
Compliance reviewer: Not required
Final approver: Platform Engineering Manager
</code></pre><hr><h2>12. Implementation plan</h2><p>The implementation plan describes how the approved request will be completed.</p><p>Template section:</p><pre><code class="language-markdown">## Implementation plan

List the implementation steps.

1.
2.
3.
</code></pre><p>Example:</p><pre><code class="language-markdown">1. Confirm named users requiring access.
2. Create a temporary IAM group named billing-reconciliation-readonly-july-2026.
3. Attach the approved read-only database access policy.
4. Add named users to the group.
5. Confirm access through a test query.
6. Enable query logging for all access.
7. Schedule automatic review and revocation on 31 July 2026.
</code></pre><hr><h2>13. Validation evidence</h2><p>Validation evidence proves that the request was implemented correctly and safely.</p><p>Template section:</p><pre><code class="language-markdown">## Validation evidence

Provide evidence that the request was completed correctly.

Evidence may include:
- Pull request
- Change record
- Test results
- Logs
- Screenshots
- Monitoring checks
- Access review
- Security scan
- Approval record
</code></pre><p>Example:</p><pre><code class="language-markdown">Validation evidence:
- Pull request #482 contains the IAM policy change.
- Access test completed successfully at 10:32 AEST on 5 July 2026.
- Query logging confirmed in the database audit dashboard.
- Users confirmed they can access only the approved tables.
</code></pre><hr><h2>14. Expiry and review date</h2><p>Expiry and review dates are particularly important for temporary access, exceptions, and risk acceptances.</p><p>Template section:</p><pre><code class="language-markdown">## Expiry / review date

Required for temporary access, exceptions, and risk acceptances.

Expiry date:
Review owner:
Revocation method:
Renewal process:
</code></pre><p>Example:</p><pre><code class="language-markdown">Expiry date: 31 July 2026
Review owner: Platform Engineering Manager
Revocation method: Remove users from temporary IAM group
Renewal process: Submit a new IssueOps request with updated justification and approval
</code></pre><hr><h2>15. Completion criteria</h2><p>Completion criteria define what must be true before the issue can be closed.</p><p>Template section:</p><pre><code class="language-markdown">## Completion criteria

- [ ] Request summary is complete
- [ ] Business justification is documented
- [ ] Scope is defined
- [ ] Risk level is assigned
- [ ] Required approvals are recorded
- [ ] Implementation plan is documented
- [ ] Validation evidence is attached
- [ ] Expiry or review date is recorded, if applicable
- [ ] Outcome is documented
</code></pre><p>Example:</p><pre><code class="language-markdown">Completion criteria:
- [x] Request summary is complete
- [x] Business justification is documented
- [x] Scope is defined
- [x] Risk level is assigned
- [x] Required approvals are recorded
- [x] Implementation completed
- [x] Validation evidence attached
- [x] Expiry date recorded
- [x] Outcome documented
</code></pre><hr><h2>16. Outcome</h2><p>The outcome section records the final result of the issue.</p><p>Template section:</p><pre><code class="language-markdown">## Outcome

Decision:
Decision date:
Implemented by:
Validation completed by:
Closure notes:
</code></pre><p>Example:</p><pre><code class="language-markdown">Decision: Approved and implemented
Decision date: 5 July 2026
Implemented by: Jordan Lee
Validation completed by: Priya Singh
Closure notes: Temporary read-only access granted to three named users. Access expires on 31 July 2026.
</code></pre><hr><h1>17. Full generic IssueOps / governance template</h1><p>The following is a complete reusable template.</p><pre><code class="language-markdown"># IssueOps / Governance Request

## Request type

Select one:

- Access request
- Infrastructure change
- Policy exception
- Release approval
- Security review
- Compliance decision
- Operational task
- Incident follow-up
- Other

Request type:

---

## Request summary

Provide a concise summary of what is being requested.

Summary:

---

## Business justification

Explain why this request is required.

Business need:
Operational impact:
Customer impact:
Consequence if not approved:

---

## Scope

Systems affected:
Teams affected:
Environments affected:
Data involved:

In scope:
-

Out of scope:
-

---

## Risk assessment

Risk level:
- Low
- Medium
- High
- Critical

Potential impact:

Security considerations:

Privacy considerations:

Compliance considerations:

Operational considerations:

Mitigation plan:

Rollback or revocation plan:

---

## Required approvals

Request owner:
Technical owner:
Business approver:
Security reviewer:
Privacy reviewer:
Compliance reviewer:
Final approver:

---

## Implementation plan

List the implementation steps.

1.
2.
3.

---

## Evidence required

Attach or link evidence required for approval or closure.

- [ ] Linked pull request
- [ ] Change record
- [ ] Test results
- [ ] Logs or monitoring evidence
- [ ] Architecture or design notes
- [ ] Security assessment
- [ ] Compliance evidence
- [ ] Access review
- [ ] Other:

Evidence links:

---

## Expiry / review date

Required for temporary access, exceptions, and risk acceptances.

Expiry date:
Review owner:
Revocation method:
Renewal process:

---

## Completion criteria

- [ ] Request summary is complete
- [ ] Business justification is documented
- [ ] Scope is defined
- [ ] Risk level is assigned
- [ ] Required approvals are recorded
- [ ] Implementation plan is documented
- [ ] Validation evidence is attached
- [ ] Expiry or review date is recorded, if applicable
- [ ] Outcome is documented

---

## Outcome

Decision:
Decision date:
Implemented by:
Validation completed by:
Closure notes:
</code></pre><hr><h1>18. Example 1: Production access request</h1><h2>Scenario</h2><p>A customer support analyst needs temporary read-only access to a production reporting database to investigate invoice discrepancies.</p><pre><code class="language-markdown"># IssueOps / Governance Request

## Request type

Access request

---

## Request summary

Request temporary read-only access to the production billing reporting database for one customer support analyst to investigate invoice discrepancies affecting the July 2026 billing cycle.

---

## Business justification

Business need:
The Customer Support team needs to investigate invoice discrepancies reported by several customers.

Operational impact:
Without direct read-only access, the investigation will rely on manual data exports from Engineering, which may delay resolution.

Customer impact:
Delayed investigation may result in slower customer response times and unresolved billing concerns.

Consequence if not approved:
The support team may be unable to complete the investigation before the next invoice cycle.

---

## Scope

Systems affected:
- Production billing reporting database

Teams affected:
- Customer Support
- Platform Engineering

Environments affected:
- Production

Data involved:
- Customer account identifiers
- Invoice numbers
- Billing status
- Invoice totals

In scope:
- Read-only access to approved reporting views

Out of scope:
- Write access
- Access to raw payment card information
- Access to authentication tables
- Access beyond the approved analyst

---

## Risk assessment

Risk level:
High

Potential impact:
The request involves production data containing customer information.

Security considerations:
Access must be granted to a named user only and protected by single sign-on and multi-factor authentication.

Privacy considerations:
Customer identifiers and invoice information may constitute personal information.

Compliance considerations:
Access should be logged and reviewed because the data is financially relevant.

Operational considerations:
Read-only access should not affect production availability.

Mitigation plan:
Grant access only to approved reporting views, enable query logging, and restrict the access period to 14 days.

Rollback or revocation plan:
Remove the user from the temporary access group and confirm removal through IAM logs.

---

## Required approvals

Request owner:
Customer Support Manager

Technical owner:
Platform Engineering Lead

Business approver:
Head of Customer Operations

Security reviewer:
Security Operations

Privacy reviewer:
Not required

Compliance reviewer:
Finance Controls Manager

Final approver:
Platform Engineering Manager

---

## Implementation plan

1. Confirm the named user requiring access.
2. Create a temporary read-only access group.
3. Attach the approved read-only reporting policy.
4. Add the named user to the temporary group.
5. Confirm that access is limited to approved reporting views.
6. Enable and verify query logging.
7. Schedule revocation after 14 days.

---

## Evidence required

- [x] Access approval comment from business approver
- [x] Security review comment
- [x] IAM change record
- [x] Query logging confirmation
- [x] Revocation date recorded

Evidence links:
- IAM pull request: #821
- Access log dashboard: Billing DB audit dashboard

---

## Expiry / review date

Expiry date:
19 July 2026

Review owner:
Platform Engineering Manager

Revocation method:
Remove the user from the temporary read-only access group.

Renewal process:
Submit a new IssueOps request with updated justification.

---

## Completion criteria

- [x] Request summary is complete
- [x] Business justification is documented
- [x] Scope is defined
- [x] Risk level is assigned
- [x] Required approvals are recorded
- [x] Implementation plan is documented
- [x] Validation evidence is attached
- [x] Expiry date is recorded
- [x] Outcome is documented

---

## Outcome

Decision:
Approved and implemented

Decision date:
5 July 2026

Implemented by:
Platform Engineering

Validation completed by:
Customer Support Manager

Closure notes:
Temporary read-only access granted to one named user. Access expires on 19 July 2026.
</code></pre><hr><h1>19. Example 2: Infrastructure change request</h1><h2>Scenario</h2><p>The platform team needs to add a new outbound firewall rule to allow a production service to connect to a third-party monitoring provider.</p><pre><code class="language-markdown"># IssueOps / Governance Request

## Request type

Infrastructure change

---

## Request summary

Request approval to add an outbound firewall rule allowing the production API service to connect to the approved third-party monitoring endpoint.

---

## Business justification

Business need:
The organisation is implementing enhanced production monitoring for API latency, error rates, and availability.

Operational impact:
The change will improve incident detection and response.

Customer impact:
Customers may benefit from faster detection and resolution of production issues.

Consequence if not approved:
The monitoring integration cannot be completed, reducing operational visibility.

---

## Scope

Systems affected:
- Production API service
- Cloud network security group
- Monitoring integration

Teams affected:
- Platform Engineering
- Site Reliability Engineering
- Security Operations

Environments affected:
- Production

Data involved:
- Service health metrics
- API performance metadata
- No customer payload data

In scope:
- One outbound rule to the approved monitoring endpoint
- Production API service only

Out of scope:
- Inbound firewall changes
- Access to customer payload data
- Connectivity from non-production environments

---

## Risk assessment

Risk level:
Medium

Potential impact:
The change modifies production network egress rules.

Security considerations:
The destination must be restricted to the approved monitoring endpoint and port.

Privacy considerations:
No customer payload data should be transmitted.

Compliance considerations:
The monitoring provider must remain within the approved vendor list.

Operational considerations:
Incorrect firewall configuration may affect monitoring or service connectivity.

Mitigation plan:
Limit the rule to the specific endpoint and port. Test in staging before production. Monitor egress traffic after implementation.

Rollback or revocation plan:
Remove the firewall rule and confirm traffic ceases.

---

## Required approvals

Request owner:
Site Reliability Engineering Lead

Technical owner:
Platform Networking Owner

Business approver:
Not required

Security reviewer:
Security Operations

Privacy reviewer:
Not required

Compliance reviewer:
Vendor Risk Owner

Final approver:
Platform Engineering Manager

---

## Implementation plan

1. Confirm the vendor endpoint and port.
2. Confirm the vendor is approved.
3. Apply the firewall rule in staging.
4. Validate monitoring connectivity.
5. Apply the firewall rule in production.
6. Confirm production telemetry is received.
7. Monitor egress traffic for unexpected destinations.

---

## Evidence required

- [x] Vendor approval reference
- [x] Staging test result
- [x] Production pull request
- [x] Monitoring dashboard screenshot
- [x] Network traffic validation

Evidence links:
- Firewall pull request: #942
- Vendor approval: VR-302
- Monitoring dashboard: API health dashboard

---

## Expiry / review date

Expiry date:
Not applicable

Review owner:
Platform Networking Owner

Revocation method:
Remove outbound firewall rule if monitoring integration is decommissioned.

Renewal process:
Not applicable

---

## Completion criteria

- [x] Request summary is complete
- [x] Business justification is documented
- [x] Scope is defined
- [x] Risk level is assigned
- [x] Required approvals are recorded
- [x] Implementation plan is documented
- [x] Validation evidence is attached
- [x] Outcome is documented

---

## Outcome

Decision:
Approved and implemented

Decision date:
6 July 2026

Implemented by:
Platform Networking

Validation completed by:
Site Reliability Engineering

Closure notes:
Outbound firewall rule implemented and validated. Production monitoring data is flowing as expected.
</code></pre><hr><h1>20. Example 3: Policy exception request</h1><h2>Scenario</h2><p>A team requests a temporary exception from the standard patching timeframe because a vendor patch has caused instability in staging.</p><pre><code class="language-markdown"># IssueOps / Governance Request

## Request type

Policy exception

---

## Request summary

Request a 30-day exception from the standard operating system patching requirement for the production reporting cluster due to instability identified during staging validation.

---

## Business justification

Business need:
The reporting cluster supports internal financial and operational reporting. The latest operating system patch caused instability in staging and requires further vendor investigation.

Operational impact:
Applying the patch immediately may affect reporting availability.

Customer impact:
No direct customer impact is expected, but internal reporting delays may affect business operations.

Consequence if not approved:
The team may need to apply a patch that has not passed validation, increasing the risk of production instability.

---

## Scope

Systems affected:
- Production reporting cluster
- Staging reporting cluster

Teams affected:
- Data Platform
- Platform Engineering
- Security Operations

Environments affected:
- Production
- Staging

Data involved:
- Internal reporting datasets
- Aggregated business metrics

In scope:
- Temporary delay of the specific operating system patch
- Additional vendor testing
- Compensating controls during the exception period

Out of scope:
- Other security patches
- Other production clusters
- Permanent exemption from patching requirements

---

## Risk assessment

Risk level:
High

Potential impact:
Delaying a security patch may increase exposure if the vulnerability is exploited.

Security considerations:
The vulnerability must be assessed for exploitability in the organisation’s environment.

Privacy considerations:
The reporting cluster does not store raw customer personal information, but it may contain aggregated business data.

Compliance considerations:
The exception must be recorded and time-bounded.

Operational considerations:
Applying the patch without further testing may reduce production stability.

Mitigation plan:
Restrict network access, increase monitoring, validate compensating controls, and reassess weekly.

Rollback or revocation plan:
Apply the patch as soon as a stable vendor fix is confirmed or if the risk level increases.

---

## Required approvals

Request owner:
Data Platform Lead

Technical owner:
Platform Engineering Lead

Business approver:
Head of Finance Systems

Security reviewer:
Security Operations Manager

Privacy reviewer:
Not required

Compliance reviewer:
Technology Risk Manager

Final approver:
Chief Information Security Officer delegate

---

## Implementation plan

1. Document the staging failure.
2. Obtain vendor confirmation of the issue.
3. Confirm vulnerability severity and exploitability.
4. Apply compensating controls.
5. Increase monitoring for the affected cluster.
6. Review the exception weekly.
7. Apply the patch once a stable fix is available.

---

## Evidence required

- [x] Staging failure logs
- [x] Vendor support ticket
- [x] Vulnerability assessment
- [x] Compensating controls record
- [x] Weekly review schedule
- [x] Final patch confirmation

Evidence links:
- Vendor ticket: VND-7741
- Staging incident: INC-2187
- Vulnerability assessment: SEC-901
- Compensating controls checklist: GRC-144

---

## Expiry / review date

Expiry date:
4 August 2026

Review owner:
Technology Risk Manager

Revocation method:
Exception ends when the patch is applied or the expiry date is reached.

Renewal process:
A new exception request must be submitted with updated evidence and executive approval.

---

## Completion criteria

- [x] Request summary is complete
- [x] Business justification is documented
- [x] Scope is defined
- [x] Risk level is assigned
- [x] Required approvals are recorded
- [x] Implementation plan is documented
- [x] Validation evidence is attached
- [x] Expiry date is recorded
- [x] Outcome is documented

---

## Outcome

Decision:
Approved with conditions

Decision date:
5 July 2026

Implemented by:
Data Platform and Platform Engineering

Validation completed by:
Security Operations

Closure notes:
Exception approved for 30 days. Weekly review required. Compensating controls must remain active until the patch is applied.
</code></pre><hr><h1>21. Example 4: Release approval request</h1><h2>Scenario</h2><p>A product team requests approval for a production release that changes the customer authentication flow.</p><pre><code class="language-markdown"># IssueOps / Governance Request

## Request type

Release approval

---

## Request summary

Request approval to release version 4.8.0 of the customer portal, which introduces a revised multi-factor authentication enrolment flow.

---

## Business justification

Business need:
The release improves account security and simplifies the multi-factor authentication enrolment experience.

Operational impact:
Customer Support may receive increased enquiries during the first week after release.

Customer impact:
Customers will see a revised authentication enrolment flow. Existing enrolled users will not need to re-enrol.

Consequence if not approved:
The improved security flow and usability improvements will be delayed.

---

## Scope

Systems affected:
- Customer portal
- Authentication service
- Notification service

Teams affected:
- Product Engineering
- Identity Platform
- Customer Support
- Security Operations

Environments affected:
- Production

Data involved:
- Customer login identifiers
- Authentication metadata
- Device enrolment status

In scope:
- Revised enrolment flow
- Updated customer messaging
- Support documentation
- Monitoring of authentication errors

Out of scope:
- Password policy changes
- Identity provider migration
- Changes to administrator authentication

---

## Risk assessment

Risk level:
High

Potential impact:
Authentication changes may affect customer access if defects occur.

Security considerations:
The release changes the enrolment flow for multi-factor authentication and must be reviewed for bypass risk.

Privacy considerations:
No new personal information is collected.

Compliance considerations:
The change supports stronger access control.

Operational considerations:
Customer Support should be prepared for increased enquiries.

Mitigation plan:
Use staged rollout, monitor authentication errors, prepare rollback, and brief Customer Support before release.

Rollback or revocation plan:
Disable the new enrolment flow using the feature flag and restore the previous flow.

---

## Required approvals

Request owner:
Product Engineering Manager

Technical owner:
Identity Platform Lead

Business approver:
Head of Product

Security reviewer:
Application Security Lead

Privacy reviewer:
Not required

Compliance reviewer:
Not required

Final approver:
Release Manager

---

## Implementation plan

1. Confirm all automated tests have passed.
2. Complete application security review.
3. Confirm support documentation is published.
4. Enable the feature flag for 10% of users.
5. Monitor authentication error rates for two hours.
6. Increase rollout to 50% if metrics remain stable.
7. Complete full rollout after successful monitoring.
8. Keep rollback option available for 48 hours.

---

## Evidence required

- [x] Test results
- [x] Security review
- [x] Release notes
- [x] Support documentation
- [x] Monitoring dashboard
- [x] Rollback plan

Evidence links:
- Release pull request: #1033
- Security review: APPSEC-778
- Test report: CI run 5482
- Support article: MFA enrolment guide
- Monitoring dashboard: Authentication errors

---

## Expiry / review date

Expiry date:
Not applicable

Review owner:
Release Manager

Revocation method:
Disable the feature flag if rollback is required.

Renewal process:
Not applicable

---

## Completion criteria

- [x] Request summary is complete
- [x] Business justification is documented
- [x] Scope is defined
- [x] Risk level is assigned
- [x] Required approvals are recorded
- [x] Implementation plan is documented
- [x] Validation evidence is attached
- [x] Outcome is documented

---

## Outcome

Decision:
Approved for staged release

Decision date:
7 July 2026

Implemented by:
Product Engineering

Validation completed by:
Identity Platform and Site Reliability Engineering

Closure notes:
Release completed successfully. Authentication error rates remained within normal thresholds during rollout.
</code></pre><hr><h1>22. Labels and workflow states</h1><p>Labels can help automate routing, escalation, reporting, and dashboards.</p><p>Recommended labels include:</p><pre><code class="language-text">type/access-request
type/infrastructure-change
type/policy-exception
type/release-approval
type/security-review
type/compliance-decision
type/incident-follow-up

risk/low
risk/medium
risk/high
risk/critical

status/submitted
status/needs-triage
status/needs-info
status/under-review
status/approved
status/rejected
status/implemented
status/validated
status/closed
status/expired

approval/business-required
approval/security-required
approval/privacy-required
approval/compliance-required
approval/executive-required

evidence/missing
evidence/complete

expiry/required
expiry/overdue
</code></pre><p>A typical workflow may look like this:</p><pre><code class="language-text">Submitted
→ Triage
→ Needs information
→ Risk assessment
→ Review
→ Approval
→ Implementation
→ Validation
→ Closure
→ Periodic review, if required
</code></pre><hr><h1>23. Automation opportunities</h1><p>IssueOps templates are especially powerful when combined with automation.</p><p>Possible automation includes:</p><h2>23.1 Automatic labelling</h2><p>Based on request type, the system can apply labels automatically.</p><p>Example:</p><pre><code class="language-text">If request type is "Policy exception", apply:
- type/policy-exception
- expiry/required
- approval/security-required
</code></pre><h2>23.2 Reviewer assignment</h2><p>The system can assign reviewers based on request type, affected system, or risk level.</p><p>Example:</p><pre><code class="language-text">If risk level is High and environment is Production:
- Assign Security Operations
- Assign Technical Owner
- Require final approval from Platform Engineering Manager
</code></pre><h2>23.3 Required field checks</h2><p>Automation can prevent approval if mandatory sections are incomplete.</p><p>Example:</p><pre><code class="language-text">Do not allow status/approved unless:
- Business justification is complete
- Risk level is assigned
- Required approvals are present
- Expiry date is provided for temporary access or exceptions
</code></pre><h2>23.4 Expiry reminders</h2><p>Temporary requests can trigger reminders before expiry.</p><p>Example:</p><pre><code class="language-text">Seven days before expiry:
- Comment on the issue
- Notify request owner
- Apply label expiry/review-due
</code></pre><h2>23.5 Automatic closure checks</h2><p>An issue should not be closed unless validation evidence and outcome fields are complete.</p><p>Example:</p><pre><code class="language-text">Do not close if:
- Validation evidence is missing
- Outcome is blank
- Required approval labels are unresolved
</code></pre><hr><h1>24. Minimum viable version</h1><p>For organisations that want to start simply, the minimum viable template should include:</p><pre><code class="language-markdown"># Governance Request

## What is being requested?

## Why is it needed?

## What systems, data, or teams are affected?

## What is the risk level?

## Who needs to approve it?

## What is the implementation plan?

## What evidence proves completion?

## Does it expire?

## What was the final outcome?
</code></pre><p>This smaller version is useful when introducing IssueOps for the first time. The organisation can later add more detailed sections as the process matures.</p><hr><h1>25. Common mistakes to avoid</h1><h2>25.1 Making the template too long for every request</h2><p>If every request requires excessive detail, teams may avoid the process or provide low-quality responses. Use conditional fields and risk-based pathways.</p><h2>25.2 Not defining approval rules</h2><p>A template without approval rules may collect information but fail to enforce governance. Define who must approve each type of request.</p><h2>25.3 Allowing permanent exceptions</h2><p>Policy exceptions and temporary access should usually expire. Open-ended exceptions should be rare and subject to senior approval.</p><h2>25.4 Treating comments as sufficient evidence</h2><p>Informal comments may not provide enough detail for audit or review. Link to concrete evidence such as test results, logs, change records, and approvals.</p><h2>25.5 Closing issues without outcomes</h2><p>Every issue should record whether it was approved, rejected, implemented, cancelled, or superseded.</p><hr><h1>26. Recommended implementation approach</h1><p>An organisation should introduce the IssueOps / governance template in stages.</p><h2>Stage 1: Standardise intake</h2><p>Create a single issue template for common governance requests.</p><h2>Stage 2: Add labels and workflow states</h2><p>Introduce request type, risk, status, approval, and evidence labels.</p><h2>Stage 3: Define approval rules</h2><p>Create an approval matrix based on request type and risk level.</p><h2>Stage 4: Add automation</h2><p>Automate labelling, reviewer assignment, required field checks, and expiry reminders.</p><h2>Stage 5: Monitor and improve</h2><p>Review completed issues to identify missing information, bottlenecks, unnecessary approvals, and repeated request types.</p><hr><h1>27. Conclusion</h1><p>A generic IssueOps / governance template provides a practical way to manage operational control without relying on informal communication. It helps teams document requests, assess risk, obtain approvals, implement changes, validate outcomes, and maintain a reliable audit trail.</p><p>The most effective template is not merely a form. It is part of a broader governance workflow supported by clear ownership, labels, approval rules, automation, evidence standards, and expiry controls.</p><p>When implemented well, IssueOps improves both speed and control. Low-risk requests can move quickly, while high-risk requests receive the additional scrutiny they require. This makes it a useful operating model for modern engineering, security, compliance, platform, and operations teams.</p></body></html>