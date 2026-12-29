# ACDC agentic GraphRAG for design

**Definition.** A multi-agent LLM framework that uses the House of Quality to explicitly map partly qualitative stakeholder requirements to quantitative design variables, retrieving supporting knowledge from a domain knowledge graph and aircraft reference library.

**Contrast.** Domain-specific multi-agent + structured requirement-to-design with KG retrieval is not generic corpus GraphRAG or single-agent retrieval.

**Evidence.** arXiv:2612.40937 (24 Dec 2026, Ra et al.). Anonymized leave-one-out evaluation on aircraft families; median prediction error 9.6% on in-distribution cases, competitive with data-driven baselines and better than some classic methods. Heat 4. Updated 2026-12-29.

Sources: https://arxiv.org/abs/2612.40937

Publish angle: adapt the HoQ multi-agent + KG pattern to a smaller engineering domain you already have requirements and a KG for, and measure requirement-to-parameter accuracy.