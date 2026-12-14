# activation-contexts

Current agent harnesses communicate with the model only through text (or audiovisual) tokens. Context is finite, so the harness must cut: long trajectories are summarized, subagents return only final answers, retrieval returns only a few passages. Activation Contexts (Ngom & Kraska, MIT CSAIL, arXiv:2612.15697) give the harness a second channel. Small trained sub-models turn arbitrary information into latent values that are written directly into the frozen model as input embeddings, hidden-layer residuals, or KV pairs. The model itself is never updated; only the sub-models that produce the activations are trained.

Contrast: the harness is not forced to flatten every value into native tokens and then truncate. It can program a latent context that preserves information the token channel would have discarded.

Sources: arXiv:2612.15697 (9 Dec 2026); multiple X threads with bookmarks (elvis et al., 13 Dec).

Heat: 5.

Lab: no public code yet. Once released, train the small sub-models on a retrieval or trajectory-compaction workload and measure token reduction versus text baselines while holding accuracy. Until then, a short notebook that instruments a frozen model’s residual stream and injects synthetic activation deltas can demonstrate the interface.
