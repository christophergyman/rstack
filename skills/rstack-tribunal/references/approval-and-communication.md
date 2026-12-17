# Approval and communication checks

Use the applicable policy, acceptance criteria and audit records to establish
what requires approval. Flag missing policy decisions. Use synthetic data and
a test sink or mock delivery service. Never send live messages for verification.

## Approvals and publication

- Trace the exact version reviewed, the approver, their authority and the
  approval time. Check that an expired, revoked or superseded approval
  cannot authorise the action.
- Change the content, audience or another field covered by the approval.
  Verify that the previous approval no longer applies and that a fresh
  approval is required. Check concurrent edits and queued retries too.
- Trace all paths to execution, including direct API calls, imports, scheduled
  jobs and overrides. Verify the system enforces the same approval rules or
  records an explicitly permitted exception on each path.
- Compare the version approved with the version actually published or sent.
  Check that the audit trail identifies both. A status flag alone cannot
  prove that the content matches.

## Communications

Classify the message by purpose, content and audience. Separately check
whether each recipient may receive it on each channel under the applicable
consent and suppression rules. Approval of a template does not establish
recipient eligibility. Consent does not determine message classification.

Test a recipient or preference change between approval and dispatch. Verify
that retries cannot send to an ineligible recipient or duplicate a message.
