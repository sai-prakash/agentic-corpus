# semi-design-skills

Most coding agents invent component APIs or guess from partial docs. Semi Design (ByteDance/DouyinFE) ships an official MCP server and Skills pack alongside the component library itself. The MCP (`@douyinfe/semi-mcp`) exposes tools that return component documentation, source file lists, and function implementations, with optional version pinning. The Skills encode the workflow (query docs → inspect source → generate → browser-verify) and the non-obvious practices (correct imports, theme tokens, React 19 notes, when to extend instead of prop-hack).

Contrast: a design-system MCP + Skills package is not a generic tool list or a prompt that says "use Semi." It gives the agent a precise, versioned, source-backed interface to a production design system that already powers large internal platforms, so generated UI stays inside the real contracts instead of hallucinating them.

Sources: https://github.com/DouyinFE/semi-design (ecosystem/semi-ui-skills, MCP package); https://semi.design/en-US/start/mcp-skills; X discussion (11–12 Dec 2026) of shipping the Douyin design system to Claude Code / Codex.

Heat: 5.

Lab: configure the Semi MCP in a coding agent, ask it to generate a small dashboard page (table + form + dark-mode toggle) that uses only documented Semi components, then verify the generated code against the MCP-returned source snippets. Measure how many invented props or wrong import paths appear versus a baseline that has only the public docs in context.
