---
description: "Run MCP server health checks — connectivity, latency, handshake validation, and availability monitoring."
---

Invoke the mcp-audit skill in Health Check mode only. Find all MCP server configurations and check:

- Connectivity (can we reach each server?)
- MCP handshake (does initialize succeed?)
- Latency (response time for ping, target < 200ms)
- Tool availability (all listed tools respond)
- Resource availability (all listed resources accessible)
- Error rate (count of failures in test batch)

Output a health dashboard with status indicators for each server.
