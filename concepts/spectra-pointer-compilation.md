# SPECTRA pointer evidence compilation

**Definition.** A long-horizon agentic memory framework that reformulates retrieval from lossy prose summarization into structured pointer evidence compilation. An offline three-layer structural and state-diff store is paired with a budget-conditioned 4B pointer navigator that compiles verbatim trajectory spans online under a completeness-constrained premise gate. The navigator is aligned via leakage-free multi-teacher consensus and prefix-aligned step preference optimization.

**Contrast.** Structured pointer compilation over trajectories is not lossy prose summarization of logs and is not flat retrieval that severs state structure and transition causality.

**Evidence.** arXiv:2612.44151 (28 Dec 2026). Experiments on LongMemEval-V2, MemoryAgentBench, and MemoryArena show consistent gains over retrieval, abstractive, graph, and summary-controller baselines while cutting matched-stack query latency by over 5×. Code at https://github.com/EverM0re/SPECTRA. Heat 5. Updated 2026-12-30.

Sources: https://arxiv.org/abs/2612.44151  
https://github.com/EverM0re/SPECTRA

Publish angle: implement the offline structural store on a small trajectory log, run the pointer navigator vs a prose summary baseline, and measure accuracy and latency on a held-out query set.