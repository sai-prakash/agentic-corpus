# endless-harness

Long-horizon agents lose observations that later prove critical because the main loop both does the work and manages its own context. Endless-Harness (Wang et al., arXiv:2612.22220, 14 Dec 2026) splits the jobs. Endless-Context-Manager is a DeepSeek Harness plugin that runs a long-lived subagent in parallel: it records findings as memory notes, tracks claim–evidence support, flags reasoning errors every few steps, and frees window space by summarizing selected spans while archiving the originals with retrieval links. Skill Router supplies an on-demand catalog of specialized procedure cards the main agent can load mid-task. Relative gains over standard DSH with DeepSeek-V4.1-Flash: +11.6% (Context Manager), +8.9% (skills), +11.8% (both) across math, physics, and theoretical CS long-horizon benchmarks. Plugins are installable from the Endless market index.

Contrast: context management is not an extra burden the primary agent must perform while generating. A dedicated parallel observer can retain and prune evidence without competing for the same generation budget.

Sources: arXiv:2612.22220 (14 Dec 2026); Endless plugins market and endless-memory repo; X notes on the parallel-observer split.

Heat: 5.

Lab: install DSH ≥ 0.2.1-rc.5, add the Endless plugin index, enable Context Manager and Skill Router, then run a multi-step proof or multi-hop retrieval task while logging the parallel notes, pruning events, and skill loads. Measure token reduction and accuracy lift versus the stock harness.
