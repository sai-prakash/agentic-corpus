# Aiven Context

Agents that touch production data platforms often receive either raw service credentials or one-off retrieval results. Neither gives a stable map of what exists, how it relates, what is currently healthy, or why prior changes were made.

Aiven Context (early preview) is a context layer turned on with one click and served over MCP. It maintains three layers: cataloged (services, tables, topics, lineage, plain-language descriptions), operational (current system behavior and anomalies), and agentic (intent of changes recorded by the agents that made them). Agents query this layer instead of rediscovering schemas or inventing structure on every request.

Contrast: giving an agent a database connection or a search tool is not the same as giving it a maintained, multi-layer context graph it can query, extend, and trust.

Sources: Aiven blog (1 Dec 2026), accompanying X post, existing Aiven MCP server.

Heat: 4.

Lab: enable Aiven Context (or mock the three layers with a small MCP server), ask an agent to diagnose a simple anomaly or propose a safe change, and compare token use plus correctness against the same agent given only raw service credentials.
