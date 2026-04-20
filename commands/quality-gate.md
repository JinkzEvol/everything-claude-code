# Quality Gate Command

Binary release-control gate. Blocks phase advancement on compile failure, open P0s, broken async guarantees, missing transition docs, or unexecuted tests.

## Usage

`/quality-gate [path|.] [--phase N] [--strict]`

- default target: current directory (`.`)
- `--phase N`: validate against phase N spec requirements
- `--strict`: fail on warnings where supported

## Pipeline (Hard Gates — Binary Pass/Fail)

Every gate is binary. ONE failure = **NO PHASE ADVANCEMENT**.

### Gate 1: Typecheck (BLOCKING)
```bash
npm run typecheck
```
- Exit 0 = PASS
- Exit non-0 = **FAIL — STOP. No further checks until typecheck passes.**

### Gate 2: Tests Execute (BLOCKING)
```bash
npm run test
```
- All tests pass = PASS
- Any failure = **FAIL — STOP. List failures.**
- Tests that exist but were not executed (e.g., skipped) = **FAIL**

### Gate 3: P0 Blocker Register (BLOCKING)
Check for open P0 issues:
- No open P0s = PASS
- Any P0 with status OPEN or FIX IN PROGRESS = **FAIL — "no phase advancement while P0 is open"**
- Check the assess agent's last P0 register if available

### Gate 4: Async Guarantee Integrity (BLOCKING)
For each cross-system write pattern in the codebase:
- Outbox row in same transaction as business write = PASS
- Direct dual-write without outbox = **FAIL — "broken async guarantee"**
- Idempotency key defined for every queue consumer = PASS
- Missing idempotency = **FAIL**

### Gate 5: Transition Artifacts (BLOCKING)
If `--phase N` is specified:
- Build plan updated with current status = PASS / FAIL
- Exit gates documented with evidence = PASS / FAIL  
- Next-phase assumptions documented = PASS / FAIL
- Missing any = **FAIL — "missing transition artifact"**

### Gate 6: Lint & Format (NON-BLOCKING WARNING)
- Run formatter/linter checks
- Report issues but do not block on style-only problems

## Output Format

```
QUALITY GATE: [PASS / FAIL]

Gate 1 — Typecheck:      [PASS / FAIL: {error count}]
Gate 2 — Tests:          [PASS / FAIL: {N passed, M failed, K skipped}]
Gate 3 — P0 Register:    [PASS / FAIL: {N open P0s}]
Gate 4 — Async Integrity: [PASS / FAIL: {issues found}]
Gate 5 — Transition Docs: [PASS / FAIL / SKIPPED (no --phase)]
Gate 6 — Lint:           [PASS / WARN: {N issues}]

Evidence:
- Typecheck: {command and exit code}
- Tests: {command, pass/fail counts}
- P0s: {list if any open}
- Async: {patterns checked, issues if any}
- Transition: {artifacts found/missing}

Verdict: PHASE ADVANCEMENT [ALLOWED / BLOCKED]
Reason: {if blocked, state the blocking gate(s)}
```

## Decision Rules

- **ANY of Gates 1-5 FAIL** → Verdict is BLOCKED. No exceptions.
- **All Gates 1-5 PASS** → Verdict is ALLOWED (even if Gate 6 has warnings)
- There is no "proceed with conditions" for P0s or compile failures.
- Evidence lines are REQUIRED for every PASS. No evidence = no PASS.

## Integration

After quality gate passes:
- Invoke `@phase-implementation-assess CCP-6 Phase {N}` for full transition assessment
- The quality gate checks mechanical correctness; the assess agent checks spec conformance

## Arguments

$ARGUMENTS:
- `[path|.]` optional target path
- `--phase N` optional phase number for transition artifact checks
- `--strict` optional — fail on warnings
