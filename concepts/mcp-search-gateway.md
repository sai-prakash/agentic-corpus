# MCP search gateway

Native model search (or per-agent search integrations) couples retrieval to a specific provider, pricing model, and context window. Results are hard to cache or share across agents, and every query pays the full provider rate.

A shared MCP-compatible gateway (DoorDash DSG is the clearest production example) exposes one search tool. Behind it sit exact and semantic caches, provider fallbacks, normalization, and operational controls. Agents and models stay interchangeable; the gateway handles cost and reliability. DoorDash reported >98% reduction in search-provider cost while holding accuracy on production query-understanding workloads.

Contrast: embedding search inside the model API or inside each agent is not the same as a platform gateway that every agent calls once.

Sources: DoorDash engineering blog (Decoupled Search Grounding, 29 Oct 2026), InfoQ coverage (30 Nov 2026), independent X notes.

Heat: 4.

Lab: route the same set of search queries through native model search and through a thin MCP gateway with a simple cache + one external provider; measure cost, latency, and answer accuracy.
