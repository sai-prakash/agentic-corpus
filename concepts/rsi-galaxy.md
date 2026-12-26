# RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents

**Definition.** A recursive self-improvement framework that keeps a plug-and-play Fixed Main Loop invariant while evolving five selectively activated modules (Prompt, Plan, Tool, Memory, Compact) per task, scales the resulting harnesses across a large audited MCP-derived task galaxy, and internalizes the diverse high-efficiency traces into a single general agent via supervised fine-tuning.

**Contrast.** Per-task modular evolution of harness policies followed by train-time distillation of the recovered traces is not optimization of one shared static scaffold and is not post-training solely on traces from a fixed base harness.

**Evidence.** arXiv:2612.41368 (24 Dec 2026, Li et al., KlingAI Research). Bounded evolution lifts training-pool coverage from 52.4% to 79.5%; plug-and-play gains on three tool-use benchmarks; internalization into Qwen3.6-27B beats Static Pass@4 (avg. 64.93 vs 56.55). Heat 5. Updated 2026-12-26.

Sources: https://arxiv.org/abs/2612.41368

Publish angle: take a small multi-tool task, evolve one of the five modules under a scalar sandbox, collect the improved trace, and show the same task solved with fewer turns or higher success after internalization-style distillation of that style of trace.
