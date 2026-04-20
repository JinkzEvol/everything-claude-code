---
description: Enforce risk-driven test-driven development. Identify critical contracts FIRST, scaffold interfaces, generate tests for high-risk boundaries, then implement minimal code. Typecheck is a hard gate.
---

# TDD Command

This command invokes the **tdd-guide** agent to enforce test-driven development with risk-driven, contract-critical coverage.

## What This Command Does

1. **Verify Typecheck** - `npm run typecheck` must pass before any test work begins
2. **Identify Critical Contracts** - Produce a contract list mapping spec clauses to must-pass tests
3. **Scaffold Interfaces** - Define types/interfaces first
4. **Generate Tests First** - Write failing tests prioritized by risk (RED)
5. **Implement Minimal Code** - Write just enough to pass (GREEN)
6. **Refactor** - Improve code while keeping tests green (REFACTOR)
7. **Verify Coverage** - Ensure 80%+ test coverage
8. **Verify Typecheck Again** - Confirm no regressions

## Key Improvement: Test the Risk, Not the File

Tests are prioritized by risk concentration, not general completeness:
1. **Transactional boundaries** (outbox + write atomicity)
2. **Idempotency / queue replay** (at-least-once safety)
3. **Schema contradictions** (NOT NULL vs ON DELETE SET NULL)
4. **Platform compatibility** (Workers runtime, queue size limits)
5. **Contract conformance** (spec clause → test)
6. General unit tests (only after critical classes are covered)

## Hard Gate: No phase is "tested" if typecheck fails

If `npm run typecheck` fails at ANY point, stop and fix it before writing more tests.

## Mandatory Test Classes

Every phase must have tests for:
- Transactional boundary integrity (outbox atomicity)
- Idempotency under replay (duplicate message safety)
- Compile/typecheck gate (meta-test)
- Schema/migration contradictions
- Runtime/platform compatibility
- Spec contract conformance

## TDD Cycle

```
CONTRACTS → RED → GREEN → REFACTOR → TYPECHECK → REPEAT

CONTRACTS: Identify critical contracts and must-pass test IDs
RED:       Write a failing test for highest-risk contract
GREEN:     Write minimal code to pass
REFACTOR:  Improve code, keep tests passing
TYPECHECK: Verify compile still clean
REPEAT:    Next contract
```

## When to Use

Use `/tdd` when:
- Implementing new features
- Adding new functions/components
- Fixing bugs (write test that reproduces bug first)
- Refactoring existing code
- Building critical business logic

## Integration with Other Commands

After test layer is complete:
- Use `@phase-implementation-assess CCP-5 Test Layer Integrity` to verify
- Use `/quality-gate` before declaring phase done
- Use `/verify` for overall health check

## Related Agents

This command invokes the `tdd-guide` agent provided by ECC.

For manual installs, the source file lives at:
`agents/tdd-guide.md`

function clamp(value: number, min: number, max: number): number {
  return Math.min(Math.max(value, min), max)
}

export function calculateLiquidityScore(market: MarketData): number {
  if (market.totalVolume === 0) return 0

  const volumeScore = Math.min(market.totalVolume / SCALE_FACTORS.VOLUME, 100)
  const spreadScore = clamp(100 - (market.bidAskSpread * SCALE_FACTORS.SPREAD), 0, 100)
  const traderScore = Math.min(market.activeTraders / SCALE_FACTORS.TRADERS, 100)

  const hoursSinceLastTrade = (Date.now() - market.lastTradeTime.getTime()) / (1000 * 60 * 60)
  const recencyScore = clamp(100 - (hoursSinceLastTrade * SCALE_FACTORS.RECENCY_PENALTY), 0, 100)

  const weightedScore =
    volumeScore * WEIGHTS.VOLUME +
    spreadScore * WEIGHTS.SPREAD +
    traderScore * WEIGHTS.TRADERS +
    recencyScore * WEIGHTS.RECENCY

  return clamp(weightedScore, 0, 100)
}
```

## Step 7: Verify Tests Still Pass

```bash
npm test lib/liquidity.test.ts

PASS lib/liquidity.test.ts
  ✓ should return high score for liquid market (3 ms)
  ✓ should return low score for illiquid market (2 ms)
  ✓ should handle edge case: zero volume (1 ms)

3 tests passed
```

PASS: Refactoring complete, tests still passing!

## Step 8: Check Coverage

```bash
npm test -- --coverage lib/liquidity.test.ts

File           | % Stmts | % Branch | % Funcs | % Lines
---------------|---------|----------|---------|--------
liquidity.ts   |   100   |   100    |   100   |   100

Coverage: 100% PASS: (Target: 80%)
```

PASS: TDD session complete!
```

## TDD Best Practices

**DO:**
- PASS: Write the test FIRST, before any implementation
- PASS: Run tests and verify they FAIL before implementing
- PASS: Write minimal code to make tests pass
- PASS: Refactor only after tests are green
- PASS: Add edge cases and error scenarios
- PASS: Aim for 80%+ coverage (100% for critical code)

**DON'T:**
- FAIL: Write implementation before tests
- FAIL: Skip running tests after each change
- FAIL: Write too much code at once
- FAIL: Ignore failing tests
- FAIL: Test implementation details (test behavior)
- FAIL: Mock everything (prefer integration tests)

## Test Types to Include

**Unit Tests** (Function-level):
- Happy path scenarios
- Edge cases (empty, null, max values)
- Error conditions
- Boundary values

**Integration Tests** (Component-level):
- API endpoints
- Database operations
- External service calls
- React components with hooks

**E2E Tests** (use `/e2e` command):
- Critical user flows
- Multi-step processes
- Full stack integration

## Coverage Requirements

- **80% minimum** for all code
- **100% required** for:
  - Financial calculations
  - Authentication logic
  - Security-critical code
  - Core business logic

## Important Notes

**MANDATORY**: Tests must be written BEFORE implementation. The TDD cycle is:

1. **RED** - Write failing test
2. **GREEN** - Implement to pass
3. **REFACTOR** - Improve code

Never skip the RED phase. Never write code before tests.

## Integration with Other Commands

- Use `/plan` first to understand what to build
- Use `/tdd` to implement with tests
- Use `/build-fix` if build errors occur
- Use `/code-review` to review implementation
- Use `/test-coverage` to verify coverage

## Related Agents

This command invokes the `tdd-guide` agent provided by ECC.

The related `tdd-workflow` skill is also bundled with ECC.

For manual installs, the source files live at:
- `agents/tdd-guide.md`
- `skills/tdd-workflow/SKILL.md`
