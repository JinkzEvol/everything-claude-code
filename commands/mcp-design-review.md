---
description: Review an MCP tool or MCP server design using the mcp-tool-designer skill. Surface protocol, transport, auth, schema, and deployment assumptions before implementation or release.
---

# MCP Design Review

Use the `mcp-tool-designer` skill first.

Review the target MCP tool, server, or endpoint design and produce a short-form checklist result that is useful before implementation, before deployment, or during debugging.

## What This Command Does

1. Loads the MCP design-review workflow from `mcp-tool-designer`
2. Builds an explicit assumption register
3. Checks protocol and transport choices
4. Checks auth, route, and notification handling
5. Checks backing schema and environment drift risks
6. Defines the minimum verification plan using a real MCP SDK client

## Required Output

Return these sections in order:

### 1. Scope
- What is being reviewed
- Intended client transport
- Target environment

### 2. Assumption Register
- Protocol assumptions
- Transport assumptions
- Auth assumptions
- Schema assumptions

### 3. Checklist
- `PASS`, `WARN`, or `BLOCK` for each line item:
  - canonical endpoint path verified
  - supported transport verified
  - initialize lifecycle verified
  - notification handling defined
  - malformed JSON behavior defined
  - auth header or token behavior defined
  - backing schema verified
  - staging compatibility checked
  - local tests planned or present
  - real SDK smoke test planned or present

### 4. Findings
- Highest-risk gaps first
- Concrete fixes, not general advice

### 5. Minimum Verification Plan
- Exact tests or smoke checks required before approval

## Example Checklist Output

```markdown
### Checklist
- PASS: canonical endpoint path verified
- WARN: notification handling defined in docs but not covered by a deployed SDK smoke test
- BLOCK: backing schema field names assumed from a profile table without migration verification
```

## When to Use

Use `/mcp-design-review` when:

- designing a new MCP tool
- reviewing a remote MCP server
- changing MCP transport or auth
- debugging initialize or notification behavior
- validating an MCP endpoint before release

## Related Assets

- Skill: `skills/mcp-tool-designer/SKILL.md`
- Related skill: `skills/mcp-server-patterns/SKILL.md`
- Related command: `/docs` for current MCP documentation lookup
