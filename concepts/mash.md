# mash

Multi-agent systems need harnesses that cover individual execution (node), edge (inter-agent collaboration), and graph (group coordination) levels. Manual design is labor-intensive; automatic generation often focuses only on the node level and misses higher-level failures.

MASH performs structured failure diagnosis that traces symptoms to shared information gaps, generates coordinated cross-level constraints, and applies progressive quality checks so weak candidates never reach expensive full runs. It outperforms baselines across four benchmarks and four topologies, reducing node/edge/graph failures.

Contrast: optimizing only the single-agent harness is not the same as coordinated optimization across node, edge, and graph levels.

Sources: arXiv:2611.38998 v2 (2 Dec 2026).

Heat: 4.

Lab: take a small multi-agent workflow, log failures at each level, implement a simplified MASH-style diagnosis + constraint generator, and measure whether cross-level constraints reduce repeated inter-agent mistakes faster than node-only tuning.
