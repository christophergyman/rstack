---
name: rstack-eval
description: Evaluate rstack when asked to compare model choices, delegation strategies or skill changes against a baseline. Use recorded runs or a controlled replay. Follow local test conventions for product checks.
license: MIT
---

# rstack | Evaluation

Answer one question about how the team works. Name the decision the result
will inform. Prefer comparable recorded runs when available.

## Plan the comparison

Follow [experiment design](references/experiment-design.md). Define the
baseline, one change, success threshold, budget and stopping rule before
running anything. For a historical task, the evaluator can consult
[replay scenarios](references/replay-scenarios.md) privately.

Use [model routing](../rstack/references/model-routing.md) within the approved
budget. Follow [blind evaluation](references/blind-evaluation.md) for replays
and subjective grading of recorded runs.
Use disposable environments and synthetic data. Do not reopen tickets,
publish results, send messages or change production.

## Measure the whole run

- **Quality**. Record acceptance checks, missed defects and false alarms.
  Failed mandatory checks cannot be offset by lower cost or faster completion.
- **Time**. Measure elapsed time to verified completion. Include retries and
  integration. Report human review minutes separately.
- **Usage**. Include the lead, workers and failed attempts. Keep provider units
  separate. Report unknown subscription usage as unknown. Label estimates.
  Never infer subscription usage from API prices.
- **Coordination**. Count duplicate work, blocked tasks, escalations and rework.

Verify the intended skill was used. Apply deterministic checks first.
For subjective OpenAI and Claude comparisons, use independent blind judges
from both providers when available within budget. Use one fresh judge for a
single-provider comparison. Repeat uncertain trials only within the agreed
budget.

## Recommend a decision

Report **Keep**, **Change** or **Inconclusive** against the original threshold.
Show both results, sample size, variation, evidence, limitations and the
next useful check. Distinguish one observation from a repeatable improvement.
If no change passed, cost per accepted change is undefined.

For subjective grading, report each judge's provider, decision and evidence.
Record missing judges or order checks, and explain how evidence resolves any
material disagreement. Return **Inconclusive** if the remaining uncertainty
could change the recommendation.

Recommend the smallest justified adjustment. Leave shared defaults unchanged
unless the human asks to change them.
