# Neptune Graph Sessions

Scale-to-zero, per-agent/user graphs on Neptune Analytics.

AWS launched Neptune Graph Sessions on 27 Nov 2026 as a compute mode designed for agents. Each agent, user, or task can own a small graph that starts at 4 s-NCU or 8 s-NCU of working memory, grows up to twice that size with built-in headroom, is billed only for the memory actually used, and automatically scales to zero after 15 minutes of idle while retaining its data (resumes in seconds on the next query). Queried with openCypher; created via console, CLI, or SDK.

Explicit targets: GraphRAG assistants, AI agents, and per-user analytics where graph size is hard to predict in advance.

Contrast: a provisioned Neptune Analytics graph with a 16 m-NCU minimum is not the same as an idle-scaled session graph that removes the fixed-cost barrier for short, bursty agent workloads.

Sources: AWS what's-new announcement (2026-11-27), vinish.dev write-up, daily.dev summary, independent Japanese notes.

Heat: 4.

Lab: create a Graph Sessions graph, load a small entity-relationship set for a toy GraphRAG agent, run a few openCypher queries, leave it idle past 15 minutes, then measure resume latency and confirm data survival versus a provisioned baseline.
