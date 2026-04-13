# Git Branching Strategy

This document outlines the branching strategy and git workflow used in the Balu XP Portfolio project. We follow a **Git Flow** variant optimized for continuous deployment.

## Table of Contents

- [Branch Types](#branch-types)
- [Branch Naming Conventions](#branch-naming-conventions)
- [Workflow](#workflow)
- [Commit Guidelines](#commit-guidelines)
- [Pull Requests](#pull-requests)
- [Release Process](#release-process)
- [Hotfixes](#hotfixes)

## Branch Types

### `main` (Production)
- **Purpose**: Production-ready code
- **Protection**: ✅ Requires PR reviews and passing checks
- **Deployment**: Automatic to production
- **Creation**: From `develop` via release PR
- **Naming**: `main` (fixed)

### `develop` (Integration)
- **Purpose**: Integration branch for features
- **Protection**: ✅ Requires PR reviews
- **Deployment**: Automatic to staging
- **Creation**: Initial setup from `main`
- **Naming**: `develop` (fixed)

### `feature/*` (Feature Development)
- **Purpose**: New features and enhancements
- **Created From**: `develop`
- **Example**: `feature/user-authentication`, `feature/dark-mode`
- **Merged Back To**: `develop` via PR
- **Cleanup**: Delete after merge

### `bugfix/*` (Bug Fixes)
- **Purpose**: Fix bugs in `develop`
- **Created From**: `develop`
- **Example**: `bugfix/login-form-validation`, `bugfix/memory-leak`
- **Merged Back To**: `develop` via PR
- **Cleanup**: Delete after merge

### `hotfix/*` (Production Fixes)
- **Purpose**: Critical fixes for production
- **Created From**: `main`
- **Example**: `hotfix/security-vulnerability`
- **Merged Back To**: Both `main` and `develop`
- **Cleanup**: Delete after merge

### `docs/*` (Documentation)
- **Purpose**: Documentation updates
- **Created From**: `develop`
- **Example**: `docs/architecture-guide`, `docs/api-documentation`
- **Merged Back To**: `develop`
- **Cleanup**: Delete after merge

### `chore/*` (Maintenance)
- **Purpose**: Maintenance, dependency updates, tooling
- **Created From**: `develop`
- **Example**: `chore/update-dependencies`, `chore/configure-ci`
- **Merged Back To**: `develop`
- **Cleanup**: Delete after merge

## Branch Naming Conventions

### General Rules
- Use lowercase with hyphens (kebab-case)
- Be descriptive and concise
- Include reference to issue/ticket if applicable
- Maximum 50 characters

### Format
```
<type>/<scope>-<description>
```

### Examples
```
✅ feature/user-authentication
✅ feature/gh-123-dark-mode
✅ bugfix/fix-null-pointer-error
✅ hotfix/security-patch
✅ docs/api-documentation
✅ chore/upgrade-dependencies

❌ feature/new-thing
❌ Feature/User_Authentication
❌ f/auth (too short)
❌ feature/implement-a-brand-new-user-authentication-system-with-oauth (too long)
```

## Workflow

### Creating a New Feature

```bash
# Update develop branch
git checkout develop
git pull origin develop

# Create feature branch
git checkout -b feature/your-feature-name

# Make changes and commit
git add .
git commit -m "feat: describe your change"

# Push to remote
git push -u origin feature/your-feature-name
```

### Opening a Pull Request

1. Push your branch to GitHub
2. Open a PR from your branch → `develop`
3. Fill out PR template with:
   - Description of changes
   - Related issue/ticket
   - Type of change (feature/fix/docs)
   - Testing performed
   - Screenshots if applicable

### Code Review Process

1. **Automated Checks**: All CI/CD checks must pass
2. **Peer Review**: At least 1 approval required
3. **Maintainer Review**: Project maintainer approval needed
4. **Discussions**: Address any comments/suggestions
5. **Approval & Merge**: Merge when approved

### Merging a PR

```bash
# Ensure branch is up to date
git fetch origin
git rebase origin/develop

# After PR approval, merge via GitHub UI
# Select "Squash and merge" or "Create a merge commit" based on PR size

# Delete remote branch (usually done via GitHub UI)
git push origin --delete feature/your-feature-name

# Delete local branch
git branch -d feature/your-feature-name
```

## Commit Guidelines

### Commit Message Format

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <subject>

<body>

<footer>
```

### Types

- **feat**: New feature
- **fix**: Bug fix
- **docs**: Documentation changes
- **style**: Code style changes (formatting, semicolons, etc.)
- **refactor**: Code refactoring without changing behavior
- **perf**: Performance improvements
- **test**: Adding or updating tests
- **chore**: Build, dependencies, tooling
- **ci**: CI/CD configuration changes

### Examples

```
feat(auth): add JWT token refresh mechanism
fix(api): handle null response in user endpoint
docs: update installation instructions
refactor(components): simplify button component
perf: optimize image loading with lazy loading
test: add unit tests for auth service
chore: update dependencies to latest versions
ci: configure GitHub Actions workflow
```

### Best Practices

- Write descriptive commit messages
- Keep commits atomic and focused
- Use imperative mood in subject ("add" not "added")
- Reference issues: `Fixes #123` or `Closes #456`
- Limit subject to 50 characters
- Keep body to 72 characters per line

## Pull Requests

### PR Template

```markdown
## Description
Brief description of changes

## Type of Change
- [ ] New feature
- [ ] Bug fix
- [ ] Documentation update
- [ ] Breaking change

## Related Issue
Closes #123

## Testing
Describe testing performed

## Screenshots (if applicable)
Add screenshots for UI changes

## Checklist
- [ ] Tests added/updated
- [ ] Documentation updated
- [ ] Follows code style guidelines
- [ ] No breaking changes
```

### PR Naming Convention

```
[TYPE] Descriptive title

Examples:
[FEATURE] Add user authentication
[FIX] Resolve login form validation
[DOCS] Update installation guide
[REFACTOR] Simplify button component
```

### PR Review Checklist

- [ ] Code quality and style
- [ ] Tests coverage
- [ ] Documentation accuracy
- [ ] Performance impact
- [ ] Security considerations
- [ ] No breaking changes

## Release Process

### Creating a Release

1. **Prepare Release Branch**
   ```bash
   git checkout -b release/v1.2.0 develop
   ```

2. **Update Version Numbers**
   - Update `package.json` version
   - Update changelog

3. **Create Release PR**
   - Target: `main`
   - Title: `[RELEASE] v1.2.0`
   - Include release notes

4. **Merge to Main**
   - Requires approval
   - Automatic deployment to production
   - Tag version: `git tag -a v1.2.0`

5. **Merge Back to Develop**
   ```bash
   git checkout develop
   git merge --no-ff release/v1.2.0
   git push origin develop
   ```

6. **Delete Release Branch**
   ```bash
   git branch -d release/v1.2.0
   ```

## Hotfixes

### For Critical Production Issues

```bash
# Create hotfix from main
git checkout -b hotfix/issue-description main

# Make fix and commit
git add .
git commit -m "fix: critical issue fix"

# Push and create PR to main
git push -u origin hotfix/issue-description
```

### Hotfix Process

1. Create PR to `main` with hotfix
2. After merge to `main`, create PR from `main` → `develop`
3. Ensure tests pass
4. Tag the release

## Protection Rules

### For `main` Branch
- ✅ Require pull request reviews (1+ approval)
- ✅ Require status checks to pass
- ✅ Require branches to be up to date
- ✅ Dismiss stale reviews
- ✅ Require code owner reviews
- ✅ Restrict who can push

### For `develop` Branch
- ✅ Require pull request reviews (1+ approval)
- ✅ Require status checks to pass
- ✅ Require branches to be up to date
- ✅ Dismiss stale reviews

## Useful Commands

```bash
# List all branches
git branch -a

# Delete local branch
git branch -d feature/name

# Delete remote branch
git push origin --delete feature/name

# Rename branch
git branch -m old-name new-name
git push origin -u new-name
git push origin --delete old-name

# Rebase on latest develop
git fetch origin
git rebase origin/develop

# View commit history
git log --oneline --graph --decorate --all

# Squash commits
git rebase -i HEAD~3

# Cherry-pick a commit
git cherry-pick <commit-hash>
```

## FAQ

**Q: Can I commit directly to `main`?**
A: No. `main` is protected and requires PR reviews.

**Q: What if my feature is taking a long time?**
A: Keep your branch updated with `develop` and make smaller PRs.

**Q: Can I rewrite history on my feature branch?**
A: Yes, but not on shared branches (`main`, `develop`).

**Q: What's the difference between merge and rebase?**
A: Merge keeps history, rebase rewrites it. Use merge for PRs, rebase locally.

## Resources

- [Git Flow Cheatsheet](https://danielkummer.github.io/git-flow-cheatsheet/)
- [Conventional Commits](https://www.conventionalcommits.org/)
- [GitHub Flow Guide](https://guides.github.com/introduction/flow/)

---

**Last Updated**: 2026-04-13
