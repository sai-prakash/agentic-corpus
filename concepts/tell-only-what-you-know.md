# Tell Only What You Know

**Definition.** A principle and empirical finding for agent harnesses: when a tool call is interrupted (timeout, crash, user stop), the harness must retain the started-call record in history and report only what it knows—no more, no less. Mapping an interruption to “action failed” or dropping the call causes the model to re-execute side-effectful actions.

**Contrast.** Reporting “outcome unknown, check state first” is not asserting failure and is not erasing the call from history.

**Evidence.** arXiv:2612.46686 (29 Dec 2026). HarnessCheck testbed evaluated 15 coding-agent harnesses across 226 interruption scenarios; 144 violations, mostly overstating knowledge. Models re-executed side-effectful actions in 203 of 315 baseline runs (64.4%). A minimal fix that preserves started-call records and emits explicit unknown-outcome messages reduced duplicates to 11 of 314 (3.5%). Heat 4. Updated 2026-12-31.

Sources: https://arxiv.org/abs/2612.46686

Publish angle: add a pre-invocation journal entry and “outcome unknown” recovery path to an existing coding harness; replay interruption scenarios and count duplicate side-effect executions.
