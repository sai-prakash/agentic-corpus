# Model-driven context

Agent harnesses typically decide when to compact (summarize) the history once the context window fills. The alternative is model-driven context management: the model itself chooses when and what to compact through a dedicated context API, with original records archived so they can be retrieved later.

In NVIDIA’s open-source NOOA harness this produced higher accuracy and better token efficiency at tight budgets on document research and machine-learning engineering tasks. Models vary widely in how often and how aggressively they use the API. Serving-side KV-cache reuse of the unchanged suffix after an edit can reduce prefill compute without accuracy loss.

Contrast: a harness that always triggers a summary at a fixed threshold is not the same as giving the model an explicit API to select, fold, or restore parts of its own history.

Sources: arXiv:2611.34147 (NVIDIA, 25 Nov 2026), github.com/nvidia-nemo/labs-OO-Agents, independent X notes and coverage.

Heat: 4.

Lab: take a long multi-document QA set with a tight token budget; run one condition with fixed harness compaction and one with a model-accessible compact/restore API (or NOOA); report accuracy and input tokens.
