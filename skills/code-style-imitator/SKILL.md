---
name: code-style-imitator
description: Use when starting work in a new project, writing code in unfamiliar codebases, or needing to match existing team coding standards to pass code review
---

# Code Style Imitator

Learn and apply the coding style of any project so your code blends seamlessly with existing work.

## Overview

Scan a project's codebase to extract style patterns, then apply those patterns when writing new code. Ensures consistency with team conventions without manual research.

## When to Use

- Starting work in a new or unfamiliar project
- Before writing new code in an existing codebase
- After feedback that code style doesn't match project conventions
- When extending or modifying existing code

## When NOT to Use

- Project has explicit style guide in CLAUDE.md or docs
- Writing code in your own personal project
- Only making trivial changes (typos, comments)

## Style Dimensions

| Dimension | What to Extract |
|-----------|-----------------|
| **Naming** | Variable, function, class, constant patterns |
| **Imports** | Order, grouping, wildcard usage |
| **Functions** | Length, parameters, return types, async patterns |
| **Errors** | Try/catch style, error types, logging patterns |
| **Comments** | Inline vs block, JSDoc/docstring style, density |
| **Tests** | File naming, structure, assertion style |

## Quick Reference

```markdown
## Style Summary Template

### Naming
- Variables: [pattern] → examples: `const userName`, `user_name`
- Functions: [pattern] → examples: `fetchUser`, `fetch_user`
- Classes: [pattern] → examples: `UserService`, `UserService`

### MUST Follow
1. [Pattern 1] - seen in [N] files
2. [Pattern 2] - seen in [N] files

### MUST NOT
1. [Anti-pattern 1] - never observed in codebase

### Reference Files
- `path/to/file` - good example of [pattern]
```

## Execution Flow

```dot
digraph style_flow {
    rankdir=LR;
    
    start [shape=point];
    identify [label="Identify language(s)", shape=box];
    glob [label="Glob representative files", shape=box];
    read [label="Read 5-10 files", shape=box];
    extract [label="Extract patterns per dimension", shape=box];
    synthesize [label="Synthesize guidelines", shape=box];
    save [label="Save to .claude/project-style.md", shape=box];
    
    start -> identify;
    identify -> glob;
    glob -> read;
    read -> extract;
    extract -> synthesize;
    synthesize -> save;
}
```

## Files to Scan First

For quick style assessment, prioritize:

1. Main entry point (`index.ts`, `main.py`, `main.go`, `app.ts`)
2. Core business logic files
3. API handlers / route files
4. Utility / helper files
5. One test file (for test patterns)

## Pattern Extraction Examples

### Naming Detection

```typescript
// Detected: camelCase for variables
const orderCount = 0;
const userName = "Alice";

// Detected: PascalCase for classes
class OrderProcessor { }
class UserService { }

// Detected: SCREAMING_SNAKE_CASE for constants
const MAX_RETRY_COUNT = 3;
const API_BASE_URL = "https://...";
```

### Import Organization

```typescript
// Pattern: External → Internal → Types
import { useState } from 'react';           // External
import { Button } from '../components';     // Internal
import type { User } from './types';        // Type imports
```

### Function Length

```markdown
# Measure:
- Average: 15 lines
- Max observed: 40 lines
- Parameters: 2-4 typical

# Pattern:
- Functions >50 lines: Extract helper
- Parameters >4: Use options object
```

## Application Checklist

When writing code after style scan:

- [ ] Variable names match discovered pattern
- [ ] Function names follow same convention
- [ ] Import order matches project
- [ ] Function length within observed range
- [ ] Error handling uses same pattern
- [ ] Comments follow project style

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Mixing naming conventions | Pick ONE pattern from codebase, apply consistently |
| Ignoring import order | External first → internal → types (or reverse if codebase differs) |
| Over-commenting | Match comment density of reference files |
| Different error handling | Use same try/catch pattern as existing code |

## Integration

Works well with:
- `code-review-excellence` - Use learned style for consistent feedback
- `test-driven-development` - Apply discovered test patterns

## Output Location

Style summary saved to `.claude/project-style.md` for future reference.

Re-scan when significant codebase changes occur or after major refactor.