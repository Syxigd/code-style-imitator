# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-04-08

### Added
- Initial release of Code Style Imitator skill
- Automatic style detection across 6 dimensions:
  - Naming conventions (variables, functions, classes, constants)
  - Import organization (order, grouping, type imports)
  - Function structure (length, parameters, async patterns)
  - Error handling (try/catch style, logging patterns)
  - Comments (inline, block, documentation style)
  - Testing patterns (file naming, structure, assertions)
- Style summary output to `.claude/project-style.md`
- Support for multiple programming languages
- Quick reference tables and actionable guidelines
- Integration with Claude Code ecosystem

### Features
- Scans representative code files automatically
- Extracts patterns with concrete examples
- Generates MUST follow / MUST NOT rules
- Points to reference files in codebase
- Saves style summary for future reference

### Documentation
- Comprehensive README with usage examples
- Contributing guidelines
- MIT License
- Plugin configuration files