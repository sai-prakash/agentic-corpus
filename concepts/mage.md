# mage

Self-evolving agents normally carry cross-iteration knowledge as natural-language feedback, flat episodic memory, or implicit reward signals. None of these cleanly support a frozen weak backbone at inference time. MAGE externalizes the learning into a four-subgraph co-evolutionary knowledge graph (capabilities, tasks, experience, environment). The experience subgraph stores both teacher-written failure corrections and the learner’s own correct reasoning traces; these are retrieved as task-conditioned guidance for a frozen execution model. A task-level search bandit and a skill-level routing bandit update from the same reward stream while the backbone remains unchanged.

The design supports stable improvement of the retrieval substrate. Across nine benchmarks spanning math, multi-hop QA, FinQA, MedQA, Crafter, and WebShop it outperforms prompt-based frozen-backbone baselines. Code: https://github.com/RuiyiYang01/mage-alg. NeurIPS 2026 poster.

Contrast: verbal feedback or a flat memory buffer is not the same as a structured, append-only co-evolutionary graph that a frozen model can retrieve from.

Sources: arXiv:2605.10064 (v4 3 Dec 2026), GitHub RuiyiYang01/mage-alg.

Heat: 4.

Lab: implement a minimal four-subgraph store (capabilities, tasks, experience, environment), retrieve from the experience subgraph as few-shot guidance for a frozen model, and measure improvement over pure prompt feedback on a short reasoning or tool-use loop.
