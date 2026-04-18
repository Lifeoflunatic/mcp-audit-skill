---
description: "Run MCP protocol compliance tests — 39 tests across protocol, tools, resources, prompts, edge cases, and security."
---

Invoke the mcp-audit skill in Testing mode only. Find all MCP server configurations and run 39 protocol compliance tests:

- 10 Protocol tests (initialize, ping, methods, JSON-RPC)
- 7 Tool tests (schemas, validation, error handling)
- 5 Resource tests (URIs, MIME types, content retrieval)
- 4 Prompt tests (names, descriptions, rendering)
- 7 Edge case tests (null, oversized, malformed, UTF-8)
- 6 Security tests (injection, auth, info leakage)

Output test results as PASS/FAIL with details for each failing test.
