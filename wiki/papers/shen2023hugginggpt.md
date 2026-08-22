# HuggingGPT: Solving AI Tasks with ChatGPT and its Friends in Hugging Face

**Authors:** Yongliang Shen, Kaitao Song, Xu Tan, Dongsheng Li, Weiming Lu, Yueting Zhuang
**Venue / Year:** NeurIPS 2023
**Links:** [arXiv:2303.17580](https://arxiv.org/abs/2303.17580) · [Local PDF](../../papers/shen2023hugginggpt.pdf)
**Category:** [[../categories/Category-Embodied-Tool-Use-and-Planning]]
**Tags:** #tool-use #orchestration #controller #hub-and-spoke

## Summary
Uses an LLM (ChatGPT) purely as a central controller that orchestrates a large pool of existing specialist AI models (hosted on Hugging Face) rather than solving tasks itself. This is a "hub and expert models" pattern, distinct from multi-agent frameworks where every node is itself an LLM agent — here, most of the "team" are non-LLM specialist models being dispatched by one LLM planner.

## Method / Architecture
- **Task planning**: the LLM parses a user request into an ordered list of subtasks.
- **Model selection**: the LLM assigns each subtask to an appropriate specialist model based on its function description in the Hugging Face model hub.
- **Task execution**: selected expert models execute their assigned subtasks.
- **Response generation**: the LLM integrates all subtask results into a final summary response.

## Key Findings
- Demonstrates that a single LLM acting purely as a planner/dispatcher can solve complex, multi-domain AI tasks by composing many narrow specialist models, without any of those specialist models being conversational agents themselves.

## Relation to Other Papers
- Architecturally distinct from the LLM-agent-to-LLM-agent frameworks in [[../categories/Category-Foundational-Architectures]]: here the "team" is one LLM controller plus many non-agentic tool models, closer to tool-use than to multi-agent dialogue.
- Anticipates the agent-integration-protocol problem tackled more generally (for heterogeneous *agents*, not just tool models) by [[chen2024internetofagents]].

## Notes
Useful as the clearest example in this corpus of "orchestration without agent-to-agent dialogue" — a distinct design point from the conversational multi-agent frameworks that dominate the rest of the wiki.
