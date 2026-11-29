# HyperHarness

Shared history-to-harness generator that emits personalized retrieval and guidance code.

Personalized LLM agents need a harness (memory + control code) that adapts how evidence is retrieved and interpreted from each user's history. Existing options are either one shared workflow (cheap but non-adaptive) or per-user iterative optimization (adaptive but expensive and noisy).

HyperHarness (arXiv:2611.29062, 21 Nov 2026) learns a shared generator supervised by downstream task scores across training users. At deployment the frozen generator writes executable retrieval and answer-guidance functions for an unseen user in a single pass from permitted history alone—no per-user search, no reference harnesses, no answering-model updates.

On PersonaMemv3, Mem-PAL, and MemoryCD across Qwen3.5-9B, Qwen3.8-27B, and GPT-5.6-Luna it takes the top aggregate in 7 of 9 settings (up to +5.95 pts) and cuts matched answer-time tokens 90.32% versus long-context prompting.

Contrast: repeated candidate evaluation per user is not the same as amortizing one shared generator that synthesizes specialized harness code from history.

Sources: arXiv:2611.29062, project page zhaoxuan.info/hyperharness, independent X discussion (29 Nov).

Heat: 4.

Lab: given a small set of toy user histories and task scores, implement a minimal generator that emits a retrieval function (e.g., select which past notes to inject) and measure token drop versus a fixed shared prompt on a held-out user.
