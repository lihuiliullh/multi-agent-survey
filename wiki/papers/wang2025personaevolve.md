# Implicit Behavioral Alignment of Language Agents in High-Stakes Crowd Simulations

**Authors:** Yunzhe Wang, Gale M. Lucas, Burcin Becerik-Gerber, Volkan Ustun
**Venue / Year:** EMNLP 2025 (Main), 2025
**Links:** [arXiv:2509.16457](https://arxiv.org/abs/2509.16457) · [ACL Anthology](https://aclanthology.org/2025.emnlp-main.1562/) · [Code](https://github.com/HATS-ICT/PersonaEvolve)
**Category:** [[../categories/Category-Social-Simulation]]
**Tags:** #social-simulation #persona #behavioral-alignment #prompt-optimization

## Summary
LLM generative agents in social simulation often behave unlike real people, which the paper calls the Behavior-Realism Gap. It introduces the **PEBA** framework, which treats alignment as a distribution matching problem grounded in Lewin's behavior equation, and **PersonaEvolve (PEvo)**, an LLM-based optimizer that iteratively rewrites agent personas so that the crowd's collective behavior matches expert expectations.

## Method / Architecture
- PEBA states the goal: the distribution of simulated behaviors should match the distribution experts expect.
- PEvo works toward it by rewriting the agents' personas over repeated iterations with an LLM.
- Compared with no steering and with explicit instruction baselines.
- Evaluated in an active shooter incident simulation built in Unity.

## Key Findings
- 84% average reduction in distributional divergence compared with no steering.
- 34% improvement over explicit instruction baselines.
- Refined personas transfer to related scenarios.

## Relation to Other Papers
- Builds on the generative-agent line started by [[park2023generative]], but asks whether the group's behavior is realistic rather than only believable.
- Studies a single high-stakes scenario, so it complements the population-scale platforms [[altera2024projectsid]] and [[piao2025agentsociety]] and sits closer to the scenario level of the taxonomy in [[mou2024society]].
