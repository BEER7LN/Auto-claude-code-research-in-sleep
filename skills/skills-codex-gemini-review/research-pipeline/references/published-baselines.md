# Required comparison with leading published methods

This requirement applies to empirical method comparisons in ARIS. Standalone engineering tuning, infrastructure checks and exploratory pilots may run without a completed literature comparison. An empirical research workflow requires completed comparisons with the strongest relevant published methods before its comparative evaluation can be marked complete or submission-ready.

## Select the strongest relevant papers

- Search the public literature through a recorded search date. Verify methods, evaluation tables and implementation links using primary papers and author artifacts. Record publication status and identify preprints separately.
- Identify the method families directly relevant to the research question and claims. For each relevant family, select the strongest directly comparable published method supported by evidence. Record the paper, task, evaluation unit, input assumptions, language or ecosystem, benchmark, metric and the table or section supporting its selection.
- A recent date, prestigious venue, citation count, repository popularity or available code alone does not establish that a method is strongest. If different papers lead on different claim-relevant metrics or benchmarks, retain the relevant leaders and explain the trade-offs.
- Freeze the required comparator set before final testing. Explain exclusions and stronger successors. A cap on baseline families or an experiment budget cannot silently remove a required relevant leader.
- Self-designed heuristics, default configurations and ablations remain useful diagnostic controls. They cannot replace the required published methods. A generic clone matcher cannot be relabeled as a published system whose abstraction, slicing, graph matching or history analysis it omits.

## Reproduce the actual methods

- Prefer author code, released checkpoints and official evaluation tools. Pin the paper version, repository commit or artifact version, dependencies, configuration and random seeds when applicable.
- Run the published methods and the proposed method on the same comparison task, frozen data split and evaluation protocol. Save commands, logs, per-example predictions or equivalent raw outputs and recomputed metrics. Verified official predictions may be reevaluated on the exact matching split, with that provenance stated.
- Verify the baseline implementation against an author example or original benchmark before transferring it to the study. Record the reproduced result, the published target and any material discrepancy. Investigate discrepancies before treating the run as a faithful baseline.
- If author code is unavailable, seek released artifacts and a maintained reproduction, or implement the published algorithm faithfully and validate it against available author examples or benchmarks. Label independent reproductions and adaptations explicitly. Replacing a method's essential algorithm with a convenient heuristic does not satisfy the requirement.
- Language ports or task adaptations qualify only when the essential method is preserved, changes are documented and reproduction validation is adequate. Otherwise record an unresolved comparison gap. Preserve the original ecosystem as a comparison setting when feasible within the authorized study.
- Use consistent labels, metrics and output units. Document differences in input information, candidate retrieval, pretraining and compute. Give baselines their recommended settings and a fair development-only tuning budget. Freeze selection before final testing and report every required method, including methods that beat the proposal.
- Numbers copied from papers with different datasets, splits or evaluation protocols are literature context. They cannot serve as a reproduced comparison or justify a numerical improvement claim.

## Keep inspectable evidence

Reuse existing experiment records where practical. Otherwise maintain BASELINE_REGISTRY.md and BASELINE_REPRODUCTION.md beside the experiment plan or at the project root. Link each baseline to its run IDs and raw outputs.

The registry must record these fields for each required method.

| Field | Required evidence |
| --- | --- |
| Identity | Paper title, authors, year, venue or preprint status, DOI or primary URL |
| Selection | Relevant family, reason it is a leader, supporting table or section, search date and exclusions |
| Comparability | Task, inputs, language, dataset, split, output unit, metrics and adaptation scope |
| Implementation | Author code or reproduction source, pinned version and preservation of essential mechanisms |
| Validation | Original example or benchmark, reproduced result and explained discrepancies |
| Execution | Command, environment, configuration, seeds, run ID, logs, predictions and metrics |
| Status | Selected, reproducing, reproduced, failed or unavailable, with the next recovery action |

Failed runs and unavailable code remain in the registry. Try permitted recovery paths and report the concrete obstacle. Continue independent useful work within scope. Do not silently drop the strongest paper, change the research task or substitute a weaker self-designed comparator to clear the requirement.

## Apply the completion decision

Record baseline_comparison as pass or pending.

- Set pass only when the strongest required published methods for every relevant family have been identified, faithfully reproduced or validly reevaluated, and fairly compared with inspectable evidence.
- Set pending when a required comparison is missing, unvalidated or incompatible. List the specific missing method, obstacle and next action. Diagnostic-only runs and citations alone leave the status pending.
- A reviewer score, acceptance wording, successful compilation or exhausted iteration budget cannot turn pending into pass. Budget expiry may end a phase with the missing comparisons clearly recorded. It cannot certify a completed comparative evaluation or submission readiness.
- A claim of superiority additionally requires that the observed results support it on the declared metrics and scope. Completing the required comparisons does not require beating every method. Report negative results and trade-offs honestly.
- If no directly comparable public method can be found, document the search and the closest methods, investigate a faithful common-task comparison and keep the requirement pending until the gap is resolved or the user explicitly changes the study requirement.

Include the registry, reproduction evidence and baseline_comparison status in every experimental review. Reviewers must assess them before evaluating comparative claims or submission readiness.
