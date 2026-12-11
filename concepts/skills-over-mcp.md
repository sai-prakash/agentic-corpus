# skills-over-mcp

MCP servers can publish Agent Skills next to their tools. A skill is a folder containing SKILL.md (YAML frontmatter + Markdown instructions, plus optional scripts and references). The client lists skills, loads one only when the task matches, and the server owns the version. Claude enabled the extension (SEP-2640, `io.modelcontextprotocol/skills`) as public beta on 24 November 2026; it is on by default for Pro/Max/Ultra and available to Team once an admin enables it. Postman shipped the same capability on 10 December, including login-based personalization of which skills a user receives. Examples already shipping include Shopify (store design end-to-end), HubSpot (onboarding) and Atlassian (organizational context).

Contrast: a skill is procedural knowledge (the recipe), not connectivity (the kitchen). Tool descriptions say what a server can do; they do not encode multi-step workflows or team-specific practice. Shipping the playbook through the same MCP channel is not the same as dropping a local skills folder onto every laptop. Progressive disclosure stays: the skill is not forced into every context window.

Sources: Anthropic, “MCP servers can now ship skills, run tasks, and more with Claude,” 24 Nov 2026; Claude changelog and Claude Code docs on Skills over MCP; Postman announcement of Skills over MCP (Ruben Casas / @Infoxicador, 10 Dec 2026); Kipt and OpenTools guides summarizing the extension; X discussion of the Postman ship and of Skills as “procedure docs” versus tool “manuals.”

Heat: 5.

Lab: implement a tiny MCP server (FastMCP or equivalent) that exposes one simple tool (e.g. “list files in a directory”) and one SKILL.md that walks through a three-step workflow using that tool. Connect it in Claude Code or another client that supports the extension. Verify the skill is not loaded until the matching request arrives, then change the SKILL.md on the server and confirm the next session sees the update without any client-side copy. Measure context tokens with and without the skill present.
