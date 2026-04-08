# Example: Code Style Summary

This is an example of what the Code Style Imitator skill outputs when scanning a project.

## Style Summary for payment-service

### Project Info
- **Primary Language**: TypeScript
- **Framework**: React + Node.js
- **Scan Date**: 2026-04-08
- **Files Scanned**: 10 representative files
- **Config Files Found**: .eslintrc.json, .prettierrc, commitlint.config.js

---

### Naming Conventions
- Variables: camelCase — confidence: HIGH (12/12 files)
- Functions: camelCase, verb+noun — confidence: HIGH
- Classes: PascalCase — confidence: HIGH
- Constants: SCREAMING_SNAKE_CASE — confidence: HIGH
- Files: kebab-case — confidence: HIGH
- Booleans: is/has prefix — confidence: MEDIUM (8/12 files)

#### Examples:
```typescript
const orderCount = 0;              // variable → camelCase ✓
const MAX_RETRY_COUNT = 3;         // constant → SCREAMING_SNAKE ✓
class OrderProcessor { }           // class → PascalCase ✓
const _internalState = null;       // private → underscore prefix ✓
const isLoading = false;           // boolean → is-prefix ✓
```

### Import Organization

**Pattern**: External → Internal → Types (100% consistency)

```typescript
// External libraries first
import { useState } from 'react';
import axios from 'axios';

// Internal modules
import { UserService } from '../services/UserService';
import { validateEmail } from '../utils/validation';

// Type imports last
import type { User, ApiResponse } from '../types';
```

- Blank lines between groups: Yes
- Type imports separated: Yes (`import type`)
- Path aliases: `@/` used for src directory
- Wildcard imports: Avoided (eslint rule)

### Function Structure

- **Average Length**: ~18 lines
- **Max Observed**: 42 lines
- **Typical Parameters**: 2-3, options object at 4+
- **Return Types**: Explicit always (TypeScript)
- **Async Pattern**: async/await (100% of async functions)
- **Arrow vs Declaration**: Arrow for React components, function declarations for utilities
- **Early Return**: Preferred over single-exit pattern

#### Examples:
```typescript
// Typical async function (16 lines)
async fetchUserById(id: string): Promise<User | null> {
  const cached = cache.get(id);
  if (cached) return cached;
  
  const user = await api.get(`/users/${id}`);
  cache.set(id, user);
  return user;
}

// Utility function with early returns (8 lines)
function validateEmail(email: string): boolean {
  if (!email) return false;
  const regex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  return regex.test(email);
}
```

### Error Handling

**Pattern**: try/catch with typed errors + centralized logger

```typescript
try {
  const result = await api.get('/users');
  return result.data;
} catch (error) {
  if (error instanceof AxiosError) {
    logger.error(`API error: ${error.message}`, { 
      code: error.response?.status 
    });
    throw new ApiError(error.response?.status ?? 500, error.message);
  }
  throw error;
}
```

- **Logger**: Custom `logger` module (winston-based), never `console.log`
- **Error Wrapping**: Errors wrapped with context before re-throwing
- **Centralized Handler**: Express error middleware in `src/middleware/errorHandler.ts`

### Comment Style

- **Density**: ~1 comment line per 10 code lines
- **JSDoc**: All exported functions (10/12 files, 83%)
- **Language**: English (7 files) / Chinese (3 files) → **Follow English** (newer files)
- **TODO Format**: `TODO(username): description` or `TODO(JIRA-123): description`

```typescript
/**
 * Fetch user by ID from the API
 * @param id - The user identifier
 * @returns User object or null if not found
 * @throws ApiError if request fails
 */
async function fetchUserById(id: string): Promise<User | null> {
  // Check cache first to avoid unnecessary API calls
  const cached = cache.get(id);
  if (cached) return cached;
  
  // Fetch from API and cache result
  const user = await api.get(`/users/${id}`);
  cache.set(id, user);
  return user;
}
```

### Test Patterns

- **File Location**: Co-located (`__tests__` directory next to source)
- **Naming**: `*.test.ts` (preferred) or `*.spec.ts`
- **Structure**: describe/it blocks with clear names
- **Assertions**: Jest `expect()` syntax
- **Setup**: `beforeEach(() => { jest.clearAllMocks(); })`
- **Test Data**: Inline for simple cases, factories for complex objects
- **Mocking**: `jest.mock()` for external dependencies

```typescript
describe('UserService', () => {
  beforeEach(() => { jest.clearAllMocks(); });

  describe('fetchUserById', () => {
    it('should return user when found', async () => {
      // Arrange
      const userId = '123';
      mockApi.get.mockResolvedValue({ data: { id: userId } });
      
      // Act
      const user = await service.fetchUserById(userId);
      
      // Assert
      expect(user.id).toBe(userId);
      expect(mockApi.get).toHaveBeenCalledWith(`/users/${userId}`);
    });
  });
});
```

---

## Architecture Conventions *(Enterprise)*

- **Pattern**: Layered Architecture (controllers → services → repositories → models)
- **Layer Rules**: 
  - Controllers can only import services
  - Services can import repositories and other services
  - Repositories can only import models
- **Config Management**: `dotenv` for local, Vault for production
- **API Contract**: REST with OpenAPI spec (`docs/openapi.yaml`)
- **Circular Dependencies**: None detected (verified with `madge --circular src/`)

## Security Patterns *(Enterprise)*

- **Validation Library**: `zod` for input validation
- **Validation Location**: Controller layer (before service call)
- **Secret Management**: Environment variables only (`process.env.*`), never hardcoded
- **DB Access**: Prisma ORM (parameterized queries enforced)
- **Password Hashing**: bcrypt (cost factor: 12)
- **PII in Logs**: Masked (email, phone, ID numbers)
- **Dependency Registry**: Private npm registry (`.npmrc` configured)
- **Lock Files**: Committed (`package-lock.json`)

## Collaboration Conventions *(Enterprise)*

- **Branch Naming**: `feature/JIRA-123-short-desc` or `feat/short-desc`
- **Commit Format**: Conventional Commits (`feat(scope): description`)
- **PR Template**: Exists (`.github/pull_request_template.md`)
  - Required sections: Summary / Test Plan / Screenshots
  - Checklist: Security review, DB migration, Documentation update
- **Automated Checks**: lint-staged + husky (pre-commit lint, pre-push test)

---

## ✅ MUST Follow

1. **camelCase for all variables and functions** — 12/12 files (100%)
2. **External → Internal → Types import order** — 12/12 files (100%)
3. **async/await for all async operations** — 10/10 async files (100%)
4. **JSDoc on all exported functions** — 10/12 files (83%)
5. **Use `logger` module, never console.log** — configured in .eslintrc
6. **Validate all external inputs with zod** — 8/8 controllers (100%)
7. **No direct DB access from controllers** — layered architecture enforced
8. **Branch naming: feature/JIRA-123-desc** — 18/20 recent branches (90%)

## ❌ MUST NOT

1. **snake_case for variables** — never observed, eslint rule: error
2. **Hardcode secrets** — use process.env.* only (security pattern)
3. **Direct DB access from controllers** — layered architecture enforced
4. **console.log** — eslint no-console: error
5. **any type in TypeScript** — explicit types required (eslint @typescript-eslint/no-explicit-any: error)
6. **Functions over 50 lines** — all observed functions under 42 lines
7. **Wildcard imports (`import * as`)** — eslint no-restricted-syntax

## ⚠️ Style Conflicts Detected

- **Comment Language**: 7 files use English, 3 use Chinese → **Follow English** (newer files use English consistently)
- **Boolean Prefixes**: 8/12 files use `is/has` prefix, 4 don't → **Follow prefix convention** (majority pattern)
- **Test File Naming**: Mix of `*.test.ts` (70%) and `*.spec.ts` (30%) → **Use `*.test.ts`** (majority + newer files)

---

## Reference Files

- `src/services/PaymentService.ts` — class structure, async patterns, error handling
- `src/utils/validation.ts` — input validation pattern (zod), utility function style
- `src/controllers/OrderController.ts` — layer boundary example, input validation
- `src/__tests__/UserService.test.ts` — test structure, mocking, assertions
- `src/middleware/errorHandler.ts` — centralized error handling
- `src/config/database.ts` — config management, secret handling

## How to Use This Summary

1. **Before writing code**: Review the MUST FOLLOW section
2. **While coding**: Reference the examples for naming and structure
3. **For specific patterns**: Check the reference files listed above
4. **When unsure**: Look at similar existing code in the codebase
5. **Before submitting**: Run through the Application Checklist in SKILL.md

## Re-scan When

- Major refactor occurs
- Team style conventions formally updated
- After adding new lint/format config files
- Onboarding new team members (share this file in git)
- Post code-review feedback about consistent style issues

> **Enterprise tip**: Commit `.claude/project-style.md` to the repository so all team members share the same style reference. Add it to onboarding docs.