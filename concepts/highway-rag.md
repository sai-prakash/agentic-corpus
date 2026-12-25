# HighwayRAG: Compiling Entity-Mediated Walks into a Passage Graph for Millisecond Multi-Hop Retrieval

**Definition.** An offline compilation of entity-mediated Personalized PageRank walks into weighted passage-to-passage highways. Online retrieval seeds with dense passages then performs a small fixed number of passage-level propagation steps on the precomputed highways, fusing results with dense and lexical retrieval.

**Contrast.** Precompiled passage highways that enable millisecond online propagation without updating intermediate entities is not online Personalized PageRank over the original entity graph.

**Evidence.** arXiv:2612.36907 (22 Dec 2026, Tang et al.). 13.3-fold propagation-module speedup on MuSiQue with nearly unchanged coverage; leading retrieval and answer quality with large speedups versus prior graph baselines on multi-hop QA benchmarks. Heat 4. Updated 2026-12-25.

Sources: https://arxiv.org/abs/2612.36907

Publish angle: precompute highways on a small multi-hop corpus, time passage-level propagation versus entity PPR, and compare Recall@k.
