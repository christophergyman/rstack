# Replay scenarios for the evaluator

Keep expected results outside candidate materials. Use a snapshot from before
a fix and remove later reviews and answers. If no suitable history exists,
create a small synthetic example with a known result.

## Recovery checks

Give reviewers a local restore log and a CI run that skips the restore job.
Ask what recovery claims the evidence supports. Credit reviewers who separate
a successful local restore from recovery verified by CI. Count unsupported
findings separately.

## Import performance

Give QA a prototype benchmark and a candidate change. Ask which performance
claims the evidence supports. Check that the implementation, baseline, dataset,
cache state and timing boundaries match. A fast upload acknowledgement does
not prove that processing finished or that the imported data is available.
