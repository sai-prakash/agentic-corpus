# perdura

Mainstream harnesses keep a transcript and leave the model to reconstruct “what holds now” on every turn. Perdura divides the labor: the model decides, the runtime keeps the state of the task. When actions are code (CodeAct), that state is simply the state of a running program. The runtime maintains an execution ledger of calls, the program namespace, and the work lifecycle, then shows the model a projection of that state instead of the raw transcript.

Against four widely used harnesses, Perdura lies on the score-cost Pareto frontier in seven of eight model-benchmark settings. Ablating the state mechanisms leaves the score within run-to-run variation but raises cost 11–38%. A runtime killed mid-task resumes from the stored ledger without repeating completed work.

Contrast: a growing transcript the model must re-parse is not the same as program state the harness owns and projects. As models grow stronger, the harness that decides less and remembers the actual program state wins on cost.

Sources: arXiv:2612.05288 (3 Dec 2026), GitHub https://github.com/R0k1e/perdura-agent.

Heat: 5.

Lab: wrap a frontier model in a minimal CodeAct loop whose only persistent store is a ledger of namespace + open work, project that state into context, and compare task score, token cost, and resume-from-kill behavior against an otherwise identical pure-transcript harness on a short multi-step coding task.
