# Frames prompt-cache context

**Definition.** A named, versioned, byte-stable prompt prefix (declared by the user in a FRAME.md) that owns a sharing and lifetime policy, a per-call cost and reset ledger, and a replay evaluation. It is the third category of agent context, beside Memory (what the agent knows) and Skills (how it works).

**Contrast.** A Frame that governs cache residency and cost is not Memory and is not a Skill. Hit-rate dashboards are not cost accounting.

**Evidence.** Bing Dai and Junlin Liu, arXiv:2612.25352 (submitted 15 Dec 2026). On 206,753 production calls, cache writes were 9.3% of prompt tokens yet 54–68% of input spend. A project Frame raised first-call cache reads from 16.3% to 72.9% (−61% first-call cost) in one reported experiment. Heat 4. Updated 2026-12-21.

Sources: https://arxiv.org/abs/2612.25352, https://x.com/rohanpaul_ai/status/2134823669188731293.

Publish angle: add a FRAME.md and a simple cost ledger to an existing agent loop; measure first-call cache-read fraction and total input spend before and after.
