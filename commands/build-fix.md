# Build and Fix

Incrementally fix build and type errors with minimal, safe changes. Follows a mandatory debugging order for monorepo/workspace projects.

## Step 1: Detect Build System

Identify the project's build tool and run the build:

| Indicator | Build Command |
|-----------|---------------|
| `package.json` with `build` script | `npm run build` or `pnpm build` |
| `tsconfig.json` (TypeScript only) | `npx tsc --noEmit` |
| Monorepo with `workspaces` | `npx tsc -b` (project references) |
| `Cargo.toml` | `cargo build 2>&1` |
| `pom.xml` | `mvn compile` |
| `build.gradle` | `./gradlew compileJava` |
| `go.mod` | `go build ./...` |
| `pyproject.toml` | `python -m compileall -q .` or `mypy .` |

## Step 2: Mandatory Debugging Order (TypeScript / Monorepo)

For TypeScript monorepos, diagnose in this EXACT order before attempting fixes:

### 2a. Workspace References
- Verify all `workspaces` entries in root `package.json` are correct
- Verify all referenced packages exist at declared paths
- Verify cross-package imports use correct package names

### 2b. tsconfig Inheritance
- Every sub-package tsconfig `extends` the base correctly
- `references` point to real tsconfig files
- `paths` mappings are correct for workspace packages
- `composite: true` set where needed for project references

### 2c. Environment Types
- Workers packages use `@cloudflare/workers-types` (not `@types/node`)
- Test files have `@types/node` where needed
- No conflicts between Workers types and Node types

### 2d. Test Project References
- Test tsconfig references the packages it imports
- vitest configured to use the correct tsconfig

### 2e. Runtime-Specific Imports
- Workers files do not import Node.js-only modules
- No `import type` vs `import` mismatches for environment types

## Step 3: Parse and Group Errors

1. Run the build command and capture stderr
2. Group errors by file path
3. Sort by dependency order (fix workspace refs → tsconfig → types → imports → logic)
4. Count total errors for progress tracking

## Step 4: Fix Loop (One Error at a Time)

For each error:

1. **Read the file** — Use Read tool to see error context (10 lines around the error)
2. **Diagnose** — Identify root cause (workspace ref, tsconfig, missing import, wrong type)
3. **Fix minimally** — Use Edit tool for the smallest change that resolves the error
4. **Re-run build** — Verify the error is gone and no new errors introduced
5. **Move to next** — Continue with remaining errors

## Step 5: Guardrails

Stop and ask the user if:
- A fix introduces **more errors than it resolves**
- The **same error persists after 3 attempts** (likely a deeper issue)
- The fix requires **architectural changes** (not just a build fix)
- Build errors stem from **missing dependencies** (need `npm install`, `cargo add`, etc.)

## Step 6: Completion Verification

You are NOT done until ALL pass:

```bash
npm run typecheck          # Exit 0
npm run test              # Tests execute (compile + run)
```

If test tsconfig exists separately:
```bash
npx tsc --noEmit -p tests/tsconfig.json   # Exit 0
```

## Step 7: Summary

Show results:
- Debugging order followed: YES / NO
- Errors fixed (with file paths)
- Errors remaining (if any)
- New errors introduced (should be zero)
- Completion criteria: ALL PASS / {which failed}
- Suggested next steps for unresolved issues

## Recovery Strategies

| Situation | Action |
|-----------|--------|
| Workspace package not found | Check workspaces array, verify package.json name field matches |
| tsconfig reference broken | Verify path, check composite flag |
| Workers vs Node type conflict | Scope types in tsconfig `types` array |
| Missing module/import | Check if package is installed; suggest install command |
| Type mismatch | Read both type definitions; fix the narrower type |
| Circular dependency | Identify cycle with import graph; suggest extraction |

Fix one error at a time for safety. Follow the debugging order. Prefer minimal diffs over refactoring.
