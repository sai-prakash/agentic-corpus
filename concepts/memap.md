# MemAP: Memory as Program

**Definition.** A neurosymbolic agent memory framework that turns stored experience into executable programs that explicitly gate action admissibility and score candidates by recorded returns, rather than supplying advisory text for the model to interpret.

**Contrast.** Executable programs that retrieve transferable precedents, enforce constraints, and compute return-grounded values is not memory pasted into the prompt whose behavioral effect is left to in-context interpretation.

**Evidence.** arXiv:2612.38570 (23 Dec 2026, Tang et al., A*STAR / NUS; ICLR 2027). 61.9% WebArena with GPT-4o, 68.7% with GPT-5; ablations confirm execution beats contextual reuse and state adaptation helps. Skeleton code: https://github.com/MemoryAsProgram/MemAP-code. Heat 5. Updated 2026-12-27.

Sources: https://arxiv.org/abs/2612.38570

Publish angle: on a small multi-step tool or web task, log (state, action, return) records, compile minimal FC/FV programs, and measure held-out success and steps versus a pure RAG-style memory injection baseline.
