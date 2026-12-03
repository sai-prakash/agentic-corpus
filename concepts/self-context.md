# self-context

Long-horizon agents face accumulating context noise (obsolete tool results bury critical findings) and irreversible compaction (summaries discard the evidence behind past decisions, causing repeated mistakes). Existing harnesses keep critical items in the linear history or replace ranges with irreversible summaries.

Self-Context is a plug-and-play framework that sits between a frozen LLM and its native harness. The model issues structured operations: an editable working graph records goals, subgoals, findings, hypotheses, plans and answers (add, edit, link, remove), while history management folds turns into summary notes and can unfold them on demand. Both components are required; the graph keeps structured state available even after history is compacted.

Contrast: harness-driven irreversible compaction is not the same as model-controlled, reversible graph-plus-history self-management.

Sources: arXiv:2612.01681 (1 Dec 2026), GitHub repo https://github.com/XMUDeepLIT/Self-Context.

Heat: 5.

Lab: take a minimal tool-using agent, add a persistent working-graph store and fold/unfold history primitives, then run a multi-turn research or coding task that forces compaction; verify that key findings remain queryable and that the agent does not re-explore rejected paths.
