# post-graph-rag-memory

Long-lived agent memory fails after indexing: sources go stale or are retracted, shared entities bridge conflicting eras, flat graphs lose thematic structure, and schemas drift. Destructive overwrites erase history; SQL DELETE breaks least-privilege audit. post-graph-rag (Rajah, arXiv:2612.14093 and earlier 2608.24921) adds three strictly additive lifecycle layers inside one PostgreSQL database: continuous-time Signals (exact half-life decay, bounded readout, hub-safe ripples, zero-residual retraction), a three-layer Concept overlay (acyclic taxonomic DAGs, risk-tiered self-auditing ontologies), and UPDATE-only tombstoning with batched provenance. On LongMemEval knowledge-update instances relation signals reach 97.44% accuracy while hard chunk filtering collapses historical recall from 100% to 28.6%.

Contrast: agent memory is not a static vector or graph index that only grows. It needs continuous-time decay, bi-temporal governance and least-privilege audit so that retracted or stale facts do not poison later retrieval.

Sources: arXiv:2612.14093 (8 Dec 2026); arXiv:2608.24921; https://github.com/crajah/post-graph-rag (Apache 2.0, MCP server included).

Heat: 5.

Lab: clone the repo, stand up Postgres + pgvector, ingest a small corpus that contains a later retracting document, then query both a current-time and an as-of historical view. Inspect Signal accumulators and tombstones to confirm zero residual after retraction and that historical comparative questions still resolve.
