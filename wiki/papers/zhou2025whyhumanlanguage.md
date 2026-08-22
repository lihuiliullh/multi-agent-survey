# Why do AI Agents Communicate in Human Language?

**Authors:** Pengcheng Zhou, Yinglun Feng, Halimulati Julaiti, Zhongliang Yang
**Venue / Year:** arXiv preprint, 2025
**Links:** [arXiv:2506.02739](https://arxiv.org/abs/2506.02739) · [Local PDF](../../papers/zhou2025whyhumanlanguage.pdf)
**Category:** [[../categories/Category-Surveys]]
**Tags:** #position-paper #communication #architecture-critique #natural-language

## Summary
A position paper that questions an assumption nearly every other system in this corpus makes without argument: that natural language is the right medium for *agent-to-agent* communication just because it's the right medium for human-agent communication. The authors argue this is a structural, not merely superficial, mismatch — natural language's discrete, low-dimensional token space is poorly aligned with the high-dimensional continuous vector spaces LLMs actually reason in, causing information loss and behavioral drift that accumulates over multi-turn interaction.

## Method / Architecture
- Formalizes the mismatch: communication requires projecting a high-dimensional internal semantic state through a lossy, non-invertible function into a discrete token sequence, then having the receiving agent decode that discrete sequence back into an internal state that can never exactly recover the original — an error term that compounds over successive interaction rounds (a "system-level cascading semantic loss").
- Surveys concrete symptoms already reported elsewhere: "lost-in-conversation" context/task drift in dialogue-based planning (affecting systems like AutoGen), agents that "describe" successful task completion in language without actually executing or updating the corresponding environment state, and reasoning loops caused by redundant natural-language confirmations (affecting AutoGPT-style systems).
- Notes that standardized protocols like MCP and A2A add structural scaffolding around natural-language messages but don't resolve the underlying representational mismatch, since they still carry natural language as the payload.

## Key Findings
- The paper's central theoretical claim is that this cascading semantic loss has a non-zero lower bound under current LLM training/decoding assumptions — it cannot be engineered away by better prompting or more dialogue rounds alone, only reduced by structural changes to how models are trained to communicate.
- Calls for models trained from the ground up with native structured-communication objectives (shared intentionality modeling, explicit task-boundary and role-continuity tracking) rather than only next-token prediction over natural-language transcripts.

## Relation to Other Papers
- A direct theoretical challenge to the design assumption underlying essentially every framework in [[../categories/Category-Foundational-Architectures]] (AutoGen, MetaGPT, ChatDev, CAMEL, AgentVerse all communicate in natural language).
- Complements [[yan2025beyondselftalk]]'s protocol survey (MCP, A2A) by arguing those protocols are necessary but not sufficient — they standardize the envelope, not the payload's representational mismatch.
- Its "lost-in-conversation" and "describes without executing" failure symptoms echo the domino-effect/cascading-failure findings in [[tian2023evilgeniuses]] and the causal-propagation framing in [[qi2026collaborationsurvey]] and [[ma2025failureattribution]], though from a representational rather than a security or diagnostic angle.

## Notes
The most conceptually critical paper in this corpus — worth reading as a counterweight to the largely positive/constructive framing of the architecture papers, since it questions a premise (natural-language communication) that all of them share rather than proposing an incremental improvement within that premise.
