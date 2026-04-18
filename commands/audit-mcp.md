---
description: "Run a full MCP infrastructure audit — governance, testing, and health checks on all detected MCP servers."
---

Invoke the mcp-audit skill. Detect all MCP servers configured in this environment, then run a full audit:

1. First, find MCP configurations (check ~/.claude/claude_desktop_config.json, .mcp.json, .cursor/mcp.json, .vscode/mcp.json)
2. Run governance audit (30 rules across 5 categories)
3. Run protocol compliance tests (39 tests across 6 suites)
4. Run health checks (connectivity, latency, availability)
5. Generate a comprehensive markdown report with scores, findings, and prioritized remediation steps

Present the results in a clear, actionable format.
