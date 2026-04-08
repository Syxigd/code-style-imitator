# Contributing to Code Style Imitator

Thank you for your interest in contributing! This document provides guidelines for contributing to the project.

## How to Contribute

### Reporting Issues

If you find a bug or have a suggestion:

1. Check existing issues to avoid duplicates
2. Create a new issue with:
   - Clear title describing the problem
   - Steps to reproduce (for bugs)
   - Expected vs actual behavior
   - Your environment (OS, Claude Code version)

### Submitting Changes

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature-name`
3. Make your changes
4. Test thoroughly
5. Commit with clear messages: `git commit -m "Add feature: description"`
6. Push to your fork
7. Create a Pull Request with:
   - Clear description of changes
   - Reference to related issues
   - Any breaking changes noted

## Development Guidelines

### Skill Development

When modifying the skill:

1. Follow the TDD approach from `superpowers:writing-skills`
2. Test with pressure scenarios before finalizing
3. Update SKILL.md with clear examples
4. Keep descriptions focused on "when to use", not workflow
5. Maintain keyword coverage for discoverability

### Code Style

- Use clear, descriptive names
- Add comments for non-obvious logic
- Keep examples concise and runnable
- Test across different project types

### Documentation

- Update README.md for user-facing changes
- Update CHANGELOG.md with version notes
- Keep examples current and accurate

## Testing Your Changes

Before submitting:

1. Test the skill with different project types:
   - TypeScript/JavaScript projects
   - Python projects
   - Go projects
   - Mixed language projects

2. Verify output format and clarity
3. Check that style detection is accurate
4. Ensure guidelines are actionable

## Pull Request Process

1. Update documentation as needed
2. Add entry to CHANGELOG.md
3. Ensure all tests pass
4. Request review from maintainers
5. Address feedback promptly

## Questions?

Open an issue with the `question` label or start a discussion.

Thank you for contributing!