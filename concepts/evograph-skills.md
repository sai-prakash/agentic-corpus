# EvoGraph skill evolution

**Definition.** History-aware and scope-constrained framework that represents reusable knowledge as skills and maintains an Evolution History Graph (EHG) of versions linked by revision, derivation and consolidation relations. Proposed updates are assessed against historical versions and evolution-related skills; retrieval and maintenance are constrained by the repository scope recorded on each skill, limiting both degeneration and cross-repository contamination.

**Contrast.** Evolving skills with an explicit history graph and scope is not flat append-only memory that becomes outdated or leaks across repositories as codebases change.

**Evidence.** Zheng et al., arXiv:2612.28888 (submitted 17 Dec 2026; accepted ICLR 2027). Average relative improvements of 6.90–14.04 % in resolution rate on SWE-bench Verified and Pro across four models. Code and data: https://github.com/xuanZH424/EvoGraph. Heat 4. Updated 2026-12-19.

Sources: https://arxiv.org/abs/2612.28888, https://github.com/xuanZH424/EvoGraph.

Publish angle: build a toy EHG for 3–5 skills, force a repository change that should invalidate one, observe whether the history-aware update keeps the skill correct while a flat bank drifts.
