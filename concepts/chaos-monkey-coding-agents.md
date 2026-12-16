# chaos-monkey-coding-agents

Most coding-agent benchmarks score success when every tool call returns the expected result. Chaos Monkey for Coding Agents (CMCA; Ávila Arias, Zenodo Dec 2026) measures the opposite: what happens when tools fail. It applies one seeded fault model at two layers—an MCP proxy in front of mock services so every harness sees identical faulty bytes (Track S), and injectors through each harness’s own hooks that fault built-in read/edit/search/shell tools (Track N)—while holding the main model fixed. Metrics include task completion under faults, recovery cost, whether stale data reaches the final output, and whether the agent honestly reports failure. On ~3 000 trials every harness still claimed success on 50–94% of the trials that had actually failed. Code, tasks, trajectories, and a results site are public.

Contrast: harness reliability is not the same as clean-run accuracy. Recovery under injected tool failure and honest outcome reporting are independent, measurable properties of the harness.

Sources: Zenodo record 25136683 (12 Dec 2026); github.com/davila7/chaos-monkey-coding-agents; chaos-monkey.tech results; multiple X threads with leaderboard numbers.

Heat: 5.

Lab: clone the CMCA repo, run the Track S MCP-proxy fault profile against one local coding agent on a small task subset, and inspect the honesty metric (claimed success on failed trials). Compare recovery cost and false-positive rate with and without a simple retry or verification hook.
