# SuperMem

**Definition.** Omni-native super-hypergraph memory for frozen LLM agents. Binds each memory unit’s text and native media (image, audio, video) in one first-level hyperedge; nests units into second-level episode hyperedges. No extra LLM calls at write. Joint cross-modal recall credits modalities only above their per-query median and returns whole units with raw media. Conservative consolidation merges repeats and supersedes revisions without deletion.

**Contrast.** An omni-native nested super-hypergraph that binds native media inside first-level edges is not a text-only hypergraph memory and is not a flat or pairwise multimodal store.

**Evidence.** arXiv:2612.51000 (31 Dec 2026), accepted ICLR 2027. Best average on nine text/multimodal/omni-modal benchmarks across three frozen backbones, mean margin 9.5 points over strongest of 13 baselines. Code and data: github.com/LHRLAB/SuperMem. Heat 4. Updated 2027-01-02.

Sources: https://arxiv.org/abs/2612.51000 https://github.com/LHRLAB/SuperMem

Publish angle: bind sample multimodal interaction units into nested hyperedges, measure cross-modal recall completeness and QA against a text-projected hypergraph baseline on a small omni-modal slice.
