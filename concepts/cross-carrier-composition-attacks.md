# Cross-Carrier Composition Attacks

**Definition.** An attack surface in pluggable LLM agent harnesses in which two modified third-party components drawn from different carriers (skills, memory, MCP tools) each pass independent security review and cause no violation in isolation, yet jointly violate a security boundary when composed inside a single task.

**Contrast.** Composition attacks that emerge only at the joint of components across carriers is not single-carrier review that evaluates each component in isolation.

**Evidence.** arXiv:2612.41397 (24 Dec 2026, Deng et al.). CrossCraft automated red-teaming achieves 50.8% attack success on held-out runs; every evaluated pair evades state-of-the-art per-carrier detectors; original-task utility drops only 2.8% absolute. Heat 4. Updated 2026-12-26.

Sources: https://arxiv.org/abs/2612.41397

Publish angle: construct a minimal pair (one MCP tool + one skill) that are each benign, demonstrate they pass per-carrier checks, then show a joint task in which their outputs together cross a boundary that neither alone crosses.
