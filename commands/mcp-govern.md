---
description: "Run MCP governance audit — check 30 rules across security, access control, compliance, data governance, and operations."
---

Invoke the mcp-audit skill in Governance mode only. Find all MCP server configurations and audit each server against 30 governance rules:

- 7 Access Control rules (auth, RBAC, tokens, IP allowlists)
- 6 Security rules (TLS, injection, secrets, sandboxing)
- 6 Compliance rules (audit logging, GDPR, version pinning)
- 5 Data Governance rules (PII, classification, encryption)
- 6 Operations rules (health endpoints, rate limiting, monitoring)

Output a compliance score, risk level, and specific remediation steps for each finding.
