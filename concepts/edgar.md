# edgar

LLM agents on web and tool tasks execute dependent actions; an early error can send the rest of the trajectory off course. Recovery must decide what to revise, what to retain, and how to continue inside a finite budget. EDGAR supplies a frozen-model recovery layer: successful and failed training episodes guide a verifier that diagnoses the current trajectory and offers reusable continuation approaches. An execution dependency graph proposes revision candidates and relevant history; a persistent fact ledger preserves gathered knowledge across recovery attempts. A learned controller combines diagnosis, remaining budget, and prior recovery outcomes to choose guided continuation, rollback, restart, or reflective restart.

Under matched per-episode budgets it records the highest average success among evaluated methods. Its memories and controller transfer across model backbones and sit on the evaluated accuracy–latency frontier.

Contrast: full restart or unguided reflection is not the same as graph-guided selective revision that keeps a fact ledger intact.

Sources: arXiv:2612.05065 (3 Dec 2026).

Heat: 4.

Lab: instrument a short tool-use loop with an execution dependency graph and a fact ledger; on detected failure, implement one recovery operator (rollback to a graph-suggested point + ledger projection) and compare success and tokens against pure restart.
