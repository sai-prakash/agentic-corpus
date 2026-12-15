# harnesskg

Current agent memory is usually a fixed index (vector, entity graph, or hypergraph) that a harness queries. HarnessKG (Vieira, Carvalho, Aguiar, arXiv:2612.19018, 11 Dec 2026) reverses the relationship: the knowledge hypergraph itself is the optimization target. An LLM builder writes typed specifications, a deterministic compiler materializes candidate hypergraphs, and an item-level Pareto search retains only those candidates that raise the frozen model’s validation accuracy. The selected artifact is inspectable and transfers unchanged to a second frozen model.

Contrast: memory is not a static store the harness merely retrieves from. Structure and content can be evolved under a validation budget until empirical accuracy improves, without updating model weights.

Sources: arXiv:2612.19018 (11 Dec 2026); X note highlighting transferable evolved memory (14 Dec).

Heat: 4.

Lab: no public code yet. A 6-hour notebook can (1) represent a small domain as a hypergraph of typed triples, (2) mutate edges or node attributes, (3) render a compact context for a frozen open model, (4) score on a held-out set, and (5) keep only improving candidates. Measure accuracy lift and transfer to a second model.
