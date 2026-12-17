# gemini-chrome-skills

Gemini in Chrome now treats skills as portable packages rather than browser-only prompts. Starting with the gradual rollout in Chrome 157 and the 10 Dec 2026 updates, a skill is a folder containing SKILL.md (required name and description plus instructions) and optional reference files (PDF, CSV, TXT, Markdown, HTML). Progressive disclosure keeps context small: the model first sees only name and description, loads the full SKILL.md on relevance, and pulls reference files only when the instructions need them. Users can build a skill by describing it in chat, import or export the same SKILL.md used by other agents, and toggle automatic application per skill (manual slash or plus still works; sensitive actions require confirmation). Up to 100 skills may be active; executable scripts are rejected. The format is the open Agent Skills standard.

Contrast: a browser skill is not a captive prompt. It is the same progressive-disclosure package a coding agent already loads, so a checklist or style guide written once travels.

Sources: Google blog on Gemini in Chrome skills (10 Dec 2026); Chrome for Developers post on SKILL.md support; ChromiumDev announcement on X (16 Dec).

Heat: 4.

Lab: write a small SKILL.md that audits a page against a short checklist, export it from Chrome, load the identical folder into a coding agent that supports the standard, and confirm both runtimes discover it via name/description only and load the rest on demand.
