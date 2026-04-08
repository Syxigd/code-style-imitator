#                             Code Style Imitator

Learn and apply the coding style of any project so your code blends seamlessly with existing work.

## Problem

When working in a new or unfamiliar codebase, it's easy to write code that doesn't match the team's existing style. This leads to:

- Code review comments about style inconsistencies
- Time wasted fixing style issues after review
- Embarrassment when the team leader criticizes your code

## Solution

This skill automatically scans any project's codebase to extract style patterns, then provides guidelines to follow when writing new code. The result: code that looks like it was written by the team themselves.

## Features

- **Automatic Style Detection**: Scans code files to extract naming conventions, import organization, function patterns, comment styles, and more
- **Multi-Dimensional Analysis**: Covers 6 key style dimensions:
  - Naming (variables, functions, classes, constants)
  - Import organization (order, grouping, type imports)
  - Function structure (length, parameters, async patterns)
  - Error handling (try/catch style, logging patterns)
  - Comments (inline, block, documentation style)
  - Testing patterns (file naming, structure, assertions)
- **Actionable Guidelines**: Outputs clear MUST follow / MUST NOT rules
- **Reference Examples**: Points to real files in the codebase as examples

## Installation

### Option 1: Clone from GitHub

```bash
git clone https://github.com/Syxigd/code-style-imitator.git
cd code-style-imitator
```

Then add to your Claude Code settings:

```json
{
  "enabledPlugins": {
    "code-style-imitator": true
  }
}
```

### Option 2: Direct Plugin Directory

Place this plugin in your Claude plugins directory:

```
~/.claude/plugins/local/code-style-imitator/
```

Run `/reload-plugins` to activate.

## Usage

### Basic Usage

Invoke the skill before writing code in a project:

```
/code-style-imitator
```

The skill will:
1. Identify the primary language(s)
2. Scan representative code files
3. Extract patterns across all dimensions
4. Output a style summary

### With Specific Project

```
/code-style-imitator --project /path/to/project
```

### Output Location

Style summaries are saved to `.claude/project-style.md` in the project directory.

## Example Output

```markdown
## Style Summary for payment-service

### Naming Conventions
- Variables: camelCase → `const orderCount`, `userName`
- Functions: camelCase → `processPayment`, `validateOrder`
- Classes: PascalCase → `PaymentService`, `OrderValidator`
- Constants: SCREAMING_SNAKE_CASE → `MAX_RETRY_COUNT`

### MUST Follow When Writing Code
1. Use camelCase for all variables and functions - seen in 47 files
2. PascalCase for classes and types - seen in 23 files
3. External imports first, then internal - seen in 35 files
4. Async/await for all async operations - seen in 28 files

### MUST NOT
1. snake_case for variables - never observed in codebase
2. Functions over 50 lines - all observed functions under 40 lines
3. Mixed import ordering - consistent pattern across all files

### Reference Files
- `src/services/PaymentService.ts` - Good example of async patterns
- `src/utils/validation.ts` - Good example of function structure
```

## When to Use

- Starting work in a new project
- Before writing code in unfamiliar codebases
- After receiving feedback about style inconsistencies
- When extending existing code

## When NOT to Use

- Project has explicit style guide in CLAUDE.md
- Writing code in your personal project
- Making only trivial changes

## Re-scanning

Re-run the skill when:
- Significant codebase changes occur
- After major refactor
- Team style conventions evolve

## Compatibility

Works with Claude Code CLI, desktop app, and IDE extensions.

## License

MIT License - feel free to use and modify for your needs.

## Contributing

Contributions welcome! Please:
1. Fork the repository
2. Create a feature branch
3. Submit a pull request

## Author

Created by sunyuxin

## Support

If you encounter issues or have suggestions, please open an issue on GitHub.