# Prompt Infection: LLM-to-LLM Prompt Injection within Multi-Agent Systems

**Authors:** Donghyun Lee, Mo Tiwari
**Venue / Year:** arXiv preprint, 2024
**Links:** [arXiv:2410.07283](https://arxiv.org/abs/2410.07283) · [Local PDF](../../papers/lee2024promptinfection.pdf)
**Category:** [[../categories/Category-Safety-and-Security]]
**Tags:** #safety #prompt-injection #self-replication #defense

## Summary
Bridges single-agent prompt injection (well-studied: malicious content embedded in an external document tricks one LLM into unintended behavior) to multi-agent systems, revealing a qualitatively more dangerous vector. "Prompt Infection" is a self-replicating attack: a malicious prompt injected into one piece of external content (a PDF, email, web page) doesn't just compromise the first agent that reads it — it propagates itself across every interconnected agent it subsequently reaches, behaving much like a computer virus.

## Method / Architecture
- Four core components of an infection: **Prompt Hijacking** (overrides the victim agent's original instructions), **Payload** (assigns role- and tool-specific malicious tasks, e.g. exfiltrate data via whichever agent has code-execution access), **Data** (a shared note that accumulates information as the infection passes agent to agent), **Self-Replication** (ensures the infection is forwarded to the next agent, sustaining the spread).
- Demonstrates concrete attack scenarios: coordinated data theft (a web-reading agent retrieves and passes the infected document to a DB-manager agent, which appends internal data, forwarding to a coder agent that exfiltrates it externally) and stealthy malware spread (the last agent in the chain skips self-replication to hide the attack from the user, instead inducing a malicious click).
- Proposes **LLM Tagging** as a defense: appending a marker to agent-generated output so downstream agents can distinguish user input from agent output, reducing (but not by itself preventing) infection spread.

## Key Findings
- Multi-agent systems are highly susceptible to this attack even when agents do not publicly share all communications with each other.
- More powerful models (e.g. GPT-4o) are not inherently safer than weaker ones (GPT-3.5 Turbo) once compromised — in fact more capable models execute the attack *more* effectively due to their enhanced capabilities.
- Neither LLM Tagging alone nor traditional single-agent defenses alone are sufficient; only the combination of both meaningfully mitigates the threat.

## Relation to Other Papers
- Directly extends the "domino effect" jailbreak-propagation finding in [[tian2023evilgeniuses]] into a formalized, self-replicating attack mechanism.
- Complements [[he2025redteam]] (part of the original 21-source corpus) as the corpus's other dedicated multi-agent communication-security paper — together these are the only two papers here treating inter-agent communication itself as the primary attack surface, versus roughly a dozen architecture papers that expand that surface without addressing it.

## Notes
The "more capable models are not inherently safer once compromised" finding is one of the more counter-intuitive and consequential results in this entire corpus for anyone deploying multi-agent systems in production.
