# CLAUDE.md - AI Assistant Guide

> This file provides context and guidelines for AI assistants working with this codebase.

## Project Overview

**Repository**: `test`
**Status**: Newly initialized - ready for development
**Created**: 2026-01-28

This is a freshly initialized repository awaiting project setup. The repository currently contains only this CLAUDE.md file as a foundation for AI assistant guidance.

### Getting Started

When beginning development on this repository:
1. Define the project purpose and scope
2. Choose the tech stack (language, framework, tools)
3. Set up the initial project structure
4. Configure development tooling (linting, formatting, testing)
5. Update this CLAUDE.md file to reflect the chosen stack

## Repository Structure

```
.
├── .git/              # Git version control
└── CLAUDE.md          # AI assistant guidelines (this file)
```

### Recommended Structure (to be created)

```
.
├── src/               # Source code
│   ├── components/    # UI components (if applicable)
│   ├── lib/           # Shared utilities
│   └── index.*        # Entry point
├── tests/             # Test files
├── docs/              # Documentation
├── scripts/           # Build and utility scripts
├── .gitignore         # Git ignore rules
├── README.md          # Project documentation
├── CLAUDE.md          # AI assistant guidelines
└── [config files]     # package.json, tsconfig.json, etc.
```

## Tech Stack

**Current**: Not yet configured

### To Be Determined
- **Language**: TypeScript, Python, Go, Rust, etc.
- **Framework**: Based on project requirements
- **Database**: If data persistence is needed
- **Testing**: Jest, pytest, go test, etc.
- **Build Tools**: npm, pip, make, cargo, etc.

## Development Setup

### Prerequisites

To be defined based on chosen tech stack.

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd test

# Further steps depend on the chosen tech stack
```

## Common Commands

| Command | Description |
|---------|-------------|
| `git status` | Check current repository state |
| `git log --oneline` | View commit history |
| `git branch -a` | List all branches |

*Additional commands will be added as the project develops.*

## Code Conventions

### File Naming
- **kebab-case**: For general files (`my-component.ts`, `user-service.py`)
- **PascalCase**: For class/component files (`MyComponent.tsx`, `UserModel.py`)
- **snake_case**: Alternative for Python modules (`my_module.py`)
- **Test files**: `*.test.*`, `*.spec.*`, or `test_*.py`

### Code Style
- Follow the project's linter configuration (to be set up)
- Use meaningful, descriptive variable and function names
- Keep functions small and focused (single responsibility)
- Add comments only for complex or non-obvious logic
- Prefer explicit over implicit code

### Git Commit Messages

Use conventional commits format:
```
type(scope): description

[optional body]

[optional footer]
```

**Types**:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code formatting (no logic changes)
- `refactor`: Code restructuring (no behavior changes)
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

**Examples**:
```
feat(auth): add user login functionality
fix(api): handle null response from external service
docs: update README with setup instructions
refactor(utils): extract date formatting to separate module
```

## Testing Guidelines

### Principles
- Write tests for all new features and bug fixes
- Aim for meaningful coverage, not just high percentages
- Use descriptive test names that explain the expected behavior
- Follow the AAA pattern (Arrange, Act, Assert)

### Test Organization
```
tests/
├── unit/          # Unit tests for individual functions/classes
├── integration/   # Integration tests for combined components
└── e2e/           # End-to-end tests (if applicable)
```

## Architecture Decisions

### Decision Log

| Date | Decision | Rationale |
|------|----------|-----------|
| 2026-01-28 | Initialize repository with CLAUDE.md | Establish AI assistant guidelines from the start |

*Document major architectural decisions here as the project evolves.*

## Key Files Reference

| File | Purpose |
|------|---------|
| `CLAUDE.md` | AI assistant guidelines and codebase documentation |
| `README.md` | Project overview and user documentation (to create) |
| `.gitignore` | Files to exclude from version control (to create) |

## AI Assistant Guidelines

### Best Practices

1. **Read before writing**: Always read existing files before making changes to understand context and patterns
2. **Follow existing patterns**: Match the code style, naming conventions, and architecture already present
3. **Keep changes focused**: Only modify what's necessary for the task at hand
4. **Test your changes**: Run tests after making changes; don't break existing functionality
5. **Commit atomically**: Make small, logical commits that can be reviewed and reverted independently
6. **Update documentation**: Keep CLAUDE.md and other docs current with significant changes

### Things to Avoid

- **Don't add unnecessary dependencies**: Discuss new dependencies before adding them
- **Don't change unrelated code**: Avoid reformatting or refactoring code outside the task scope
- **Don't remove documentation**: Preserve comments, docstrings, and documentation
- **Don't skip tests**: Always run the test suite before committing
- **Don't disable safety checks**: Keep linting rules and type checking enabled
- **Don't over-engineer**: Build for current requirements, not hypothetical futures

### When Starting Work

1. Check `git status` to understand the current state
2. Read relevant files to understand the codebase
3. Plan changes before implementing
4. Make incremental progress with frequent commits
5. Verify changes work as expected

### Code Quality Checklist

Before committing changes, verify:
- [ ] Code follows project conventions
- [ ] No linting errors or warnings
- [ ] All tests pass
- [ ] No sensitive data (secrets, credentials) included
- [ ] Changes are focused and minimal
- [ ] Commit message follows conventional format

## Troubleshooting

### Common Issues

| Issue | Solution |
|-------|----------|
| Git push rejected | Ensure you're on the correct branch and have latest changes |
| Permission denied | Check file permissions and git credentials |
| Merge conflicts | Carefully review conflicts and resolve manually |

*Add project-specific issues as they arise.*

## Additional Resources

- [Git Documentation](https://git-scm.com/doc)
- [Conventional Commits](https://www.conventionalcommits.org/)
- [Keep a Changelog](https://keepachangelog.com/)

---

*Last updated: 2026-01-28*

*This file should be updated as the project evolves to keep AI assistants informed of current practices and conventions.*
