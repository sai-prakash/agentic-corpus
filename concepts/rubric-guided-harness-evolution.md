# Rubric-guided harness evolution (RHE)

**Definition.** A closed-loop method that places behavioral rubrics—implementation-agnostic descriptions of desired behavior, applicable contexts, and boundary constraints—between execution failures and harness modifications (prompts, memory, tools, or middleware). A hierarchical experience memory records the provenance from evidence to rubric to historical realization so the same rubric can guide different implementations and transfer across environments.

**Contrast.** An intermediate behavioral specification that separates what the agent should do from how any particular harness realizes it is not a trajectory-specific prompt or tool patch and is not a model-weight update.

**Evidence.** arXiv:2612.33053 (20 Dec 2026, Fang et al.) + DAIR.AI thread (22 Dec 2026, high bookmarks). Evaluated on SWE-bench Verified and AppWorld across three backbone models; consistently beats prior harness-evolution and experience-based methods. Rubrics discovered on SWE-bench Verified transfer to AppWorld. Heat 5. Updated 2026-12-24.

Sources: https://arxiv.org/abs/2612.33053, https://x.com/dair_ai/status/2135390206685831473

Publish angle: run a 5-task coding subset, extract one failure, write a 3-line rubric, apply one harness edit, measure success delta versus pure trajectory patching.
