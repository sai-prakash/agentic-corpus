# LGMem

**Definition.** Lightweight Graph Memory for long-term conversational agents. Builds graph memory by lightweight entity and keyword extraction that connects original sentences through shared anchors, retaining raw dialogue evidence without LLM calls during construction. Query-time local graph propagation plus stateful reflection identifies gaps and iteratively refines evidence retrieval across sessions.

**Contrast.** Lightweight non-LLM graph construction that keeps raw sentence evidence is not an LLM-extracted knowledge graph and is not a dense vector store of compressed summaries.

**Evidence.** arXiv:2612.48131 (30 Dec 2026), accepted at ICLR 2027. On BEAM histories of 100K–1M tokens, relative QA score improvements of 8.4%–13.3% and token reductions of 28.2%–84.5% versus strongest baselines. With GPT-5.6-Luna, +2.5% relative QA accuracy on LongMemEval-S and 97.95% reduction in generative tokens for construction and access. Heat 4. Updated 2027-01-01.

Sources: https://arxiv.org/abs/2612.48131

Publish angle: implement entity/keyword anchor linking over a multi-session dialogue log, measure construction token cost and QA accuracy against an LLM-extraction baseline on a long-memory benchmark slice.
