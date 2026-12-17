---
name: rstack-tribunal
description: Run an independent, evidence-led review when the user requests Tribunal or rstack assigns a high-risk change for review. Review a diff, PR or stack for defects, missing proof and removable code. Return a verdict without editing or publishing.
license: MIT
---

# rstack | Tribunal

Give the human one independent verdict on a change. The author may coordinate
dispatch but cannot chair the review or certify their own work.

## Establish readiness

Identify the intended behaviour, acceptance criteria, base, exact revision
and uncommitted changes. Check required test results before sending briefs.
If required tests failed or are missing, report **Not ready** and route
the gap to QA. Never count a skipped check as a pass.

## Conduct the review

1. Classify the change using the [panel guide](references/panel.md).
   For high-risk work, dispatch independent Claude and OpenAI Codex reviewers
   in parallel. Each reviews the entire diff before the chair adjudicates.
   For routine work, assign targeted reviews. Use
   [model routing](../rstack/references/model-routing.md) within the user's budget.
2. Give the simplicity reviewer the bundled [Ponytail skill](../ponytail/SKILL.md).
   If the reviewer cannot read sibling files, include Ponytail in the brief.
   Apply its criteria in read-only mode. Report the smallest complete change
   and the checks it must pass. Keep suggestions separate from defects.
   If Ponytail is unavailable, use the [fallback](references/simplicity.md).
3. Send the original evidence and reviewer reports to an independent chair.
   Follow the [verification rules](references/verification.md) to reproduce
   defects, classify risks and combine duplicate causes.
4. Escalate High or Critical findings immediately. State what is known,
   what remains uncertain and the impact on users.

## Return the verdict

- **Not ready** if required proof is missing, a material risk remains
  unresolved or a blocker is confirmed. This takes precedence over other states.
- **Review incomplete** if a required full-diff reviewer or independent chair
  is unavailable or cannot finish. Identify the missing reviewer, unconfirmed
  findings and outstanding checks. The orchestrator may deliver the work or
  open an authorised PR with this status clearly visible. Never claim clearance.
- **Ready with follow-ups** or **Ready for human review** only after all
  required reviews finish, the independent chair verifies the findings and no
  blocking issues remain.

Name the revision, verified defects, identified risks, simplifications,
coverage gaps and smallest next action. A clean review is valid.

Report only. Do not edit the change, publish comments, approve or merge.
For authorised fixes, the builder updates the change and QA verifies it.
Use a fresh review to recheck affected findings and interactions on the
new revision.
