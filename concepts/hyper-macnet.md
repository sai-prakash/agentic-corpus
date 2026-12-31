# HYPER-MACNET

**Definition.** A multi-agent framework that organizes collaboration through task-aware hypergraphs. Each executable hyperedge associates a subtask with a team of agents, a collaboration protocol, and a structured result. The hypergraph encodes team membership separately from a directed acyclic graph that specifies dependencies between subtask outputs. A deterministic router selects the protocol per subtask; predecessor-aware checks and a shared blackboard propagate intermediate commitments and unresolved conflicts. Structures are built at inference time without a trained topology generator.

**Contrast.** Task-aware hypergraph collaboration units plus a dependency DAG is not a fixed pairwise communication graph and is not isolated single-agent planning under shared constraints.

**Evidence.** arXiv:2612.46302 (29 Dec 2026). On 50 complex planning tasks, joint collaboration achieves 73.3% constraint satisfaction versus 40.7% for a matched pairwise replacement. On the 110-task CLM benchmark, mean rank 1.34 versus 3.15 for the strongest baseline. Macro-average 70.35 versus 66.32 across three standard benchmarks. Heat 4. Updated 2026-12-31.

Sources: https://arxiv.org/abs/2612.46302

Publish angle: implement hyperedge protocols and a shared blackboard on a small multi-constraint planning problem; measure constraint satisfaction against a pairwise multi-agent baseline.
