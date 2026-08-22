# Agent-as-a-Judge: Evaluate Agents with Agents

**Authors:** Mingchen Zhuge, Changsheng Zhao, Dylan Ashley, Wenyi Wang, Dmitrii Khizbullin, Yunyang Xiong, Zechun Liu, Ernie Chang, Raghuraman Krishnamoorthi, Yuandong Tian, Yangyang Shi, Vikas Chandra, Jürgen Schmidhuber
**Venue / Year:** arXiv preprint, 2024
**Links:** [arXiv:2410.10934](https://arxiv.org/abs/2410.10934) · [Local PDF](../../papers/zhuge2024agentasjudge.pdf)
**Category:** [[../categories/Category-Evaluation-and-Benchmarks]]
**Tags:** #evaluation #judge-agent #process-evaluation #benchmark

## Summary
Argues that evaluating agentic systems by final outcome alone (as most benchmarks do) or by exhaustive manual labor is inadequate, since agentic systems are inherently step-by-step processes. Agent-as-a-Judge extends LLM-as-a-Judge with agentic features so the evaluator itself can give intermediate, process-level feedback across an entire task-solving trajectory, not just a verdict on the final artifact.

## Method / Architecture
- The judge is itself an agentic system, able to inspect intermediate steps/artifacts of the target agent's trajectory, not only its final output.
- Introduces DevAI, a benchmark of 55 realistic automated AI-development tasks with 365 hierarchical, manually annotated user requirements, as a proof-of-concept testbed.

## Key Findings
- Agent-as-a-Judge dramatically outperforms plain LLM-as-a-Judge on DevAI, and reaches reliability comparable to a human evaluation baseline while requiring far less manual labor.

## Relation to Other Papers
- A generalized, benchmark-agnostic evaluator that could in principle be applied on top of any of the environments/tasks catalogued in [[hartmann2024complextaskssurvey]].
- Complements [[ma2025failureattribution]]'s causal approach to failure diagnosis — Agent-as-a-Judge scores/critiques the trajectory, while the failure-attribution paper localizes *which* step/agent caused a specific failure.

## Notes
Relevant to the "fragmented evaluation protocols" gap: process-level judge-based evaluation is a plausible path toward standardizing comparison across the incompatible benchmarks in this corpus, though it hasn't yet been applied across them.
