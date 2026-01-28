# CLAUDE.md - AI Assistant Guide

> This file provides context and guidelines for AI assistants working with this codebase.

## Project Overview

This is a newly initialized repository. Update this section with:
- Project name and description
- Primary purpose and goals
- Target users/audience

## Repository Structure

```
.
├── CLAUDE.md          # AI assistant guidelines (this file)
└── (add directories as project grows)
```

<!-- Update this structure as the project develops -->

## Tech Stack

<!-- Document technologies as they are added -->
- **Language**: (e.g., TypeScript, Python, Go)
- **Framework**: (e.g., React, Express, Django)
- **Database**: (if applicable)
- **Testing**: (e.g., Jest, pytest, go test)
- **Build Tools**: (e.g., npm, webpack, make)

## Development Setup

### Prerequisites

<!-- List required software and versions -->
```bash
# Example:
# node >= 18.0.0
# npm >= 9.0.0
```

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd test

# Install dependencies (update based on project type)
# npm install
# pip install -r requirements.txt
# go mod download
```

### Running Locally

```bash
# Add commands to start the development server
```

## Common Commands

| Command | Description |
|---------|-------------|
| `npm install` | Install dependencies |
| `npm run dev` | Start development server |
| `npm run build` | Build for production |
| `npm test` | Run tests |
| `npm run lint` | Run linter |

<!-- Update this table based on actual project scripts -->

## Code Conventions

### File Naming
- Use kebab-case for file names (e.g., `my-component.ts`)
- Use PascalCase for component files (e.g., `MyComponent.tsx`)
- Test files should be named `*.test.ts` or `*.spec.ts`

### Code Style
- Follow the project's linter configuration
- Use meaningful variable and function names
- Keep functions small and focused
- Add comments for complex logic only

### Git Commit Messages
- Use conventional commits format: `type(scope): description`
- Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`
- Keep messages concise but descriptive
- Reference issue numbers when applicable

## Testing Guidelines

### Running Tests
```bash
# Run all tests
npm test

# Run tests in watch mode
npm test -- --watch

# Run specific test file
npm test -- path/to/test.ts
```

### Writing Tests
- Write tests for all new features
- Maintain test coverage above threshold
- Use descriptive test names
- Follow AAA pattern (Arrange, Act, Assert)

## Architecture Decisions

<!-- Document key architectural decisions as they are made -->

### Decision Log
| Date | Decision | Rationale |
|------|----------|-----------|
| YYYY-MM-DD | Initial project setup | Starting point for development |

## Key Files Reference

<!-- Add important files and their purposes as the project grows -->

| File | Purpose |
|------|---------|
| `CLAUDE.md` | AI assistant guidelines |
| `README.md` | Project documentation |
| `package.json` | Dependencies and scripts |

## AI Assistant Guidelines

### When Working on This Codebase

1. **Read before writing**: Always read existing files before making changes
2. **Follow existing patterns**: Match the code style already present
3. **Keep changes focused**: Only modify what's necessary for the task
4. **Test your changes**: Run tests after making changes
5. **Commit frequently**: Make small, logical commits

### Things to Avoid
- Don't introduce new dependencies without discussion
- Don't change code formatting unrelated to the task
- Don't remove comments or documentation
- Don't skip tests or disable linting rules

### Helpful Commands for AI Assistants

```bash
# Find files by pattern
find . -name "*.ts" -type f

# Search for text in files
grep -r "searchTerm" --include="*.ts"

# Check git status
git status

# View recent commits
git log --oneline -10
```

## Troubleshooting

### Common Issues

<!-- Add common issues and solutions as they arise -->

| Issue | Solution |
|-------|----------|
| Dependencies not installing | Delete node_modules and reinstall |
| Tests failing | Check for pending migrations or seed data |

## Additional Resources

<!-- Add links to relevant documentation -->
- [Project Documentation](./docs/)
- [Contributing Guide](./CONTRIBUTING.md)
- [API Documentation](./docs/api.md)

---

*Last updated: 2026-01-28*

*This file should be updated as the project evolves to keep AI assistants informed of current practices and conventions.*
