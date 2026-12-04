# event-log-memory

Specialized agent memory systems encode and compress past interactions into vectors, graphs, or summaries. An alternative is to keep an immutable event log and let the agent run SQL and full-text search over it at query time.

On major memory benchmarks the log approach matches or beats engineered stores and improves as the model strengthens. Compression loses task-relevant information that the agent can still find directly. Dreaming or wiki consolidation adds little once models are strong enough to query effectively.

Contrast: an engineered memory store that guesses future questions is not the same as deferred compression via agentic search over the original event log.

Sources: Hatchery essay by Arjun Kumar (2 Dec 2026) https://hatchery.build/blog/the-bitter-lesson-for-agent-memory, independent X threads confirming SQL-over-logs results.

Heat: 4.

Lab: instrument a simple agent to append every tool call and observation to a local SQLite event log, expose SQL + FTS tools, then measure recall accuracy and cost versus a vector or summary memory on a multi-session preference or fact-transfer task.
