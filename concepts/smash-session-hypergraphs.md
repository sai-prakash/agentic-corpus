# SMASH: Structured Memory from Agent Session Hypergraphs

**Definition.** A zero-embedding memory architecture that layers intra-session execution hyperedges and cross-session dependency links directly above unmodified append-only session logs. Every derived node or edge carries a byte-range and hash anchor into the raw log. Within sessions it recovers decision-relevant observations across compaction checkpoints while isolating concurrent sibling tool calls; across sessions it separates read-time disclosure from task-scoped write authorization.

**Contrast.** Provenance-anchored hyperedges that recover preconditions hidden behind compaction and block writes linked to invalidated procedures is not embedding retrieval over summarized chunks and is not row-level filtering that leaves unsupported conclusions readable.

**Evidence.** arXiv:2612.38062 (22 Dec 2026, Lin et al.) + shipping repo with Lean 4 proofs (github.com/buildsense-ai/SMASH). On Repo-Compacted-SWE, execution-hyperedge traversal raises localization F1 by 12.56 pp over a checkpointed dataflow graph. Dependency enforcement raises accuracy and cuts unsafe writes to zero under gold dependencies. Heat 5. Updated 2026-12-25.

Sources: https://arxiv.org/abs/2612.38062, https://github.com/buildsense-ai/SMASH

Publish angle: take a compacted coding session, layer hyperedges on the raw log, recover one missed pre-compaction fact, and demonstrate a blocked write that a flat filter would allow.
