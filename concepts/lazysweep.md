# LazySweep context-edit scheduling

**Definition.** A sweep policy for context edits under prefix caching that separates marking dead tokens from deciding when to remove them. LazySweep performs a sweep once the cache-read rent already paid on dead tokens reaches the current price of recomputing the retained suffix.

**Contrast.** A rent-aware schedule is not a fixed-interval mask and is not an append-only history. The moment that minimizes cost is independent of the arrival order of dead tokens.

**Evidence.** Haoxuan Jia, Yingguang Yang et al., arXiv:2612.28038 (submitted 17 Dec 2026). Stays within 6.8% of the hindsight optimum across 7,215 sessions and seven price ratios. On SWE-bench Verified live runs matches eager-masking success within 2 points while eager masking costs 1.6–2.3× more for input. Heat 4. Updated 2026-12-21.

Sources: https://arxiv.org/abs/2612.28038.

Publish angle: instrument a local agent loop to mark tool results as dead and apply LazySweep versus eager masking; compare input tokens and task success on a short multi-step coding trace.
