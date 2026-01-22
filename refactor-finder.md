# Refactor Finder Command

Analyze codebase to identify and prioritize refactoring opportunities.

## Analysis Includes

- Code complexity metrics (cyclomatic complexity, cognitive complexity)
- Duplication detection (DRY violations)
- Outdated patterns (class components in React, deprecated APIs)
- Code smells (long functions, deep nesting, god objects, feature envy)
- Inconsistent patterns across codebase
- Missing tests and low coverage areas
- Performance anti-patterns
- Architectural issues
- Tight coupling and high cohesion problems

## Output Format

Generate a prioritized report with:

### Summary

- Total opportunities identified
- Estimated technical debt (in days/hours)
- Quick wins available (low effort, high value)

### Critical Issues (Do First)

- High impact, specific recommendations
- File and line numbers
- Impact level (High/Medium/Low)
- Effort estimate (hours/days)
- Risk level of refactoring (High/Medium/Low)
- Specific recommendation with approach
- Number of files affected

### High Priority

- Medium impact, clear action items
- Same detail level as Critical

### Quick Wins (Do These Now)

- Low effort, high value improvements
- Can be done in <4 hours each
- Minimal risk

### Each issue should include:

- Specific file paths and line numbers
- Impact level (High/Medium/Low)
- Effort estimate (hours or days)
- Risk level of making the change (High/Medium/Low)
- Detailed recommendation
- Files affected count

**Target directory:** $1

Focus on actionable improvements with measurable impact.
