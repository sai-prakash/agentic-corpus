# PocketGraph: Just-in-Time Knowledge Graphs for Efficient RAG

**Definition.** A lightweight GraphRAG method that starts with an empty graph and builds a lean knowledge graph on the fly. A query router inspired by online caching, together with a simple rule that grows the graph around its most central entities, decides when to construct, use, and adapt the graph based on query demand, controlling cumulative cost across construction, retrieval, and answering.

**Contrast.** Demand-driven just-in-time lean graph growth that stores only highly reusable knowledge is not full upfront GraphRAG construction of relations that subsequent queries may never use.

**Evidence.** arXiv:2612.31845 (19 Dec 2026, Işık et al.) + experimental code (github.com/senemashak/pocketgraph). Competitive answer quality while storing at least 71% fewer relations and reducing total tokens by up to 23% relative to standard RAG on query streams from multi-hop QA benchmarks and timestamped search logs. Heat 4. Updated 2026-12-25.

Sources: https://arxiv.org/abs/2612.31845, https://github.com/senemashak/pocketgraph

Publish angle: stream a sequence of related multi-hop queries, grow a PocketGraph on demand, and measure relation count and token cost versus a static GraphRAG baseline.
