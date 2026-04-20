# Verification Command

Run comprehensive verification on current codebase state. Extends beyond "does this exist?" to prove things actually work: can this compile? can this route? does every reference resolve to a real implementation?

## Instructions

Execute verification in this exact order. Each gate is BLOCKING — if it fails, report and STOP.

### Gate 1: Typecheck (BLOCKING)

```bash
npm run typecheck        # or npx tsc --noEmit
```

- If it fails, report errors with file:line and STOP
- In monorepos, also check: `npx tsc --noEmit -p tests/tsconfig.json`
- **This gate catches workspace refs, tsconfig wiring, and type errors**

### Gate 2: Tests Execute (BLOCKING)

```bash
npm run test
```

- Tests must compile AND run (not just exist as files)
- Report: pass count, fail count, coverage %
- **File presence alone does not satisfy this gate** — tests must execute

### Gate 3: Routing Completeness (BLOCKING for Workers/API projects)

For every declared worker or API route:

| Worker/Route | Trigger Configured? | Handler Exists? | Status |
|-------------|--------------------|-----------------|---------| 
| `ingest-worker` | wrangler.toml cron | `fetch()` handler | PASS |
| `outbox-worker` | queue consumer | `queue()` handler | PASS |
| `orphan-worker` | nothing | nothing | **FAIL — orphan** |

- Verify: every worker in `wrangler.toml` / `workers/` has a real invocation path
- Verify: every route handler has a matching trigger (cron, queue, HTTP)
- Flag orphan workers (workers with no trigger)

### Gate 4: Artifact Existence (BLOCKING for phased projects)

For every declared deliverable in the phase plan:

| Artifact | Status | Evidence |
|----------|--------|----------|
| Migration `001_base_tables.sql` | EXISTS | `supabase/migrations/001_base_tables.sql` |
| Worker `ingest-worker` | EXISTS + COMPILES | `workers/ingest-worker/src/index.ts` passes typecheck |
| Test `ingest.test.ts` | EXISTS + RUNS | `tests/workers/ingest.test.ts` — 12 pass, 0 fail |
| Outbox semantics | **MISSING** | No outbox implementation found | 

- **EXISTS** = file present
- **EXISTS + COMPILES** = file present AND passes typecheck
- **EXISTS + RUNS** = file present AND tests execute with results

### Gate 5: Phase Gate Evidence (for phased projects)

Check if phase transition artifacts exist:
- P0 register: are there open P0 issues? List them.
- Build constitution compliance: does the code follow declared patterns?
- Spec coverage: are all spec requirements traceable to implementation?

### Gate 6: Standard Checks (NON-BLOCKING)

- Lint: Run linter, report warnings
- Console.log audit: search for console.log in source files
- Git status: uncommitted changes, files modified since last commit
- Secrets scan: check for hardcoded API keys/tokens

## Output

```
VERIFICATION: [PASS/FAIL]

Gate 1 — Typecheck:     [PASS/FAIL — X errors]
Gate 2 — Tests Execute: [PASS/FAIL — X/Y passed, Z% coverage]
Gate 3 — Routing:       [PASS/FAIL — X workers verified, Y orphans]
Gate 4 — Artifacts:     [PASS/FAIL — X/Y deliverables confirmed]
Gate 5 — Phase Gate:    [PASS/FAIL — X open P0s]
Gate 6 — Standards:     [X lint issues, Y console.logs]

BLOCKING FAILURES:
- {gate}: {specific failure with file:line}

Ready for phase transition: [YES/NO]
Ready for PR: [YES/NO]

Recommended next action:
- {specific fix or agent to invoke}
```

## Arguments

$ARGUMENTS can be:
- `quick` — Only Gate 1 (typecheck) + Gate 2 (tests execute)
- `full` — All gates (default)
- `pre-commit` — Gates 1-2 + Gate 6 (standards)
- `pre-pr` — Gates 1-4 + security scan
- `phase-gate` — Gates 1-5 (full phase transition readiness; recommend `@phase-implementation-assess` afterward)

## Decision Rules

- ANY of Gates 1-4 FAIL → **BLOCKED** (no PR, no phase transition)
- Gate 5 FAIL → **WARNING** (flag for assess agent review)
- Gate 6 issues → **INFO** (fix when possible, not blocking)

## CCP Integration

After a successful `full` or `phase-gate` verify, recommend:
```
Run @phase-implementation-assess for formal phase gate review
```
