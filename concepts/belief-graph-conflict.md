# BeliefGraph: Query-Independent Conflict Detection and Resolution for Long-Term Agent Memory

**Definition.** A memory layer over governed topic pages that detects cross-topic conflicts at write time (independent of any query) via tag edges linking conversation topics, then settles them under a team-written contract. For one person the newest statement wins; across people both statements remain until a person decides or a named owner of the topic wins. Deterministic code retires the losing fact and records the decision.

**Contrast.** Write-time detection and contractual repair of cross-topic invalidations is not query-time retrieval that can serve an outdated fact while answering correctly from other evidence.

**Evidence.** arXiv:2612.36217 (22 Dec 2026, Xin et al.). On a corporate-finance benchmark with planted cross-topic conflicts, detects 30/30, durably repairs 27/30, and serves the corrected value without the outdated one in 26/30. Separates scoring of detection, resolution, serving, and answering. Heat 4. Updated 2026-12-25.

Sources: https://arxiv.org/abs/2612.36217

Publish angle: plant a cross-topic conflict in a small wiki, show write-time detection and repair, and contrast with a retrieval-only baseline that still surfaces the stale fact.
