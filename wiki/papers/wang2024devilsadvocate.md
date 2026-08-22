# Devil's Advocate: Anticipatory Reflection for LLM Agents

**Authors:** Haoyu Wang, Tao Li, Zhiwei Deng, Dan Roth, Yang Li
**Venue / Year:** Findings of EMNLP 2024
**Links:** [arXiv:2405.16334](https://arxiv.org/abs/2405.16334) · [Local PDF](../../papers/wang2024devilsadvocate.pdf)
**Category:** [[../categories/Category-Reasoning-and-Coordination]]
**Tags:** #reasoning #reflection #planning #introspection

## Summary
Standard reflection (as in [[shinn2023reflexion]]) is retrospective: the agent tries, fails, then reflects and retries — one hypothetical error corrected per full execution trial, which is slow and can loop. This paper moves reflection *before* action: the agent anticipates likely failure modes and prepares alternative remedies before executing, then still does post-action alignment checking and a final plan-completion review — three introspective layers instead of one after-the-fact layer.

## Method / Architecture
- **Anticipatory reflection**: before executing an action, the agent generates R alternative "remedy" actions in case the chosen one fails, via a follow-up prompt ("if your answer above is not correct, instead the next action should be").
- **Post-action alignment & backtracking**: after acting, checks alignment with the subtask objective and can backtrack to a remedy if misaligned.
- **Plan-completion review**: a comprehensive review once the whole plan finishes, feeding into future trials.
- Mitigates position bias (favoring the first-seen answer) by asking follow-up questions that challenge the agent's own answer.

## Key Findings
- Zero-shot, in WebArena (812 tasks across five web scenarios): 23.5% success rate, 3.5 points above existing zero-shot methods.
- Reduces the number of trials and plan revisions needed to complete a task by 45%, directly addressing the efficiency cost of purely retrospective reflection.

## Relation to Other Papers
- Directly extends [[shinn2023reflexion]]'s retrospective reflection into a proactive, pre-action mechanism.
- Shares the search/backtracking spirit of [[yao2023tot]], but applied to a live agent-environment loop rather than a static reasoning scaffold.

## Notes
A useful reference for anyone building agents in *interactive* environments (web, embodied) rather than pure text-reasoning benchmarks, since its evaluation (WebArena) is closer to the [[hartmann2024complextaskssurvey]] task landscape than to math/QA benchmarks.
