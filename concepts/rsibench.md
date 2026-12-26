# RSIBench: Can AI Agents Improve Their Own Harnesses?

**Definition.** A benchmark that measures whether fixed-weight agents can revise their own open-source harness (Pi, 18 editable modules) over multiple rounds using only training trajectories, inherit accepted revisions, and still improve on held-out tasks. RSI lift is defined as the final held-out score minus the initial held-out score.

**Contrast.** Held-out RSI lift that tests generalization of self-edited harness changes is not training-set score improvement that can mask regression on unseen tasks.

**Evidence.** arXiv:2612.41450 (24 Dec 2026, Zhang et al.) + project site and code (rsigym.org, github.com/AgentExams/RSIBench). Seven models, 100 tasks across four domains; mean held-out lift +3.75 pp; Claude Opus 5 +8.33 pp (only model improving in all domains); GPT-5.5 +0.55 pp overall with a −8.33 pp held-out Science regression. Heat 5. Updated 2026-12-26.

Sources: https://arxiv.org/abs/2612.41450, https://rsigym.org/, https://github.com/AgentExams/RSIBench

Publish angle: run a five-round self-edit on a small verifier-backed coding harness, gate on training evidence, then report the held-out delta versus the starting harness to surface any hidden regression.
