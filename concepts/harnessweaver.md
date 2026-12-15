# harnessweaver

Continual self-improvement of agents has been limited to either updating model weights or hand-editing a fixed harness. HarnessWeaver (Zhang et al., arXiv:2612.16328, 10 Dec 2026) keeps both the backbone and the individual harness components frozen at inference time and instead learns which combination to use. A Weaver consults accumulated evidence to route an executor and a compatible set of components from a typed Living Pool. Between rounds it proposes model-only, harness-only, or joint revisions and admits only those that pass execution-based validation.

Contrast: self-improvement is not “train the model” or “edit the harness.” Accumulated failure evidence can select and compose both the executor and the surrounding control surface, with persistent updates gated by measured success.

Sources: arXiv:2612.16328 (10 Dec 2026); X note summarizing the first-encounter lift (14 Dec).

Heat: 4.

Lab: no public code yet. A minimal version can maintain a pool of prompt fragments, tool subsets, and memory strategies; on each new task select a combination, run it, and keep the combination only if validation success rises. Track first-encounter versus within-batch gains.
