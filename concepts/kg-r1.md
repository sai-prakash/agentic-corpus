# kg-r1

Multi-module KG-RAG pipelines (planner + reasoner + responder) inflate cost and lock the system to a particular schema. KG-R1 replaces them with a single LLM agent whose policy is trained by reinforcement learning against a lightweight knowledge-graph server as the environment. The agent interleaves short reasoning steps with schema-agnostic retrieval actions; the full trajectory is optimized end-to-end (PPO/GRPO on veRL). Trained on Qwen2.5-3B it matches or exceeds larger multi-module baselines on KGQA while emitting fewer generation tokens, and the same policy transfers to unseen knowledge graphs without retraining.

Contrast: a hand-designed cascade of modules is not the same as one agent that learns to navigate the graph as its environment.

Sources: IBM Research / NeurIPS 2026 summary, GitHub https://github.com/junhongmit/KG-R1 and https://github.com/Jinyeop3110/KG-R1.

Heat: 4.

Lab: stand up a minimal single-agent loop that issues four primitive graph queries, train (or prompt) it on a small KGQA set, and compare answer accuracy and generation tokens against a three-module pipeline on the same graph.
