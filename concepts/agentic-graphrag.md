# agentic-graphrag

Static GraphRAG typically issues a single Cypher (or equivalent) query against a knowledge graph of domain facts and dumps the result into context. Agentic GraphRAG lets the agent navigate the graph step by step while the graph itself evolves into a living Context Graph that retains institutional and temporal memory.

Six practitioner patterns (Partha Sarkar):

1. Operational Memory Graph — precedents, policy waivers, and exceptions become nodes with their conditions.
2. Agentic Execution Memory — tool calls, errors, and successful trajectories are recorded so agents can prune known dead ends.
3. User Context Graph — roles, projects, and constraints carry across sessions; only the relevant branch is retrieved.
4. Self-Enriching Topology — resolved incidents add symptoms, root causes, resolving teams, and affected users to the application graph.
5. Hierarchical Multi-Scale GraphRAG — agents zoom from community summaries down to atomic facts and back.
6. Adaptive Multi-Hop Retrieval — a Reason-Act-Observe loop checks each hop and backtracks at dead ends.

Contrast: a passive knowledge graph queried once is not the same as an agent-navigated operational memory that remembers decisions and failures. Each pattern carries trade-offs (latency, access control, summary freshness, runaway loops).

Sources: Towards Data Science “A practitioner’s guide to 6 agentic GraphRAG patterns” (Partha Sarkar), Year of the Graph X thread (4 Dec 2026).

Heat: 4.

Lab: take one pattern (e.g., Agentic Execution Memory or Operational Memory Graph), instrument a small agent to write its tool outcomes and exceptions into a graph store, then measure whether subsequent runs on the same task family avoid previously failed paths and reduce tokens versus a pure vector or one-shot GraphRAG baseline.
