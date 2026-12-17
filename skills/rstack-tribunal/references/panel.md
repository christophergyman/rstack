# Assign the review

Give each reviewer the target revision, scope, exclusions, intended behaviour,
acceptance criteria and required proof. Withhold the builder's conclusions.
Confirm that the target includes relevant uncommitted edits before testing.

- **High-risk work** includes changes that could expose private data, bypass
  permissions, corrupt state or cause irreversible effects. Include any work
  the project classifies as high risk. Dispatch one fresh Claude
  reviewer and one fresh OpenAI Codex reviewer, each independent of the author
  and the other reviewer. Give each the entire diff at the same revision,
  including every layer of a stack and relevant uncommitted edits. Each reviews
  the full scope and reports independently before chair adjudication.
- **Routine work** uses targeted reviews. Assign each risk once. A reviewer
  can cover related risks within budget.

If a required provider is unavailable within the user's authorisation, budget
or runtime constraints, complete available checks and report the missing
review. Extra reviewers from one provider cannot fill the other provider's seat.

If the change affects approvals, publishing or messaging, include the
[approval and communication checks](approval-and-communication.md).
Select the relevant checks below and add any project-specific requirements.

| Change | What to verify |
| --- | --- |
| Identity or access | Check permissions at the point of access, isolation between users and attempts to bypass checks. |
| State changes | Trace valid and invalid transitions, concurrent writes, retries and data integrity. |
| Notifications | Check recipient eligibility, duplicate delivery and isolation from live channels. |
| UI | Check user mistakes, empty and error states, accessibility and supported devices. |
| Data or rollout | Check fresh installs, upgrades, compatibility across layers, recovery and rollback. |

Trace actual data flows across trust boundaries. Compare them with the
project's threat model when available. Map each acceptance criterion to
evidence. Follow local testing rules and check that tests isolate shared
state, including indirect writes through interfaces or background jobs.

For a routine stack, review shared code once across the panel. Check each
layer's changes and assign one owner to interactions across the stack,
including migration and rollback. For a high-risk stack, both reviewers check
those interactions. Give the simplicity reviewer the full diff.

The chair must be independent of the author and reviewers. Send the chair the
reports and original evidence after the individual reviews. Return gaps to the
lead. Do not start a second panel from a review brief.
