# Automatic Failure Attribution and Critical Step Prediction Method for Multi-Agent Systems Based on Causal Inference

**Authors:** Guoqing Ma, Jia Zhu, Hanghui Guo, Weijie Shi, Jiawei Shen, Jingjiang Liu, Yidan Liang
**Venue / Year:** arXiv preprint, 2025
**Links:** [arXiv:2509.08682](https://arxiv.org/abs/2509.08682) · [Local PDF](../../papers/ma2025failureattribution.pdf)
**Category:** [[../categories/Category-Evaluation-and-Benchmarks]]
**Tags:** #evaluation #failure-attribution #causal-inference #diagnostics

## Summary
Names a specific, quantified diagnostic failure: on the challenging Who&When benchmark, state-of-the-art failure-attribution methods (which rely on statistical correlation) achieve under 15% accuracy at locating the actual root-cause step of a multi-agent-system failure. This paper reframes failure attribution as a causal-inference problem rather than a correlation-detection problem, introducing "Performance Causal Inversion" — the data-dependency direction in execution logs is the *opposite* of the true performance-causality direction (an upstream agent's bad data causes a downstream agent's failure, even though data visibly flows from upstream to downstream).

## Method / Architecture
- **SBSLocator**: agent-level attribution via a causal graph built by inverting observed data-dependency edges, combined with Shapley values to quantify each agent's marginal contribution to system failure.
- **CPIdentifier**: step-level critical-point prediction via a causal-discovery algorithm (CDC-MAS) that explicitly handles confounding factors (task complexity, agent configuration) in non-stationary multi-agent interaction data.
- Counterfactual simulation validates whether a suspect agent's failure genuinely caused the task failure ("if this agent performed normally, would the task succeed?").

## Key Findings
- Achieves up to 36.2% step-level accuracy on Who&When and TRAIL benchmarks — a substantial jump over the sub-15–18% accuracy of prior correlation-based / LLM-as-judge attribution methods.
- Attribution-guided optimization suggestions (generated from the causal diagnosis) improve downstream task success rates by an average of 22.4% when applied back to the failing system.

## Relation to Other Papers
- Directly operationalizes the "diagnose then fix" cycle that [[qi2026collaborationsurvey]] frames abstractly as its "Find faults through attribution" (F) stage of the LIFE progression.
- Complements the process-level scoring in [[zhuge2024agentasjudge]]: that paper judges quality along a trajectory, this one localizes the specific causal root of a *failure*.

## Notes
The "Performance Causal Inversion" framing is the paper's most transferable conceptual contribution — it explains why naive log-analysis of multi-agent systems systematically blames the wrong (downstream, symptom-bearing) agent instead of the true upstream cause.
