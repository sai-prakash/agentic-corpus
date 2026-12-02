# git-harness

Production coding-agent harnesses routinely reimplement five subsets of version control as separate stores: tree-structured session logs, pre-edit file checkpoints, context compaction records, subagent worktrees, and memory/skills folders. Because these live in disconnected logs and mutable directories, rewinding files desynchronizes conversation history and rewriting prefixes invalidates KV caches.

git-harness is a zero-dependency, Git-native coding agent harness that maps all five onto Git’s content-addressed object model and plumbing. Every turn, workspace snapshot, offloaded tool output, and subagent branch becomes an immutable Git object in an isolated namespace; the user’s normal branches and `git status` remain untouched. The design gives atomic conversation-and-code rewind, append-only prompt prefixes, exact cold recall of compacted history, and single-file Git bundle reproducibility.

Contrast: reinventing five disconnected version-control subsystems is not the same as storing every harness artifact as a native Git object in one store.

Sources: arXiv:2611.40368 (30 Nov 2026), GitHub repo https://github.com/HJSang/git-harness.

Heat: 5.

Lab: clone the repo, run a short coding task (or a Terminal-Bench subset) with checkpointing enabled, force a rewind mid-task, then export a session bundle; verify that both conversation history and workspace files restore consistently and that the bundle is a valid Git bundle.
