# RING-Nav RSI navigation harness

**Definition.** A training-free recursive self-improving harness for generalist embodied navigation. A frozen VLM maintains a contextualized navigation state and is guided by an RSI experience graph that records tool transitions and outcomes for later retrieval.

**Contrast.** Experience-graph retrieval that improves tool choice across episodes without weight updates is not a static skill library and is not a single-task navigation policy.

**Evidence.** arXiv:2612.34244 (21 Dec 2026). Higher success rates on VLN-CE, ObjectNav, GOAT-Bench, and cross-embodiment OmniNavBench. MCP used for navigation tools. Heat 4. Updated 2026-12-23.

Sources: https://arxiv.org/abs/2612.34244.

Publish angle: replay a short navigation episode, inspect the experience graph entries, and measure whether retrieval changes the next tool choice.
