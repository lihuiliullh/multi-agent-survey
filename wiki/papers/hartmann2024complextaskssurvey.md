# A Survey on Complex Tasks for Goal-Directed Interactive Agents

**Authors:** Mareike Hartmann, Alexander Koller
**Venue / Year:** arXiv preprint, 2024
**Links:** [arXiv:2409.18538](https://arxiv.org/abs/2409.18538) · [Local PDF](../../papers/hartmann2024complextaskssurvey.pdf)
**Category:** [[../categories/Category-Evaluation-and-Benchmarks]]
**Tags:** #survey #task-taxonomy #environments #single-agent

## Summary
Not a survey of agent *architectures* (there are several of those already, e.g. [[wang2023autonomousagentssurvey]]) but of the *tasks and environments* used to evaluate goal-directed interactive agents — compiling and structuring the fast-growing, hard-to-track landscape of benchmarks (visual/text worlds, PDDL planning, digital-assistant tool/API/GUI tasks) along dimensions relevant to understanding what each task actually stresses in an agent.

## Method / Architecture
- Organizes tasks by environment modality (physical simulation, text world, PDDL planning, digital assistance) and by structural properties: observability, reward structure, evaluation metric, action-space type (navigation, GUI, code/API).
- Explicitly scopes to single-autonomous-agent tasks, with multi-agent collaboration tasks noted as an extension outside the main scope.
- Companion website tracks new tasks via community pull requests, acknowledging the landscape moves faster than any static survey.

## Key Findings
- The task landscape is large and fragmented enough that comparing results across papers using different task suites requires understanding structural task properties (observability, action space, reward shape), not just task names.

## Relation to Other Papers
- Complements [[liu2023agentbench]] and the multi-agent benchmarks ([[zhu2025multiagentbench]], [[wang2024battleagentbench]]) by providing the broader taxonomy those specific benchmarks sit inside.
- Explicitly flags multi-agent collaboration tasks as underexplored relative to single-agent ones — directly consistent with the "fragmented evaluation" and "topology under-tested" gaps elsewhere in this wiki.

## Notes
Best used as a reference map when deciding which existing benchmark (if any) actually tests the property you care about, rather than as a source of new empirical results itself.
