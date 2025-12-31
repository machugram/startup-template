# Contributing to This Project

First off, thank you for considering contributing to our project! 🎉

## Code of Conduct

By participating in this project, you agree to maintain a respectful and inclusive environment for all contributors.

## How to Contribute

### Reporting Bugs

Before creating a bug report, please check existing issues. When creating a bug report, include:

- **Clear title and description**
- **Steps to reproduce**
- **Expected vs actual behavior**
- **Environment details** (OS, browser, version)
- **Screenshots** (if applicable)

Use the bug report template provided.

### Suggesting Features

Feature suggestions are welcome! Please:

- **Check existing feature requests** to avoid duplicates
- **Explain the use case** - why is this needed?
- **Describe the solution** you envision
- **Consider alternatives** you've thought about

Use the feature request template provided.

### Code Contributions

1. **Fork the repository**
2. **Create a feature branch** (`git checkout -b feature/amazing-feature`)
3. **Make your changes**
4. **Write/update tests**
5. **Run the test suite** (`npm test`)
6. **Commit your changes** (see commit message guidelines below)
7. **Push to your fork** (`git push origin feature/amazing-feature`)
8. **Open a Pull Request**

## Development Setup

```bash
# Clone your fork
git clone https://github.com/YOUR_USERNAME/project.git
cd project

# Install dependencies
npm install

# Copy environment variables
cp .env.example .env

# Run tests
npm test

# Start development server
npm run dev
```

## Commit Message Guidelines

We follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <subject>

<body>

<footer>
```

### Types

- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation only
- `style`: Formatting, missing semicolons, etc.
- `refactor`: Code restructuring
- `perf`: Performance improvement
- `test`: Adding tests
- `build`: Build system changes
- `ci`: CI/CD changes
- `chore`: Other changes

### Examples

```
feat(auth): add social login support

Implemented OAuth2 integration for Google and GitHub login.

Closes #123
```

```
fix(api): resolve timeout on large file uploads

Increased timeout limit and added progress tracking.

Fixes #456
```

## Code Style

- Run `npm run lint` before committing
- Run `npm run format` to auto-format code
- Follow existing code patterns
- Write meaningful variable and function names
- Add comments for complex logic
- Keep functions small and focused

## Testing

- Write tests for new features
- Update tests for changed functionality
- Aim for >80% code coverage
- Run full test suite before submitting PR
- Include both unit and integration tests

### Running Tests

```bash
# All tests
npm test

# Watch mode
npm run test:watch

# Coverage
npm run test:coverage

# Specific test
npm test -- path/to/test.spec.ts
```

## Pull Request Process

1. **Ensure CI passes** - All automated checks must be green
2. **Update documentation** - README, API docs, etc.
3. **Add tests** - Demonstrate your changes work
4. **Keep changes focused** - One feature/fix per PR
5. **Write clear PR description** - Use the PR template
6. **Request reviews** - Tag appropriate reviewers
7. **Address feedback** - Respond to review comments
8. **Squash commits** - Before merging (if requested)

### PR Checklist

- [ ] Code follows project style guidelines
- [ ] Self-reviewed my own code
- [ ] Commented hard-to-understand areas
- [ ] Updated documentation
- [ ] No new warnings generated
- [ ] Added tests that prove fix/feature works
- [ ] All tests pass locally
- [ ] Dependent changes merged

## Project Structure

```
project/
├── .github/           # GitHub configuration
│   ├── agents/        # AI agent personas
│   ├── design/        # Design system & architecture
│   ├── tools/         # Development tools
│   └── workflows/     # CI/CD workflows
├── src/               # Source code
├── tests/             # Test files
├── docs/              # Documentation
├── scripts/           # Utility scripts
└── config/            # Configuration files
```

## Getting Help

- **Documentation:** Check the `/docs` folder
- **Issues:** Search existing issues
- **Discussions:** GitHub Discussions for questions
- **Chat:** [Discord/Slack link]
- **Email:** dev@example.com

## Recognition

Contributors are recognized in:
- CONTRIBUTORS.md file
- Release notes
- Project documentation

## License

By contributing, you agree that your contributions will be licensed under the same license as the project.

---

Thank you for contributing! 🙏
