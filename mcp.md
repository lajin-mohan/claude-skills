---
name: mcp
description: Build a high-quality MCP (Model Context Protocol) server
---

Build a well-designed MCP server that enables Claude to interact with an external service or API.

**What to build:** $ARGUMENTS

**Four-phase process:**

**Phase 1 — Research & Plan**
- Study the target service API thoroughly
- Balance comprehensive endpoint coverage with focused workflow tools
- Choose TypeScript (recommended for SDK quality and AI compatibility)
- Review modelcontextprotocol.io documentation

**Phase 2 — Implement**
- Consistent tool naming: `service_action` format (e.g. `github_create_issue`, `github_list_repos`)
- Proper input/output schemas with full type coverage
- Include annotations: `readOnlyHint`, `destructiveHint` etc.
- Error messages must guide the agent toward solutions with specific next steps

**Phase 3 — Review & Test**
- Eliminate duplication, verify type coverage
- Test using MCP Inspector
- Consistent error handling throughout

**Phase 4 — Evaluate**
- Create 10 complex, realistic, independent test questions
- Questions must be read-only and verifiable
- Output results in XML format

**Output schema:** Define `outputSchema` and use `structuredContent` for better client integration.
