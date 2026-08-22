# Category: Embodied, Tool-Use & Planning Agents

**3 papers** · [[../Home|Back to Home]]

Agents that act on something other than clean text: a specialist-model hub, a game world, or a physically-situated multi-agent household task. The smallest category in this wiki, and a useful reminder that most of this corpus assumes text-only I/O — grounding in tools, code, or sensors/actuators is comparatively under-represented.

| Paper | One-line take |
|---|---|
| [[../papers/shen2023hugginggpt]] | One LLM controller dispatches many non-agentic specialist models (Hugging Face hub) |
| [[../papers/wang2023voyager]] | Single-agent lifelong learning in Minecraft; code-as-skill-library memory |
| [[../papers/zhang2023coela]] | Multi-agent embodied cooperation under costly communication, raw sensor input |

## Cross-cutting thread
Only [[../papers/zhang2023coela]] is genuinely multi-agent here; the other two are single-agent (HuggingGPT: a controller + non-agentic tools; Voyager: one embodied learner). Worth not over-generalizing "multi-agent" findings from architecture papers in [[Category-Foundational-Architectures]] to this grounded setting without checking whether the underlying study actually used more than one agent.

## Related categories
[[Category-Foundational-Architectures]] (chat-based cooperation, contrasted with embodied cooperation here) · [[Category-Reasoning-and-Coordination]] (Voyager's skill-library memory vs. text-based memory mechanisms elsewhere)
