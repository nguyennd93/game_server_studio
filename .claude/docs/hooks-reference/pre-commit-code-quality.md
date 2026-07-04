# Hook: pre-commit-code-quality

## Trigger

Runs before any commit that modifies files in `src/`.

## Purpose

Enforces coding standards before code enters version control. Catches style
violations, missing documentation, overly complex methods, and hardcoded
values that should be data-driven.

## Implementation

```bash
#!/bin/bash
# Pre-commit hook: Code quality checks (Node.js / TypeScript)

CODE_FILES=$(git diff --cached --name-only --diff-filter=ACM | grep -E '^src/.*\.(ts|tsx|js|mjs)$')

EXIT_CODE=0

if [ -n "$CODE_FILES" ]; then
    for file in $CODE_FILES; do
        # Check for hardcoded magic numbers in server game logic
        if [[ "$file" == src/gameplay/* ]]; then
            # Look for numeric literals that are likely balance values
            if grep -nE '(damage|health|speed|rate|chance|cost|duration)[[:space:]]*[:=][[:space:]]*[0-9]+' "$file"; then
                echo "WARNING: $file may contain hardcoded gameplay values. Use data files."
                # Warning only, not blocking
            fi
        fi

        # Check for TODO/FIXME without assignee
        if grep -nE '(TODO|FIXME|HACK)[^(]' "$file"; then
            echo "WARNING: $file has TODO/FIXME without owner tag. Use TODO(name) format."
        fi
    done

    # Type check and lint (strict TypeScript)
    npm run typecheck --silent || EXIT_CODE=1
    npx eslint $CODE_FILES || EXIT_CODE=1

    # Run unit tests for modified systems (uncomment to enable)
    # npm test --silent || EXIT_CODE=1
fi

exit $EXIT_CODE
```

## Agent Integration

When this hook fails:
1. For style violations: auto-fix with your formatter or invoke `lead-programmer`
2. For hardcoded values: invoke `gameplay-programmer` to externalize the values
3. For test failures: invoke `qa-tester` to diagnose and `gameplay-programmer` to fix
