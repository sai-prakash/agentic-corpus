# Penro Loop context self-management

**Definition.** Training-free method that enables the task-executing model to combine task semantics with inference cost and autonomously decide when to organize context, what information to retain, and when to recall original text through a multi-level summary directory. The model thereby manages its own finite context window instead of relying on external unbounded growth or forced compression.

**Contrast.** Model-driven context self-management with on-demand recall is not unbounded history accumulation that drives up cost, nor irreversible compression that risks discarding recoverable details.

**Evidence.** Xiangjin Xie, arXiv:2612.27532 (submitted 16 Dec 2026). Raises multi-turn data-analysis accuracy at 128K from 69.0% to 70.3% while cutting cost 19%; lifts multi-stage software engineering score at 272K from 0.773 to 0.893 while cutting cost 41%; at 1M answers more questions correctly while cutting cost 86–93%; total cost drop of 90% across four primary 1M runs. Code: https://github.com/muzhi-xie/penro-loop. Heat 4. Updated 2026-12-20.

Sources: https://arxiv.org/abs/2612.27532, https://github.com/muzhi-xie/penro-loop.

Publish angle: build a toy multi-level summary directory for a local agent loop on a multi-stage coding task and compare token cost and success against full history and a fixed external summary.
