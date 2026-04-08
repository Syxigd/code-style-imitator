# Quick Start Guide

Get started with Code Style Imitator in 2 minutes.

## Installation

### Step 1: Clone or Download

```bash
git clone https://github.com/Syxigd/code-style-imitator.git
cd code-style-imitator
```

### Step 2: Add to Claude Code

**Option A: Local Plugin Directory**

```bash
# Copy to Claude plugins directory
cp -r . ~/.claude/plugins/local/code-style-imitator/

# Reload plugins
# In Claude Code, run: /reload-plugins
```

**Option B: GitHub Plugin**

Add to your Claude Code settings:

```json
{
  "enabledPlugins": {
    "code-style-imitator@github:Syxigd/code-style-imitator": true
  }
}
```

## Usage

### Basic: Scan Current Project

```
/code-style-imitator
```

The skill will:
1. Detect primary language and framework
2. Read lint/format config files first (authoritative)
3. Scan 8–12 representative source files
4. Extract patterns across all 9 dimensions
5. Resolve any style conflicts
6. Output summary to `.claude/project-style.md`

### Enterprise Mode (All 9 Dimensions)

```
/code-style-imitator --enterprise
```

Enables architecture, security, and collaboration scanning in addition to standard style dimensions.

### With Specific Project Path

```
/code-style-imitator --project /path/to/project
```

## Style Dimensions Covered

| # | Dimension | What's Extracted |
|---|-----------|-----------------|
| 1 | **Naming** | Variables, functions, classes, constants, files, boolean prefixes |
| 2 | **Imports** | Order, grouping, type imports, path aliases |
| 3 | **Functions** | Length, parameters, async patterns, arrow vs declaration |
| 4 | **Error Handling** | try/catch style, error types, logging patterns |
| 5 | **Comments** | Density, JSDoc style, language (EN/CN), TODO format |
| 6 | **Testing** | File naming, co-location, structure, assertions, mocking |
| 7 | **Architecture** *(Enterprise)* | Layer conventions, module boundaries, config management |
| 8 | **Security Patterns** *(Enterprise)* | Input validation, secret management, DB safety, PII handling |
| 9 | **Collaboration** *(Enterprise)* | Branch naming, commit format, PR templates |

### Example Output

```markdown
# Style Summary: payment-service

Scan Date: 2026-04-08 | Language: TypeScript | Files Scanned: 10
Config Files Found: .eslintrc.json, .prettierrc, commitlint.config.js

## Naming Conventions
- Variables: camelCase — confidence: HIGH (12/12 files)
- Functions: camelCase, verb+noun — confidence: HIGH
- Classes: PascalCase — confidence: HIGH
- Constants: SCREAMING_SNAKE_CASE — confidence: HIGH
- Booleans: is/has prefix — confidence: MEDIUM (8/12 files)

## ✅ MUST Follow
1. camelCase for all variables and functions — 12/12 files (100%)
2. External → Internal → Types import order — 12/12 files (100%)
3. async/await for all async operations — 10/10 async files (100%)
4. JSDoc on all exported functions — 10/12 files (83%)
5. Use `logger` module, never console.log — configured in .eslintrc

## ❌ MUST NOT
1. snake_case for variables — never observed, eslint rule: error
2. Hardcode secrets — use process.env.* only (security pattern)
3. Direct DB access from controllers — layered architecture enforced
4. console.log — eslint no-console: error

## ⚠️ Style Conflicts
- Comment language: 7 files use English, 3 use Chinese → follow English
  (newer files use English consistently)

## Reference Files
- src/services/PaymentService.ts — class structure, async patterns
- src/utils/validation.ts — input validation pattern (zod)
- src/controllers/OrderController.ts — layer boundary example
```

## Next Steps

1. **Review the summary** - Check `.claude/project-style.md`
2. **Reference examples** - Look at files listed in "Reference Files"
3. **Write code** - Follow the MUST FOLLOW rules
4. **Pass review** - Your code will match team style

## Common Questions

**Q: How often should I re-scan?**
A: Re-scan after major refactors or when team style conventions change.

**Q: Does it work with all languages?**
A: Yes! It detects and adapts to TypeScript, Python, Go, Java, and more.

**Q: Can I customize the output?**
A: The skill generates a standard format. You can edit `.claude/project-style.md` manually if needed.

**Q: What if my project has mixed styles?**
A: The skill identifies the most common patterns. If inconsistency is high, consider a team style discussion.

## Troubleshooting

**Skill not found?**
- Run `/reload-plugins` after installation
- Check that plugin.json is in `.claude-plugin/` directory

**No output generated?**
- Ensure project has code files to scan
- Check that primary language is detected correctly

**Output seems incomplete?**
- Try re-scanning with more files
- Check that representative files are in standard locations

## Support

- See [CONTRIBUTING.md](CONTRIBUTING.md) for contribution guidelines
- Open an issue on GitHub for bugs or suggestions
- Check [EXAMPLE_OUTPUT.md](EXAMPLE_OUTPUT.md) for detailed example

## What's Next?

- Read [README.md](README.md) for full documentation
- Check [EXAMPLE_OUTPUT.md](EXAMPLE_OUTPUT.md) to see detailed output
- Review [SKILL.md](skills/code-style-imitator/SKILL.md) for technical details