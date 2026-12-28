# Dual-index triplet retrieval

**Definition.** A GraphRAG-style retrieval design that stores LLM-extracted subject-relation-object triplets as a second independent index inside an existing standard text-search engine and retrieves them with the same hybrid pipeline, without a graph database or traversal algorithm.

**Contrast.** Separate-index delivery of the same triplets is not inlining them into source document bodies, and is not standing up a dedicated graph store.

**Evidence.** arXiv:2612.40121 (24 Dec 2026, Noh et al., LG Uplus). On a 26K-document industrial corpus, second-index triplets raised recall@10 +9.1pp while inlining lowered it below text-only baseline; answer accuracy +4.6pp average (GPT-5.1). Consistent direction on MultiHop-RAG vs matched HippoRAG2. Heat 4. Updated 2026-12-28.

Sources: https://arxiv.org/abs/2612.40121

Publish angle: take an existing hybrid search index, add a reserved-slot second index of verbalized triplets, and ablate delivery form (separate vs inlined) on recall and end-to-end accuracy.
