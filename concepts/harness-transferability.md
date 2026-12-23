# Harness transferability measurement

**Definition.** The extent to which a harness (tools, middleware, search history, skills) retains its advantage when the underlying language model is replaced, under a specified adaptation budget. Measured relative to a matched baseline.

**Contrast.** A complete harness transfer that improves the target model is not the same as developing a new harness from scratch for that model, and baseline choice changes the reported gain.

**Evidence.** arXiv:2612.33451 (20 Dec 2026). Survey of 35 studies, 22 extracted comparisons. Complete harness moves show 3.4–10.1 pp gains in coding studies; proposes FT-Eval. Heat 4. Updated 2026-12-23.

Sources: https://arxiv.org/abs/2612.33451.

Publish angle: take one published harness, swap the model under a fixed token budget, and compare against both the original and a from-scratch target harness.
