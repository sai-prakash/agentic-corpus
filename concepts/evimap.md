# EviMap

**Definition.** Measured Evidence as Memory for self-improving LLM agent harnesses. A shared evidence map that records task histories to guide edits to prompts, tools, and control logic, and that separates overall gains from individual apparent fixes by independent retesting.

**Contrast.** A measured evidence map that retests apparent fixes is not a diary of successful-looking edits and is not automatic credit for a change that the parent harness would have passed on a fresh trial.

**Evidence.** arXiv:2612.48915 (30 Dec 2026). Independent retest of 63 apparent fixes on OfficeQA: even among the 23 cases where all prior attempts had failed, original harnesses still reached 31.9% mean pass rate over six new trials. Across three searches EviMap improves mean test accuracy over the Meta-Harness baseline by 6.3 percentage points on OfficeQA and 8.6 on BrowseComp-Plus. Replacing the proposer’s diary with the map and its guidance raises mean OfficeQA accuracy from 62.6% to 64.8%. Code and evolved harnesses: github.com/EviMap/EviMap. Heat 4. Updated 2027-01-01.

Sources: https://arxiv.org/abs/2612.48915, https://github.com/EviMap/EviMap

Publish angle: add an evidence map that stores independent retest outcomes of candidate harness edits; measure the rate of false credit (edit appears causal but parent still passes) and held-out accuracy versus a diary baseline.
