---
name: mcp-tool-designer
description: >-
  Build, review, or debug MCP tools and remote MCP servers with assumption-driven design.
  TRIGGER when: the user wants to design or review an MCP tool, validate MCP server architecture,
  debug initialize or notification handling, compare Streamable HTTP vs SSE, check auth or header shape,
  verify schema mapping, prevent schema drift, plan staging compatibility, or prove an MCP endpoint is ready
  with a real SDK smoke test.
  DO NOT TRIGGER when: the task is a general backend API review, non-MCP protocol design, or ordinary code review
  that does not involve the Model Context Protocol.
origin: ECC
---

# MCP Tool Designer

Use this skill when creating or reviewing MCP tools so protocol, transport, schema, and deployment assumptions are checked explicitly before implementation is treated as complete.

Verify current behavior against authoritative sources when needed:

- Context7 query-docs for "MCP" when available
- MCP best practices: https://modelcontextprotocol.info/docs/best-practices/
- Current protocol and SDK docs: https://modelcontextprotocol.io

If local code, runtime behavior, and docs disagree, resolve the mismatch explicitly. Do not keep coding on top of an unverified assumption.

## Core Principles

**1. Keep scope narrow.**

Each MCP server should have one clear purpose, and each tool should do one well-defined job. Avoid mega-servers that mix unrelated domains unless there is a strong reason and clear boundaries.

**2. Validate with a real MCP client, not only raw HTTP.**

A handcrafted JSON-RPC POST that reaches `tools/call` does not prove the server works. A real client must succeed through the actual lifecycle:

1. `initialize`
2. `notifications/initialized`
3. `listTools`
4. `callTool`

If you only test raw POST requests, you can miss notification handling bugs, transport mismatches, and SDK-specific expectations.

**3. Make protocol assumptions explicit before implementation.**

Before designing tools, write down the answers to these questions:

- Which transport is supported: stdio, Streamable HTTP, legacy SSE, or more than one?
- What exact endpoint path is canonical?
- Which methods are supported on that path?
- How is auth passed: bearer token, API key header, OAuth, or session cookie?
- What must happen for notification-only messages that do not expect a response body?
- What should malformed JSON return?

Unwritten assumptions here become production bugs.

**4. Never assume backing-schema field names.**

Before naming tool output fields or writing queries:

- Inspect the real table, view, or API shape.
- Check migrations, generated types, and derived tables separately.
- Confirm whether the tool is reading a source table, a denormalized view, or an enrichment profile.

Common failure mode: a tool queries a derived table as if it were the source table and assumes fields like `title`, `company_name`, or `publish_date` exist when the real schema uses different names.

**5. Treat environment drift as a design concern.**

Staging often lags local migrations. Tool design must account for that reality.

Choose one explicitly:

- Hard gate deploys on required migrations.
- Add backwards-compatible fallbacks for known transitional schemas.

Do not silently assume every environment has the newest columns.

**6. Apply defense in depth at the MCP boundary.**

Do not rely on one protective layer. For externally reachable MCP endpoints, combine:

- network or route scoping where possible
- explicit authentication
- authorization or entitlements where needed
- strict input validation
- output sanitization and structured error shaping

**7. Separate canonical tool shape from storage shape.**

Tool outputs should be stable even when source tables are not. Map storage fields into a canonical response envelope rather than leaking raw schema details directly into the MCP contract.

**8. Verify the deployed environment you actually intend to use.**

Passing local tests is necessary, not sufficient. After deployment, run the real SDK smoke test against the exact remote endpoint, auth path, bindings, and database instance that the client will use.

## Design Workflow

### 1. Define the Tool Contract First

For each tool, specify:

- tool name
- one-sentence purpose
- exact input schema
- exact output envelope
- pagination behavior, if any
- error envelope or error semantics
- idempotency and retry expectations

Prefer stable envelopes such as:

```json
{
  "data": {},
  "warnings": [],
  "metadata": {}
}
```

If the tool returns lists, define `total`, `offset`, `limit`, `has_more`, and `next_offset` consistently.

### 2. Build an Assumption Register

Before implementation, list assumptions in four buckets:

- protocol assumptions
- transport assumptions
- auth assumptions
- data-schema assumptions

For each assumption, record how it is verified:

- official docs
- actual code
- migration or schema file
- runtime smoke test

If an assumption cannot be verified, it is still a risk and should be treated as open.

Example format:

| Category | Assumption | How Verified | Status |
|---|---|---|---|
| Protocol | Server supports `notifications/initialized` without a response body | Inspect server lifecycle handling | VERIFIED |
| Transport | Client will use Streamable HTTP | Review client implementation | VERIFIED |
| Auth | Bearer token in `Authorization` header is canonical | Inspect route auth validator | VERIFIED |
| Schema | `title` is sourced from the expected table or view | Check migration or generated type | OPEN |

### 3. Check Data Provenance

For every response field, answer:

- Which table, view, API, or service produces it?
- Is it authoritative or derived?
- Can it be null in real environments?
- Is it present in staging, not just local?

If a tool merges source and enrichment data, design that merge intentionally and define fallback behavior when enrichment is absent.

### 4. Design Failure Paths Before Happy Paths

For each tool or endpoint, specify expected behavior for:

- parse failures
- auth failures
- missing records
- zero-result searches
- missing optional columns
- unimplemented notifications
- unsupported client transport
- upstream timeouts or degraded mode

The server should fail predictably and informatively, not hang or crash.

### 5. Implement Verification in Layers

Use this order:

1. Unit tests for tool logic and schema mapping.
2. Endpoint tests for malformed JSON, auth, and notification handling.
3. Contract tests for tool registration and required files.
4. Real SDK smoke test against the deployed endpoint.
5. One representative live tool call using production-like arguments.

Skipping layer 4 is how transport bugs survive.

## Mandatory Review Checklist

Before calling an MCP tool or server design complete, confirm all of the following.

### Protocol and Transport

- Supported transport is documented and matches the client being used.
- The endpoint path is correct and tested.
- `initialize` succeeds through the official SDK.
- `notifications/initialized` does not hang or crash the server.
- Notification-only requests are handled intentionally.
- Malformed JSON returns a protocol-safe parse failure instead of a platform exception.

### Schema and Data

- Every queried column exists in the real schema.
- Derived profile tables are not being mistaken for raw source tables.
- Output fields are mapped intentionally from authoritative sources.
- Optional enrichment fields have null or fallback behavior.
- Staging schema compatibility has been checked.

### Auth and Environment

- The auth header format is documented and tested.
- Required secrets and bindings are present in the target environment.
- The smoke test uses the same auth style the client will use.
- The deployed environment matches the migration expectations.

### Verification

- Local tests cover protocol edge cases.
- A real SDK client can connect remotely.
- `listTools` succeeds remotely.
- At least one real `callTool` succeeds remotely.
- Results were inspected for semantic correctness, not only HTTP success.

## Red Flags

Stop and re-check design assumptions if any of these happen:

- A raw POST works but the SDK client fails.
- The server crashes on notification-only messages.
- The query uses field names that do not appear in migrations or generated types.
- Staging fails on a column that exists locally.
- The route works for one client transport but not another.
- The tool returns valid JSON syntactically but semantically wrong records.
- Tests only cover direct function calls and never cover the deployed endpoint.

## Patterns That Prevent These Failures

### Canonical mapping layer

Keep tool output mapping in one place. Query storage fields, then translate them into a stable MCP response shape.

### Compatibility fallback

When a new optional column is still rolling out, catch the missing-column error and retry with a smaller select list if safe.

### Explicit notification path

Treat notifications as a first-class protocol case rather than letting them flow through request-response code that expects an `id`.

### Deployed smoke script

Keep a small official-SDK smoke script that performs:

1. connect
2. listTools
3. one representative tool call

Use it after every transport or auth change.

## Anti-Patterns

- Designing tool schemas before inspecting real backing data.
- Assuming local migrations equal staging migrations.
- Treating platform 5xx responses as proof the protocol layer is wrong without checking logs.
- Declaring success after a single handcrafted JSON-RPC request.
- Reusing one table name across source, profile, and view layers without verifying which fields live where.
- Switching client transport classes without confirming the endpoint supports that transport.

## Default Execution Plan

When this skill is used, follow this sequence:

1. Read the official MCP best-practices page and current SDK docs if available.
2. Inspect actual source tables, views, migrations, and generated types.
3. Write down the assumption register.
4. Define the tool contract and canonical output shape.
5. Implement endpoint edge-case handling.
6. Add focused tests for protocol and schema drift.
7. Deploy to the target environment.
8. Verify using the real SDK lifecycle, not only raw HTTP.
