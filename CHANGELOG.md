# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.0.0] - 2026-04-08

### ✨ Major Enhancement — Enterprise Support

#### New Style Dimensions
- **Dimension 7: Architecture Conventions** — Detects layered vs feature-based structure, module boundary rules, config management patterns (dotenv / Apollo / Nacos / Vault), and API contract style (REST+OpenAPI / GraphQL / gRPC / tRPC)
- **Dimension 8: Security Coding Patterns** — Scans for input validation presence and location, secret management practices (env vars vs hardcoded), parameterized query usage, password hashing algorithms, PII in logs, and private registry usage
- **Dimension 9: Team Collaboration Conventions** — Extracts branch naming patterns, commit message format (Conventional Commits or custom), PR template structure, and lint-staged / husky hook configuration

#### Core Skill Improvements
- **Config-First Analysis**: Lint/format config files (`.eslintrc`, `pyproject.toml`, `.golangci.yml`, `biome.json`, etc.) are now read first as the authoritative source of truth, before scanning source files
- **Executable Bash Commands**: Added concrete shell commands for each phase (environment detection, file selection) so Claude can run them directly without guessing
- **Conflict Resolution Decision Tree**: When mixed styles are detected, applies prioritized rules — lint config > newer files > majority pattern > language community standard
- **Confidence Scoring**: Each detected pattern now rated HIGH / MEDIUM / LOW based on consistency across scanned files
- **Smarter File Selection**: Files ranked by size and recency, not just path matching, to ensure most representative files are analyzed

#### Output Improvements
- Restructured output template with dedicated sections per dimension
- Added `⚠️ Style Conflicts Detected` section for inconsistent codebases
- Added `Config Files Found` field to output header
- Application checklist expanded to cover security and architecture items

#### Enterprise Team Features
- Documented workflow for committing `.claude/project-style.md` to the repo for team sharing
- Added onboarding checklist template
- Added CI/PR template integration examples

### Changed
- SKILL.md restructured with explicit Phase 1 / Phase 2 / Phase 3 execution flow
- README.md updated to reflect all 9 dimensions and enterprise use cases
- Style dimension table expanded from 6 to 9 rows

### Backwards Compatible
- All v1.0.0 output fields preserved
- `.claude/project-style.md` output location unchanged
- Existing invocation (`/code-style-imitator`) unchanged

---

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