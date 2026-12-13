# compass-rag

Multi-turn GraphRAG usually leaves evidence from earlier turns implicit inside the growing context window and adapts retrieval only weakly to evolving needs. CompassRAG (Guo et al., arXiv:2612.14996) maintains a Dynamic Evidence Graph (DEG): answer-relevant facts are recorded as source-linked triples that form an explicit, traceable working memory across turns. A separate query-aware relation graph is built over the corpus; edge weights are conditioned on the current query and guided by the DEG so the next hop prioritizes edges relevant to the evidence currently being sought. Memory folding at three intensities (weak / medium / heavy) compresses prior observations while the DEG retains the distilled evidence.

Contrast: a multi-turn GraphRAG system is not the same as "keep appending retrieved passages." The DEG is a first-class, source-grounded structure that both remembers and steers; folding shows that raw history can be compressed with little loss once the evidence graph exists.

Sources: arXiv:2612.14996 (9 Dec 2026); https://github.com/YucanGuo/CompassRAG (code with agent.py, evidence_graph.py, relation_graph.py, reasoner.py).

Heat: 5.

Lab: clone the repo, run a 3–4 turn multi-hop question on a small corpus, dump the DEG after each turn, and measure how many source-linked triples survive heavy folding versus the number of raw passages that would have been kept. Compare end-to-end accuracy and token use against a baseline that simply concatenates previous retrievals.
