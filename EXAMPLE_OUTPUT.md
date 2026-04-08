# Example: Code Style Summary

This is an example of what the Code Style Imitator skill outputs when scanning a project.

## Style Summary for Example Project

### Project Info
- **Primary Language**: TypeScript
- **Framework**: React + Node.js
- **Scan Date**: 2026-04-08
- **Files Scanned**: 8 representative files

### Naming Conventions

#### Variables
**Pattern**: camelCase for all variables and parameters

Examples:
- `src/services/UserService.ts:15` - `const userData = await fetchUser(id);`
- `src/components/Button.tsx:23` - `const isDisabled = !isActive;`
- `src/utils/helpers.ts:8` - `const maxRetries = 3;`

#### Functions/Methods
**Pattern**: camelCase, verb+noun structure

Examples:
- `src/services/UserService.ts:42` - `async fetchUserById(id: string)`
- `src/utils/validation.ts:15` - `validateEmail(email: string)`
- `src/components/Button.tsx:5` - `handleClick(event: React.MouseEvent)`

#### Classes/Types
**Pattern**: PascalCase for classes, interfaces, and types

Examples:
- `src/services/UserService.ts:1` - `class UserService { }`
- `src/types/index.ts:3` - `interface User { }`
- `src/types/index.ts:8` - `type ApiResponse<T> = { }`

#### Constants
**Pattern**: SCREAMING_SNAKE_CASE for module-level constants

Examples:
- `src/config/constants.ts:1` - `const MAX_RETRY_COUNT = 3;`
- `src/config/constants.ts:2` - `const API_BASE_URL = "https://api.example.com";`
- `src/config/constants.ts:3` - `const DEFAULT_TIMEOUT = 5000;`

### Import Organization

**Pattern**: External → Internal → Types

```typescript
// External libraries first
import { useState, useEffect } from 'react';
import axios from 'axios';

// Internal modules
import { UserService } from '../services/UserService';
import { validateEmail } from '../utils/validation';

// Type imports last
import type { User, ApiResponse } from '../types';
```

Observed in: 12 files (100% consistency)

### Function Structure

- **Average Length**: 18 lines
- **Max Observed**: 42 lines
- **Typical Parameters**: 2-3
- **Return Types**: Explicit (TypeScript)
- **Async Pattern**: async/await (100% of async functions)

Examples:
- `src/services/UserService.ts:42-58` - Typical async function (16 lines)
- `src/utils/validation.ts:5-12` - Typical utility function (8 lines)

### Error Handling

**Pattern**: Try/catch with specific error types

```typescript
try {
  const response = await api.get('/users');
  return response.data;
} catch (error) {
  if (error instanceof AxiosError) {
    logger.error(`API error: ${error.message}`);
    throw new ApiError(error.response?.status || 500);
  }
  throw error;
}
```

Observed in: 8 files

### Comment Style

**Pattern**: JSDoc for functions, inline comments for logic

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
  
  // Fetch from API
  const user = await api.get(`/users/${id}`);
  cache.set(id, user);
  return user;
}
```

- **Density**: ~1 comment per 10 lines of code
- **Style**: JSDoc for public functions, inline for complex logic
- **TODO/FIXME**: Prefixed with issue number when possible

### Test Patterns

**File Naming**: `*.test.ts` or `*.spec.ts`

**Structure**: describe/it blocks with clear test names

```typescript
describe('UserService', () => {
  describe('fetchUserById', () => {
    it('should return user when found', async () => {
      // Arrange
      const userId = '123';
      
      // Act
      const user = await service.fetchUserById(userId);
      
      // Assert
      expect(user).toBeDefined();
      expect(user.id).toBe(userId);
    });
    
    it('should throw ApiError when request fails', async () => {
      // Arrange
      const userId = 'invalid';
      
      // Act & Assert
      await expect(service.fetchUserById(userId)).rejects.toThrow(ApiError);
    });
  });
});
```

- **Assertion Style**: Jest `expect()` syntax
- **Structure**: Arrange-Act-Assert pattern
- **Mocking**: jest.mock() for external dependencies

## MUST Follow When Writing Code

1. **Use camelCase for variables and functions** - Seen in 12/12 files (100%)
2. **Use PascalCase for classes and types** - Seen in 8/8 files (100%)
3. **Import order: External → Internal → Types** - Seen in 12/12 files (100%)
4. **Use async/await for async operations** - Seen in 8/8 files (100%)
5. **Add JSDoc comments to public functions** - Seen in 10/12 files (83%)
6. **Keep functions under 40 lines** - Observed max: 42 lines
7. **Use try/catch with specific error types** - Seen in 8/8 files (100%)

## MUST NOT

1. **Don't use snake_case for variables** - Never observed in codebase
2. **Don't mix import ordering** - Consistent pattern across all files
3. **Don't use var keyword** - Only const/let observed
4. **Don't use any type in TypeScript** - Explicit types throughout
5. **Don't write functions over 50 lines** - All observed functions under 42 lines
6. **Don't use console.log for logging** - logger module used consistently

## Reference Files for Examples

- `src/services/UserService.ts` - Good example of class structure, async patterns, error handling
- `src/utils/validation.ts` - Good example of utility functions, parameter naming
- `src/components/Button.tsx` - Good example of React component style, JSDoc comments
- `src/__tests__/UserService.test.ts` - Good example of test structure and assertions

## How to Use This Summary

1. **Before writing code**: Review the MUST FOLLOW section
2. **While coding**: Reference the examples for naming and structure
3. **For specific patterns**: Check the reference files listed above
4. **When unsure**: Look at similar existing code in the codebase

## Re-scan When

- Major refactor occurs
- Team style conventions change
- Significant new files added with different patterns
- After code review feedback about style