# minimax-code-harness

A harness is not a thin wrapper. When the same M4 checkpoint is run across eight mainstream coding harnesses on 230 tasks, top-tier scores converge (within 1.31 points) while per-task token cost varies nearly threefold. MiniMax formalizes whole-system efficiency as accepted work per scarce resource under a non-inferiority quality gate, across three human-centered layers:

- Token Efficiency: eliminate quadratic re-reading (on-demand tool definitions after a threshold, programmatic tool calling so intermediate results stay out of context, prefix-cache stable prefixes, earlier compaction with recoverable history).
- Attention Efficiency: a coordinator agent (Bunny) so the human stays in one session while many agent spaces run.
- Leverage Efficiency: package proven workflows into skills, plugins, and Mini Apps that compound.

Contrast: token savings that merely shift the bill into human attention or repeated re-work are not efficiency. MiniMax Code matches Claude Code quality at 57% fewer tokens and is open-sourced (MIT).

Sources: arXiv:2612.13801 (8 Dec 2026), GitHub https://github.com/MiniMax-AI/minimax-code.

Heat: 5.

Lab: run an identical short multi-step coding task in MiniMax Code and in one other harness; record tokens, wall time, and pass/fail against a fixed quality gate.
