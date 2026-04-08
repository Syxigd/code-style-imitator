---
name: code-style-imitator
description: Use when starting work in a new project, writing code in unfamiliar codebases, needing to match existing team coding standards to pass code review, or enforcing enterprise security and architecture conventions
---

# Code Style Imitator

Learn and apply the coding style of any project so your code blends seamlessly with existing work. Supports both individual projects and enterprise-grade codebases.

## When to Use

- Starting work in a new or unfamiliar project
- Before writing new code in an existing codebase
- After feedback that code style doesn't match project conventions
- When extending or modifying existing code
- Onboarding to a new team or company codebase
- Enforcing enterprise security / architecture compliance

## When NOT to Use

- Project has explicit style guide already loaded in CLAUDE.md
- Writing code in your own personal project
- Only making trivial changes (typos, comments)

---

## Execution Flow

### Phase 1 — Environment Detection

Run these commands first to understand the project:

```bash
# 1. Identify primary language by file count
find . -not -path "*/node_modules/*" -not -path "*/.git/*" -not -path "*/dist/*" \
  \( -name "*.ts" -o -name "*.tsx" -o -name "*.js" -o -name "*.py" \
     -o -name "*.go" -o -name "*.java" -o -name "*.rs" \) \
  | sed 's/.*\.//' | sort | uniq -c | sort -rn | head -5

# 2. Show project top-level structure
find . -maxdepth 2 -not -path "*/node_modules/*" -not -path "*/.git/*" \
  -not -path "*/dist/*" -not -path "*/__pycache__/*" | sort

# 3. Check for existing lint/format config (authoritative source — read these FIRST)
ls -la .eslintrc* .prettierrc* pyproject.toml setup.cfg .golangci.yml \
        .editorconfig tslint.json biome.json 2>/dev/null

# 4. Check for team collaboration config
ls -la .github/ .gitlab/ commitlint.config.* 2>/dev/null
cat .github/pull_request_template.md 2>/dev/null
cat .github/COMMIT_CONVENTION.md 2>/dev/null
```

> **Priority rule**: If lint/format config files exist, they are the authoritative source of truth. Read them before scanning source files. Source file scanning supplements config files, it does not replace them.

---

### Phase 2 — File Selection

Select 8–12 representative files using this priority order:

```bash
# 1. Entry points
find . -name "index.ts" -o -name "main.py" -o -name "main.go" \
       -o -name "app.ts" -o -name "server.ts" 2>/dev/null | grep -v node_modules

# 2. Core business logic (largest non-test files = most representative)
find src -name "*.ts" -not -name "*.test.*" -not -name "*.spec.*" \
         -not -path "*/node_modules/*" \
  | xargs wc -l 2>/dev/null | sort -rn | head -5

# 3. One API/route handler file
find . -path "*/routes/*" -o -path "*/controllers/*" -o -path "*/handlers/*" \
  | grep -v node_modules | head -3

# 4. One utility/helper file
find . -path "*/utils/*" -o -path "*/helpers/*" -o -path "*/common/*" \
  | grep -v node_modules | head -3

# 5. One test file
find . \( -name "*.test.*" -o -name "*.spec.*" \) \
  | grep -v node_modules | head -2
```

---

### Phase 3 — Pattern Extraction

Analyze selected files across all dimensions below. For each dimension, note:
- The dominant pattern (>60% of occurrences)
- Any secondary pattern (if present, note which files use it — may indicate old vs new style)
- Confidence level: HIGH / MEDIUM / LOW

---

## Style Dimensions

### Dimension 1 — Naming Conventions

| Target | What to Look For |
|--------|-----------------|
| Variables | camelCase / snake_case / Hungarian notation |
| Functions | camelCase / snake_case, verb+noun structure |
| Classes | PascalCase standard, any prefixes (I for interfaces?) |
| Constants | SCREAMING_SNAKE_CASE / camelCase const / PascalCase enum |
| Files | kebab-case / PascalCase / camelCase |
| Private members | underscore prefix `_name`? |
| Boolean vars | `is/has/can/should` prefix? |

**Extraction example:**
```typescript
// Detected: camelCase variables, SCREAMING_SNAKE constants
const orderCount = 0;           // variable → camelCase ✓
const MAX_RETRY_COUNT = 3;      // constant → SCREAMING_SNAKE ✓
class OrderProcessor { }         // class → PascalCase ✓
const _internalState = null;    // private → underscore prefix ✓
const isLoading = false;        // boolean → is-prefix ✓
```

---

### Dimension 2 — Import Organization

Check for these patterns in order:

```typescript
// Pattern A: External → Internal → Types (most common in TS)
import { useState } from 'react';
import axios from 'axios';

import { UserService } from '../services/UserService';
import { validateEmail } from '../utils/validation';

import type { User } from '../types';

// Pattern B: Alphabetical within groups
// Pattern C: No grouping, alphabetical only
// Pattern D: Internal first (rare, seen in some Go codebases)
```

Also check:
- Are there blank lines between groups?
- Are `type` imports separated (`import type`)?
- Is there a path alias in use (`@/`, `~`, `#`)?
- Are wildcard imports (`import *`) used or avoided?

---

### Dimension 3 — Function Structure

Measure across sampled files:

```markdown
Metrics to collect:
- Average function length (lines)
- Maximum function length observed
- Typical parameter count (2-3? use options object at 4+?)
- Return type annotation: explicit always / only when complex / never
- Async pattern: async/await / Promise chains / callbacks
- Arrow functions vs function declarations (and where each is used)
- Early return pattern vs single-exit pattern
```

**Red flags to detect:**
```typescript
// Anti-pattern: deeply nested callbacks — note if present
fetchUser(id, (err, user) => {
  if (!err) {
    fetchOrders(user.id, (err2, orders) => { ... })
  }
})

// Anti-pattern: overly long parameter list — note threshold
function process(a, b, c, d, e, f) { }
```

---

### Dimension 4 — Error Handling

```typescript
// Pattern A: try/catch with typed errors (enterprise preferred)
try {
  const result = await api.get('/users');
  return result.data;
} catch (error) {
  if (error instanceof AxiosError) {
    logger.error(`API error: ${error.message}`, { code: error.response?.status });
    throw new ApiError(error.response?.status ?? 500, error.message);
  }
  throw error;
}

// Pattern B: Result type / Either pattern
const [err, data] = await to(api.get('/users'));
if (err) return left(err);
return right(data);

// Pattern C: Simple re-throw with logging
```

Also check:
- Is there a centralized error handler / middleware?
- What logger is used? (`console.log` / `winston` / `pino` / custom `logger`)
- Are errors wrapped with context before re-throwing?

---

### Dimension 5 — Comment Style

```typescript
// Check density: count comment lines / total lines in sampled files
// Target: what is the team's comment-to-code ratio?

/**
 * JSDoc pattern — check if used for:
 * - All public functions?
 * - Only exported functions?
 * - Interfaces / types?
 * @param id - description present or absent?
 * @returns description present or absent?
 * @throws documented or not?
 */

// Inline style: full sentence with period? Or short phrase?
// Check language: English only / Chinese / bilingual?

// TODO format: plain TODO / TODO(username) / TODO(JIRA-123)?
// FIXME format: same question
```

---

### Dimension 6 — Test Patterns

```typescript
// File naming: *.test.ts / *.spec.ts / __tests__/file.ts
// Co-location: next to source file / in separate __tests__ dir?

describe('UserService', () => {
  // Setup pattern: beforeEach / beforeAll?
  beforeEach(() => { jest.clearAllMocks(); });

  describe('fetchUserById', () => {
    it('should return user when found', async () => {
      // Arrange-Act-Assert? Given-When-Then?
      const userId = '123';
      const user = await service.fetchUserById(userId);
      expect(user.id).toBe(userId);
    });
  });
});

// Assertion library: Jest expect / Chai / assert?
// Mock style: jest.mock() / jest.spyOn() / manual mocks?
// Test data: inline / fixtures / factories / builders?
```

---

### Dimension 7 — Architecture & Module Conventions *(Enterprise)*

Scan directory structure and import patterns to detect:

```markdown
Layered Architecture signals:
- controllers/ → services/ → repositories/ → models/ (MVC/layered)
- features/ or modules/ (feature-based / DDD)
- cmd/ pkg/ internal/ (Go standard)

Dependency rules to detect:
- Does controller import repository directly? (violation if layered)
- Are there circular imports? (run: `madge --circular src/` if available)

Configuration management:
- How is config loaded? (dotenv / config module / vault / Nacos / Apollo)
- Are environment variables validated at startup?

API contract style:
- REST with OpenAPI spec?
- GraphQL schema file present?
- gRPC .proto files?
- tRPC routers?
```

---

### Dimension 8 — Security Coding Patterns *(Enterprise)*

Scan for presence or absence of these security practices:

```markdown
Input validation:
- Is there a validation layer? (zod / joi / class-validator / yup)
- Where is validation done? (controller layer / service layer / both)
- Are all external inputs validated before use?

Authentication & secrets:
- Are secrets ONLY loaded from env vars? (never hardcoded)
- Pattern: process.env.SECRET_KEY vs hardcoded strings
- JWT handling: are tokens verified, not just decoded?

Database safety:
- Parameterized queries / ORM — or raw string concatenation?
- Is user input ever interpolated directly into queries?

Sensitive data:
- Are passwords hashed? (bcrypt / argon2 — never MD5/SHA1)
- Is PII logged? (check logger calls for user emails, IDs)
- Are API keys masked in logs?

Dependency management:
- Internal private registry used? (check .npmrc / pip.conf)
- Lock files committed? (package-lock.json / yarn.lock / go.sum)
```

---

### Dimension 9 — Team Collaboration Conventions *(Enterprise)*

```markdown
Branch naming (from git log --oneline -20 or .github config):
- feature/JIRA-123-short-desc
- feat/short-desc
- username/feature-name

Commit message format:
- Conventional Commits: feat(scope): description
- Plain: [JIRA-123] description
- Custom format

PR conventions (.github/pull_request_template.md):
- Required sections: Summary / Test plan / Screenshots?
- Checklist items present?

Code review signals (from PR comments if accessible):
- Common feedback patterns
- Automated checks (lint-staged / husky hooks)
```

---

## Conflict Resolution (Style Inconsistency)

When the codebase has mixed styles, apply this decision tree:

```
Is there a lint config file?
  YES → Config file wins. Old code is legacy. Follow config.
  NO  ↓

Do the newest files (git log --diff-filter=A -- "*.ts" | head -20) 
show a consistent newer pattern?
  YES → Follow the newer pattern. Note: "legacy files use X, 
         new files use Y — follow Y"
  NO  ↓

Which pattern appears in >60% of files?
  → Follow the majority pattern. 
    Note confidence as MEDIUM and flag inconsistency.

<30% consistency found?
  → Flag as "NO CLEAR CONVENTION — recommend team alignment"
    Default to language community standard in the meantime.
```

---

## Output Template

Save to `.claude/project-style.md`:

```markdown
# Style Summary: [project-name]

**Scan Date**: YYYY-MM-DD  
**Primary Language**: [lang]  
**Framework**: [framework]  
**Files Scanned**: [N]  
**Config Files Found**: [list or "none"]

---

## Naming Conventions
- Variables: [pattern] — confidence: HIGH/MEDIUM/LOW
- Functions: [pattern]
- Classes: [pattern]
- Constants: [pattern]
- Files: [pattern]
- Booleans: [is/has prefix? Y/N]

## Import Organization
[describe pattern with example]

## Function Structure
- Avg length: ~[N] lines | Max observed: [N] lines
- Parameters: [typical count], options object at [N]+
- Async: [async/await | Promise chains]
- Arrow vs declaration: [where each is used]

## Error Handling
[describe pattern with short example]
Logger: [which logger, how called]

## Comment Style
- Density: ~[N] comment lines per 10 code lines
- JSDoc: [all public / exported only / none]
- Language: [English / Chinese / bilingual]
- TODO format: [format]

## Test Patterns
- File location: [co-located | __tests__ dir]
- Naming: [*.test.ts | *.spec.ts]
- Structure: [describe/it | test()]
- Assertions: [jest expect | chai]
- Test data: [inline | fixtures | factories]

## Architecture Conventions *(if detected)*
- Pattern: [layered | feature-based | MVC]
- Layer rules: [what can import what]
- Config management: [how]

## Security Patterns *(if detected)*
- Validation library: [name or "none detected"]
- Validation location: [layer]
- Secret management: [env vars | vault | mixed]
- DB access: [ORM name | raw queries]

## Collaboration Conventions *(if detected)*
- Branch naming: [pattern]
- Commit format: [Conventional Commits | custom]
- PR template: [exists | none]

---

## ✅ MUST Follow

1. [Rule] — seen in [N]/[total] files ([%])
2. [Rule] — seen in [N]/[total] files ([%])
...

## ❌ MUST NOT

1. [Anti-pattern] — never observed / explicitly configured against
2. ...

## ⚠️ Style Conflicts Detected

[List any inconsistencies found and which convention to follow]

---

## Reference Files

- `path/to/file.ts` — best example of [what]
- `path/to/file.ts` — best example of [what]
```

---

## Application Checklist

Before submitting code:

- [ ] Variable/function names match discovered convention
- [ ] Import order matches project pattern
- [ ] Function length within observed range
- [ ] Error handling uses same pattern + logger
- [ ] Comments follow density and style
- [ ] JSDoc added to public functions (if convention)
- [ ] Security: no hardcoded secrets, inputs validated
- [ ] Architecture: no layer violations in imports
- [ ] Tests follow file naming and structure convention

---

## Integration

Works well with:
- `code-review-excellence` — use learned style for consistent feedback
- `test-driven-development` — apply discovered test patterns
- `security-audit` — complement with dedicated security scan

## Re-scan Triggers

- After major refactor
- Team style conventions formally updated
- Onboarding new team members (share `.claude/project-style.md` in git)
- Post code-review feedback about consistent style issues

> **Enterprise tip**: Commit `.claude/project-style.md` to the repository so all team members share the same style reference. Add it to onboarding docs.