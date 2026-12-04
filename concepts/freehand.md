# freehand

Mainstream agent harnesses fix strategy, tool suites, timeouts, and compaction thresholds before the model sees the task. Freehand returns those decisions to the model: a ~200-word descriptive runtime prompt, a single bash tool, conversation history as an editable native-format file the model can prune or reorganize, and a meter for context, cost, and time.

Across five domains and three frontier model families it outscores each model's first-party harness (Codex, Claude Code, Gemini CLI) in all 11 settings by 5.1 points on average at 49% lower cost and runs fastest. With weaker models the first-party cages win again.

Contrast: presets that help weaker models are not the same as cages that limit frontier models. As capability rises, the best harness is the one that decides the least.

Sources: arXiv:2612.02442 (1 Dec 2026), GitHub https://github.com/microsoft/FreeHand, project page https://microsoft.github.io/FreeHand/.

Heat: 5.

Lab: wrap a frontier model with a Freehand-style shell + editable transcript + cost meter and compare task score, token cost, and wall time against a conventional multi-tool harness on the same short coding or multi-step research task.
