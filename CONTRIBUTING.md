# Contributing to Balu XP Portfolio

Thank you for considering contributing to this project! This document provides guidelines and instructions for contributing.

## Code of Conduct

This project adheres to a code of conduct that promotes a welcoming and inclusive environment for all contributors. We expect all participants to:

- Be respectful and inclusive
- Welcome newcomers
- Focus on constructive criticism
- Respect differing opinions
- Report unacceptable behavior

## Getting Started

### Prerequisites

- Git
- Node.js 16+
- npm/yarn/pnpm

### Fork and Clone

1. Fork the repository on GitHub
2. Clone your fork locally:
   ```bash
   git clone https://github.com/YOUR_USERNAME/balu-xp-portfolio.git
   cd balu-xp-portfolio
   ```

3. Add upstream remote:
   ```bash
   git remote add upstream https://github.com/balakrishnav171/balu-xp-portfolio.git
   ```

### Setup Development Environment

```bash
# Install dependencies
npm install

# Create .env.local from example
cp .env.example .env.local

# Start development server
npm run dev
```

## Making Changes

### 1. Create a Feature Branch

```bash
git fetch upstream
git checkout -b feature/your-feature-name upstream/develop
```

See [BRANCHING_STRATEGY.md](./BRANCHING_STRATEGY.md) for naming conventions.

### 2. Make Your Changes

- Write clean, readable code
- Follow the existing code style
- Add comments for complex logic
- Keep changes focused and atomic

### 3. Write Tests

```bash
# Run tests
npm test

# Run tests with coverage
npm test -- --coverage
```

- Write tests for new features
- Update tests for modified code
- Maintain 80%+ code coverage

### 4. Lint and Format

```bash
# Run linter
npm run lint

# Fix linting issues
npm run lint -- --fix

# Format code
npm run format
```

### 5. Commit Changes

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```bash
git add .
git commit -m "feat: add new feature description"
```

Examples:
- `feat: add dark mode toggle`
- `fix: resolve navigation bug`
- `docs: update README`
- `test: add unit tests for auth service`

### 6. Keep Your Branch Updated

```bash
# Fetch latest changes
git fetch upstream

# Rebase your branch
git rebase upstream/develop

# Or merge if you prefer
git merge upstream/develop
```

### 7. Push Your Changes

```bash
git push origin feature/your-feature-name
```

## Submitting a Pull Request

### Before Opening PR

- [ ] Tests pass: `npm test`
- [ ] Linting passes: `npm run lint`
- [ ] Code is formatted: `npm run format`
- [ ] Commits follow conventions
- [ ] Branch is up to date with `develop`
- [ ] No unrelated changes included

### Opening the PR

1. Push your branch to your fork
2. Visit the main repository
3. Click "Compare & pull request"
4. Fill out the PR template:
   - Clear description of changes
   - Related issue (Closes #123)
   - Type of change
   - Testing performed
   - Screenshots (if UI change)

5. Submit for review

### PR Title Format

```
[TYPE] Descriptive title

Examples:
[FEATURE] Add user authentication
[FIX] Resolve login validation error
[DOCS] Update API documentation
```

### During Review

- Respond to feedback promptly
- Push additional commits (don't rewrite history)
- Mark conversations as resolved when addressed
- Ask for clarification if needed
- Be respectful and collaborative

### After Approval

Once your PR is approved:
- Ensure CI/CD checks pass
- Squash commits if requested
- Merge via GitHub UI (maintainer will merge)
- Delete your branch

## Reporting Issues

### Creating an Issue

Use GitHub Issues to report bugs or suggest features.

### Bug Report Template

```markdown
## Describe the Bug
Clear description of the issue

## Steps to Reproduce
1. Step one
2. Step two
3. Issue occurs

## Expected Behavior
What should happen

## Actual Behavior
What actually happens

## Environment
- OS: [e.g., macOS 12.1]
- Browser: [e.g., Chrome 96]
- Node: [e.g., 16.13.0]
- Version: [e.g., v1.0.0]

## Screenshots
If applicable, add screenshots

## Additional Context
Any other information
```

### Feature Request Template

```markdown
## Description
What would you like to see added?

## Motivation
Why is this feature useful?

## Possible Solution
How might it be implemented?

## Alternatives
Any alternative approaches?

## Additional Context
Any other information
```

## Project Structure

```
src/
├── components/     # Reusable UI components
├── pages/         # Page components
├── services/      # Business logic
├── hooks/         # Custom hooks
├── utils/         # Helper functions
├── types/         # TypeScript definitions
└── constants/     # Constants and config
tests/
├── unit/          # Unit tests
├── integration/   # Integration tests
└── e2e/          # End-to-end tests
```

## Code Style Guide

### JavaScript/TypeScript

```typescript
// Use const/let, not var
const value = 42;

// Use arrow functions
const myFunc = () => {};

// Use descriptive names
const userId = 123;

// Add types
interface User {
  id: number;
  name: string;
}

// Write comments for complex logic
// Calculate compound interest over time
const interest = principal * Math.pow(1 + rate / 100, years);
```

### Naming Conventions

- **Variables/Functions**: camelCase
- **Classes/Interfaces**: PascalCase
- **Constants**: UPPER_SNAKE_CASE
- **Files**: kebab-case or PascalCase (for components)
- **Directories**: kebab-case

### File Organization

```typescript
// 1. Imports
import React from 'react';
import styles from './Component.css';

// 2. Types/Interfaces
interface Props {
  title: string;
}

// 3. Component
const MyComponent: React.FC<Props> = ({ title }) => {
  // Implementation
  return <div>{title}</div>;
};

// 4. Exports
export default MyComponent;
```

## Testing Guidelines

### Unit Tests

```typescript
describe('userService', () => {
  it('should fetch user by id', async () => {
    const user = await userService.getUserById(1);
    expect(user.id).toBe(1);
  });
});
```

- Test one thing per test
- Use descriptive test names
- Follow AAA pattern (Arrange, Act, Assert)

### Coverage Requirements

- Aim for 80%+ overall coverage
- 100% for critical paths
- Cover happy path and error cases

## Performance Considerations

- Avoid unnecessary re-renders
- Lazy load components and routes
- Optimize images
- Use proper caching
- Profile before optimizing

## Security Guidelines

- Never commit secrets (API keys, passwords)
- Use environment variables
- Validate and sanitize input
- Keep dependencies updated
- Use HTTPS
- Follow OWASP guidelines

## Documentation

### Comments

```typescript
// Good: explains why, not what
// Cache user data for 5 minutes to reduce API calls
const cacheTime = 5 * 60 * 1000;

// Bad: obvious from code
// Set x to 10
const x = 10;
```

### README Updates

Update README when you:
- Add new features
- Change setup process
- Modify API endpoints
- Add dependencies

### Inline Documentation

- Add JSDoc comments to functions
- Document complex algorithms
- Explain non-obvious logic

## Commit Message Examples

```
✅ Good Commits:
feat(auth): implement JWT token refresh
fix(api): handle network timeout gracefully
refactor(components): extract button styles
docs: add authentication guide
test: add login form validation tests

❌ Avoid:
Fixed stuff
Updated code
Working on features
```

## Review Process

### What Maintainers Look For

- Code quality and readability
- Test coverage
- Documentation
- Performance impact
- Security considerations
- Adherence to guidelines
- Thoughtful design

### Review Timeline

- First review within 24-48 hours
- Address feedback promptly
- May request changes
- Approval once ready

## Deployment

The project uses automated CI/CD:

1. **Feature Branch**: Runs tests, linting
2. **PR**: Additional checks and code review
3. **Merge to develop**: Deploys to staging
4. **Release to main**: Deploys to production

## Questions or Need Help?

- Open a GitHub Discussion
- Check existing Issues
- Ask in comments on related PRs
- Check documentation

## Recognition

Contributors are recognized in:
- GitHub Contributors page
- Release notes
- CONTRIBUTORS.md (coming soon)

Thank you for contributing! 🎉

---

**Last Updated**: 2026-04-13
