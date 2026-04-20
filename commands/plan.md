---
description: Restate requirements, assess risks, create step-by-step implementation plan with deliverable tracking and acceptance evidence. WAIT for user CONFIRM before touching any code.
---

# Plan Command

This command invokes the **planner** agent to create a comprehensive implementation plan with deliverable tracking, acceptance evidence, and critical control points.

## What This Command Does

1. **Restate Requirements** - Clarify what needs to be built
2. **Identify Risks** - Surface potential issues and blockers
3. **Track Assumptions** - Log unresolved assumptions with owners
4. **Create Step Plan** - Break down implementation into phases with CCPs
5. **Define Acceptance Evidence** - Each deliverable gets a verifiable "done" criterion
6. **Insert Control Points** - Add `@phase-implementation-assess` gates at key milestones
7. **Wait for Confirmation** - MUST receive user approval before proceeding

## Key Improvement: Deliverable Status Tracking

Every deliverable in the plan is tracked through these states:
- **SPEC COMPLETE** — Requirements defined, not yet coded
- **CODE COMPLETE** — Code written and compiles
- **RUNTIME VERIFIED** — Code runs correctly in target environment
- **TEST VERIFIED** — Tests exist, execute, and pass
- **HANDOFF READY** — Stable enough for downstream consumers

**Rule**: File presence alone is never enough to claim CODE COMPLETE. The file must compile. Phase completion cannot be declared from file counts alone.

## Key Improvement: Critical Control Points

Plans include CCP gates where `@phase-implementation-assess` should be invoked:
- After migrations → CCP-1
- After worker contracts → CCP-2
- After outbox wiring → CCP-3
- After routing → CCP-4
- After tests written → CCP-5
- Before phase transition → CCP-6 (full gate)

## When to Use

Use `/plan` when:
- Starting a new feature
- Making significant architectural changes
- Working on complex refactoring
- Multiple files/components will be affected
- Requirements are unclear or ambiguous

## Important Notes

**CRITICAL**: The planner agent will **NOT** write any code until you explicitly confirm the plan.

## Integration with Other Commands

After planning:
- Use `/tdd` to implement with test-driven development
- Use `@phase-implementation-assess CCP-N` at each control point
- Use `/build-fix` if build errors occur
- Use `/code-review` to review completed implementation
- Use `/quality-gate` before declaring a phase complete
- Use `/verify` to check overall health

## Related Agents

This command invokes the `planner` agent provided by ECC.

For manual installs, the source file lives at:
`agents/planner.md`
