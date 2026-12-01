# Code-mode MCP

Classic MCP exposes one tool definition per operation. For large APIs this consumes tens or hundreds of thousands of tokens before any work begins, and intermediate results must re-enter the context for the next call.

Code mode instead gives the model a small number of tools (often search + execute, or a single code tool) and a typed representation of the underlying API or MCP servers. The model writes short code that discovers, composes, and filters; the code runs in a sandbox and only the final result returns to the model. Cloudflare demonstrated this for their full API (~2,500 endpoints) at roughly 1,000 tokens. Anthropic has published a related pattern of code execution with MCP.

Contrast: loading every tool schema into the prompt is not the same as letting the model write a program that calls only what it needs and filters before the result re-enters context.

Sources: Cloudflare blog (Code Mode), Cloudflare Agents docs, X threads citing the 150k-to-2k token reduction, Anthropic code-execution-with-MCP notes.

Heat: 4.

Lab: wrap a multi-tool MCP server (or OpenAPI spec) with a code-mode layer; run the same multi-step task with native tools vs code mode; report context tokens on the first turn and final accuracy.
