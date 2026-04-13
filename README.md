# Balu XP Portfolio

A comprehensive portfolio and experience showcase project.

## 📋 Table of Contents

- [Quick Start](#quick-start)
- [Project Structure](#project-structure)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)

## Quick Start

### Prerequisites

- Git 2.30+
- Node.js 16+ (or your preferred runtime)
- npm/yarn/pnpm

### Installation

```bash
# Clone the repository
git clone https://github.com/balakrishnav171/balu-xp-portfolio.git
cd balu-xp-portfolio

# Install dependencies
npm install

# Start development server
npm run dev
```

### Running Tests

```bash
npm test
```

### Build for Production

```bash
npm run build
```

## Project Structure

```
.
├── src/                 # Source code
├── tests/              # Test files
├── docs/               # Documentation
├── .github/            # GitHub workflows and templates
├── .gitignore          # Git ignore patterns
├── README.md           # This file
├── ARCHITECTURE.md     # System architecture
├── BRANCHING_STRATEGY.md # Git workflow
├── CONTRIBUTING.md     # Contribution guidelines
└── package.json        # Project dependencies
```

## Development

### Local Development

1. Create a feature branch: `git checkout -b feature/your-feature`
2. Make your changes
3. Write or update tests
4. Commit following [conventional commits](https://www.conventionalcommits.org/)
5. Push to your branch
6. Open a Pull Request

See [BRANCHING_STRATEGY.md](./BRANCHING_STRATEGY.md) for detailed workflow.

### Commit Message Format

Follow Conventional Commits:

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types**: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `chore`, `ci`

**Example**:
```
feat(auth): add login functionality

Added JWT-based authentication with refresh tokens.
Fixes #123
```

## Code Style

- Use ESLint for linting
- Use Prettier for formatting
- Follow language-specific conventions
- Run `npm run lint` before committing

## Testing

- Write tests for all new features
- Maintain 80%+ code coverage
- Run `npm test` locally before pushing
- Tests run automatically on PR

## Release Process

1. Merge to `main` via PR
2. Automatic semantic versioning via CI/CD
3. Release notes generated from commit history
4. Artifacts published to releases

## Reporting Issues

Found a bug? Please [open an issue](https://github.com/balakrishnav171/balu-xp-portfolio/issues) with:

- Clear description of the problem
- Steps to reproduce
- Expected vs actual behavior
- Environment details (OS, Node version, etc.)

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md) for guidelines.

## License

This project is licensed under the MIT License - see LICENSE file for details.

## Contact & Support

For questions or support, please open an issue or reach out through GitHub Discussions.

---

**Last Updated**: 2026-04-13
