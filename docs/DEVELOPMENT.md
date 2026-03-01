# Development Guide

This guide covers everything needed to set up a local development environment, make changes, and run tests for Subnet Canvas.

## Prerequisites

- **Node.js 20.x** (use [NVM](https://github.com/nvm-sh/nvm) — version pinned in `.nvmrc`)
- **npm** (bundled with Node.js)
- **Git**

> **Tip:** A [Dev Container](.devcontainer/devcontainer.json) is provided for a fully-configured environment in VS Code or GitHub Codespaces with no manual setup required.

## Quick Start

```bash
# Clone the repository
git clone https://github.com/abunnyuk/visualsubnetcalc.git
cd visualsubnetcalc

# Use the correct Node.js version
nvm use

# Install dependencies
cd src
npm install

# Build Bootstrap CSS
npm run build

# Start local dev server (http://localhost:8080)
npm start
```

Open http://localhost:8080 in your browser.

## Project Scripts

All scripts are run from the `src/` directory:

| Script                 | Command                      | Description                                       |
| ---------------------- | ---------------------------- | ------------------------------------------------- |
| Install dependencies   | `npm install`                | Installs packages and globally installs Dart Sass |
| Build                  | `npm run build`              | Compiles SCSS → CSS and copies lz-string.min.js   |
| Start server           | `npm start`                  | Serves `dist/` on http://localhost:8080           |
| Start HTTPS server     | `npm run local-secure-start` | Serves `dist/` on https://localhost:8443          |
| Setup TLS certificates | `npm run setup:certs`        | Generates local TLS certs via mkcert              |
| Run tests              | `npm test`                   | Runs all Playwright tests                         |

## Development Workflow

### Making Changes

1. **HTML changes** — Edit `dist/index.html` directly
2. **JavaScript changes** — Edit `dist/js/main.js` directly
3. **CSS changes** — Edit either:
   - `dist/css/main.css` for application-specific styles
   - `src/scss/custom.scss` for Bootstrap customisations (run `npm run build` after)
4. **No hot-reloading** — Refresh your browser manually after changes

### Testing with HTTPS

Some features (e.g., `clipboard.writeText()`) require a secure context. To test locally with HTTPS:

```bash
# Install mkcert (macOS)
brew install mkcert

# Or on Linux: https://github.com/FiloSottile/mkcert#linux

# Generate local CA and certificates
mkcert -install
cd src
npm run setup:certs

# Start HTTPS server
npm run local-secure-start
```

Open https://localhost:8443 in your browser.

## Running Tests

Tests use [Playwright](https://playwright.dev/) for end-to-end browser testing:

```bash
cd src

# Install Playwright browsers (first time only)
npx playwright install --with-deps

# Ensure certs are set up (tests use HTTPS server)
npm run setup:certs

# Run all tests
npm test

# Run a specific test file
npx playwright test tests/subnet-basic.spec.ts

# Run tests in headed mode (visible browser)
npx playwright test --headed

# Run tests with UI mode (interactive)
npx playwright test --ui

# View the HTML test report
npx playwright show-report
```

### Test Configuration

- Tests run against `https://localhost:8443`
- Configured browsers: Chromium, Firefox, WebKit
- CI runs with 2 retries and a single worker
- Reports are uploaded as GitHub Actions artefacts

### Test Suites

| File                        | Covers                                    |
| --------------------------- | ----------------------------------------- |
| `default-homepage.spec.ts`  | Initial page load and default state       |
| `subnet-basic.spec.ts`      | Core subnet calculation correctness       |
| `deep-functional.spec.ts`   | Complex subnet splitting and operations   |
| `import-export.spec.ts`     | JSON/CSV import and export round-trips    |
| `url-sharing.spec.ts`       | URL-based sharing with LZString encoding  |
| `ui-usage.spec.ts`          | User interaction workflows                |
| `ui-error-handling.spec.ts` | Invalid input and error boundary handling |
| `bug-fixes.spec.ts`         | Regression tests for resolved bugs        |

## Docker Development

Build and run the application locally in a container:

```bash
# Build the image
docker build -t subnetcanvas .

# Run the container (port 8080)
docker run -d -p 8080:8080 --name subnetcanvas subnetcanvas

# Stop and remove
docker stop subnetcanvas && docker rm subnetcanvas
```

## Troubleshooting

### `sass` command not found

The `postinstall` script installs Sass globally. If this fails, install manually:

```bash
npm install -g sass@1.77.6
```

### Playwright browsers not installed

```bash
cd src
npx playwright install --with-deps
```

### Certificate errors in tests

Ensure certs are generated before running tests:

```bash
cd src
npm run setup:certs
```

### Port already in use

```bash
lsof -ti:8080 | xargs kill -9   # HTTP server
lsof -ti:8443 | xargs kill -9   # HTTPS server
```
