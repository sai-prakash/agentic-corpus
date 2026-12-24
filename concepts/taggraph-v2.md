# TAGGRAPH v2 auditable 5W memory retrieval

**Definition.** A source-preserving agent memory that indexes interaction histories with grounded hierarchical Who / What / When / Where / Why / Extra tags, then applies explicit candidate admission, ranking, and whole-body packing so that every exclusion or inclusion decision is inspectable.

**Contrast.** Stage-wise, auditable filtering with hierarchical tags is not opaque dense retrieval, BM25, or hybrid search over the same notes under a shared reader and context policy.

**Evidence.** arXiv:2612.36145 (22 Dec 2026, Chen, Liang, Xie), follow-up to arXiv:2609.38353. On 325 Qwen-ingested LongMemEval-S questions: 84.62% QA accuracy versus 76.62% BM25, 74.46% MiniLM dense, and 81.85% hybrid (shared GPT-4.1-mini reader/judge/policy; mean source-body contexts ~5.8–6.0K tokens). Heat 4. Updated 2026-12-24.

Sources: https://arxiv.org/abs/2612.36145, https://arxiv.org/abs/2609.38353

Publish angle: implement a minimal 5W tagger + admission/ranking filter on a 20-turn toy history and compare inspectable traces against plain BM25.
