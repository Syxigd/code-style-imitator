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
1. Detect the primary language
2. Scan representative files
3. Extract style patterns
4. Output summary to `.claude/project-style.md`

### Example Output

```markdown
## Style Summary

### MUST Follow
1. Use camelCase for variables - seen in 12/12 files
2. Use PascalCase for classes - seen in 8/8 files
3. Import order: External → Internal → Types

### MUST NOT
1. Don't use snake_case for variables
2. Don't mix import ordering
3. Don't use var keyword

### Reference Files
- src/services/UserService.ts - Good example of class structure
- src/utils/validation.ts - Good example of utility functions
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