# acumen skill optimization

**Definition.** Framework for developing and optimizing package-specific agent skills through iterative quantitative evaluation across agent models. It measures task success, skill loading and execution cost, refines instructions from failure feedback (optionally with wiki-style memory), selects the best version on validation tasks and evaluates on held-out tests, producing skills that can be distributed with the package.

**Contrast.** Skills that improve reliability across models are not single-prompt dumps of package knowledge that fail to beat a no-skill baseline; they are the result of iterative evaluation and refinement.

**Evidence.** Badia-i-Mompel et al., arXiv:2612.27552 (submitted 16 Dec 2026). Skills optimized with Claude Fable 5.1 raised mean held-out success across seven models from 54% to 93% and loading rate from 45% to 85% without raising mean cost per run. Available via pip install acumen and https://github.com/scverse/acumen. Heat 4. Updated 2026-12-20.

Sources: https://arxiv.org/abs/2612.27552, https://github.com/scverse/acumen, https://pypi.org/project/acumen/.

Publish angle: run the acumen loop on a small Python package with a handful of tasks, compare optimized skill success and loading rates against a single-prompt baseline across two agent models.
