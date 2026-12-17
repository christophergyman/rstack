# Design a fair comparison

Record the baseline and proposed variant. Fix the task, starting revision,
inputs, tool access, environment, start and finish events, and grading criteria.
Record model, effort, service tier and worker count. Vary only the factor
under study. For a package of changes, attribute results to the package.

Define required checks, unacceptable failures, exclusion rules, budget and
the minimum improvement needed to change the default. Include an unrelated
task when a new skill might activate too broadly.

If subjective grading could decide the outcome, budget for the judges and
order checks in [blind evaluation](blind-evaluation.md). Record the available
judge providers and the fallback before the trials.

Pair trials on the same cases. Use fresh contexts and separate environments.
If randomness could change the decision, plan at least two independent trials
per case and variant when affordable. Report the spread. Do not run extra
trials just to obtain a preferred result.

Count all assigned attempts, including failures, retries and dropouts.
Report any excluded trials and reasons separately. If missing data, unmatched
conditions or variation could reverse the conclusion, return Inconclusive.
