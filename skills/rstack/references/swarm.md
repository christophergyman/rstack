# Parallel execution

## Choose the split

- **Coverage**. Divide the outcome into independent questions or changes.
  Record the owner and required evidence for each. Include a check across
  the boundaries where the changes meet.
- **Alternatives**. When competing approaches justify the cost, give workers
  the same facts independently. Decide before dispatch how to select a
  result. Use the first verified success for equivalent solutions, or rank
  all candidates against agreed criteria. Leave product tradeoffs to the human.

## Launch together

When the host permits nested delegation, the orchestrator may explicitly
authorise a workstream lead to dispatch workers. Define the scope, owned
files, permissions and share of the overall budget in the brief. The lead
reports assignments, results and blockers to the orchestrator. Workers
cannot pass on dispatch authority. If nesting is unavailable, the
orchestrator dispatches workers directly.

Follow the [delegation rules](model-routing.md#delegation). Launch independent
tasks as capacity allows. Reassess concurrency as workers finish, dependencies
clear or conflicts emerge. QA can prepare cases while builders implement.

Give independent writers isolated worktrees when authorised. Check that each
has the required starting revision. New worktrees can lack uncommitted edits.
If isolation is unavailable, serialise overlapping writes. Isolate competing
experiments and their data.

## Reconcile results

Check each result against its brief. For measurements, require the revision,
dataset, baseline, method and timing boundaries. Reject mismatched comparisons.

If a worker needs a decision, resolve it within scope or escalate with a
recommendation. Reassign available workers to independent tasks while waiting.
If a worker drops out or omits proof, continue unaffected work. Retry only
when a corrected brief or different approach can resolve the gap within
budget. Stop stalled retries. Report any unverified work and its impact.

For coverage, account for every required task. For alternatives, apply the
declared selection rule and stop unnecessary work. Inspect the winning change
before integrating it. Return one report with evidence, gaps and disagreements.
