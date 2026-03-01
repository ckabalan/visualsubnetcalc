# Contributing to Subnet Canvas

Thank you for your interest in contributing! This guide will help you get started.

## Design Tenets

All contributions should align with the project's core design tenets:

1. **Simplicity is king** — The tool should be easy and intuitive for first-time users.
2. **Subnetting is design work** — Promote features that enhance visual clarity and reduce cognitive load.
3. **Users control the data** — We store nothing server-side; provide convenient ways for users to save and share.
4. **Embrace community contributions** — All feedback and pull requests are considered in the context of these tenets.

## Getting Started

1. Fork the repository
2. Create a feature branch from `main`: `git checkout -b feature/your-feature`
3. Set up your development environment (see [Development Guide](docs/DEVELOPMENT.md))
4. Make your changes
5. Run the test suite and ensure all tests pass
6. Commit your changes with a clear, descriptive message
7. Push to your fork and open a Pull Request

## Branch Naming

| Branch Pattern | Purpose                                 |
| -------------- | --------------------------------------- |
| `feature/*`    | New features and enhancements           |
| `fix/*`        | Bug fixes                               |
| `docs/*`       | Documentation changes                   |
| `refactor/*`   | Code refactoring with no feature change |
| `release/*`    | Release preparation                     |

## Commit Messages

Write clear, concise commit messages:

- Use the imperative mood: "Add feature" not "Added feature"
- First line should be ≤ 72 characters
- Reference issue numbers where applicable: `Fix #42 — handle /32 subnet edge case`

## Pull Request Guidelines

- Fill out the PR template completely
- Ensure all Playwright tests pass (`npm test` from `src/`)
- Keep PRs focused — one feature or fix per PR
- Update documentation if your change affects usage or architecture
- Add tests for new functionality
- Screenshots or GIFs for UI changes are appreciated

## What to Contribute

### Good First Contributions

- Bug fixes and edge case handling
- Improved error messages
- Accessibility improvements
- Documentation corrections
- Test coverage for untested scenarios

### Larger Contributions

For significant changes, please open an issue first to discuss the approach before writing code.

## Code Style

- **JavaScript** — Vanilla JS, no framework. Keep it simple and readable.
- **HTML** — Bootstrap 5 components and utilities.
- **CSS** — Use `dist/css/main.css` for application styles; `src/scss/custom.scss` for Bootstrap overrides only.
- **Tests** — Playwright E2E tests in `src/tests/`.

## Running Tests

```bash
cd src
npm install
npx playwright install --with-deps
npm run setup:certs
npm test
```

All tests must pass before a PR will be reviewed. The CI pipeline runs Playwright tests automatically on all PRs.

## Reporting Issues

When reporting issues, please include:

- Browser and version
- Steps to reproduce
- Expected vs actual behaviour
- Screenshots if applicable
- Network configuration being tested (if relevant)

## Licence

By contributing, you agree that your contributions will be licensed under the [MIT Licence](LICENSE).
