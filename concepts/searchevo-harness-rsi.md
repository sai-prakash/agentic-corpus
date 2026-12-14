# searchevo-harness-rsi

Open-web search performance depends on the harness as much as on model weights. SearchEvo (Liu et al., arXiv:2612.15230) keeps the backbone frozen and recursively improves four causally ordered execution layers—retrieval tools, evidence memory, loop control, research planning—while three evaluation layers (sandbox, zero-cache gateway, judge) stay locked. Diagnosis is bottom-up from judge-independent signals; edits are single-layer and ledger-guided; a three-state gate accepts only clear improvements. Evolved harnesses transfer zero-shot to unseen benchmarks.

Contrast: a search agent’s capability is not fixed once the weights are frozen. The harness itself can be the object of recursive self-improvement on practice tasks under a locked judge.

Sources: arXiv:2612.15230 (9 Dec 2026); project site https://searchevo-ai.github.io/; X discussion (HuggingPapers et al.).

Heat: 4.

Lab: no public code yet. When available, run the evolution loop on a small practice set, freeze the resulting harness, and measure zero-shot transfer on a held-out benchmark against the starting harness and two external baselines. Track tool-call count and cost.
