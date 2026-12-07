# grasp

Skill ecosystems matured, yet benchmarks show that more skills do not help monotonically; focused sets of two or three often beat comprehensive documentation. The bottleneck moved from availability to orchestration. GraSP inserts a compilation layer between retrieval and execution: it turns a flat retrieved skill set into a task-specific typed directed acyclic graph whose edges encode precondition-effect, data, and ordering dependencies. Execution is verified at each node; five typed repair operators confine recovery to the affected subgraph, reducing replanning complexity. No per-task graph annotations are required.

Across ALFWorld, ScienceWorld, WebShop, and InterCode with eight backbones it records the highest mean score in every one of 48 model-split combinations, gaining up to 19 points and cutting environment steps by up to 41%. It is deployed in a production agent system serving more than 10,000 daily active users.

Contrast: dumping skills into a prompt or executing them as an unordered list is not the same as compiling them into an executable causal graph with local verification and repair.

Sources: arXiv:2604.17870 (Tencent, Apr 2026, updated discussions Dec), production deployment note in the paper.

Heat: 4.

Lab: take a small skill library, implement a compiler that emits a typed DAG with precondition-effect edges, execute with node verification, and measure success rate and steps against flat skill prompting on a short ALFWorld-style task.
