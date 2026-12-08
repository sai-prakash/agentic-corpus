# interoperable-context

On 7 December 2026 OpenAI, Microsoft, Nvidia and Notion published a public letter and opened a working group under the name Interoperable Context. The letter commits the signatories to expand support for standards that let a knowledge base, plugins, skills, instructions, and documents created for one agent be reused by another. Named foundations are MCP, AGENTS.md, Agent Skills and Agent Plugins. Where a standard already exists they will adopt and extend it; where none exists they will develop one together. The same letter explicitly carves out conversation histories, memories, personalization and other internal states, which “may reasonably” stay private inside an agent or host platform, plus proprietary model and system information.

Ivan Zhao’s announcement: “Customers’ context belongs to customers, and it should work across every model and every agent.” Multiple independent write-ups (The Verge coverage, AI Holics, CellCog, i10X, etc.) confirm the same scope and the same exclusion.

Contrast: a consortium pledge that leaves memory and chat history locked inside each platform is not the same as file-over-app ownership. As kepano replied the same day, real interoperability already exists in plain text, Markdown, JSON, CSV and SQLite that any agent can read offline with no account and no permission. Standards-mediated portability of skills is useful; it is still permissioned access if the files never leave the vendor’s store.

Sources: letter at interoperable-context.org (7 Dec 2026); Ivan Zhao X post; kepano counter-post; multiple news reports 7–8 Dec.

Heat: 4.

Lab: take a single Agent Skills directory, expose it via an MCP server, point two different coding agents at it, and measure which pieces (instructions, scripts, knowledge-base fragments) transfer cleanly versus which still require private platform state. Document the gap the letter left open.