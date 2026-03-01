# Architecture

This document describes the architecture and technical design of Subnet Canvas.

## Overview

Subnet Canvas is a **vanilla HTML/CSS/JavaScript single-page application (SPA)** with no frontend framework. It runs entirely in the browser with zero server-side logic — all computation happens client-side.

## Directory Structure

```
visualsubnetcalc/
├── dist/                        # Built and authored application files (served directly)
│   ├── index.html               # Main SPA entry point
│   ├── 404.html                 # Custom 404 page
│   ├── robots.txt               # Search engine directives
│   ├── sitemap.xml              # Sitemap for SEO
│   ├── js/
│   │   ├── main.js              # Core application logic (authored directly)
│   │   └── lz-string.min.js     # URL compression library (copied from node_modules)
│   ├── css/
│   │   ├── main.css             # Custom application styles (authored directly)
│   │   └── bootstrap.min.css    # Compiled from src/scss/custom.scss
│   └── icon/                    # Favicons, PWA icons, social images
├── src/                         # Build tooling and tests
│   ├── package.json             # Dependencies and scripts
│   ├── playwright.config.ts     # Test configuration
│   ├── scss/
│   │   └── custom.scss          # Bootstrap SCSS customisation
│   └── tests/                   # Playwright E2E test suites
├── .devcontainer/               # VS Code Dev Container configuration
├── Dockerfile                   # Multi-stage build for nginx container
└── .github/workflows/           # CI/CD pipelines
```

## Key Design Decisions

### No Build Framework

The application is authored directly as `dist/index.html` and `dist/js/main.js`. There is no transpilation, bundling, or framework compilation step for the core application. The only build step is compiling Bootstrap SCSS to CSS and copying the `lz-string` library.

### Client-Side Only

All subnet calculations, URL sharing, import/export, and rendering happen entirely in the browser. No data is sent to or stored on any server, aligning with the "Users control the data" design tenet.

### URL Sharing via LZString Compression

Network designs are serialised into a compact coordinate-based format (tracking the "Nth subnet of size /X within the root network") and compressed using LZString for URL-safe sharing. Two config format versions are supported (v1 and v2).

## Technology Stack

| Component         | Technology                  |
| ----------------- | --------------------------- |
| UI Framework      | Bootstrap 5.3.x             |
| DOM Manipulation  | jQuery 3.7.1 (CDN)          |
| Form Validation   | jquery-validation (CDN)     |
| URL Compression   | lz-string 1.5.x             |
| SCSS Compilation  | Dart Sass 1.77.6            |
| Testing           | Playwright 1.52.x           |
| Container Runtime | nginx-unprivileged (Alpine) |
| Node.js Version   | 20.x (pinned via .nvmrc)    |

## Operating Modes

| Mode     | Min Subnet | Reserved Addresses | Provider Documentation                                                                         |
| -------- | ---------- | ------------------ | ---------------------------------------------------------------------------------------------- |
| Standard | /32        | 2                  | —                                                                                              |
| AWS      | /28        | 5                  | [AWS VPC Docs](https://docs.aws.amazon.com/vpc/latest/userguide/subnet-sizing.html)            |
| Azure    | /29        | 5                  | [Azure VNet FAQ](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-faq) |
| OCI      | /30        | 3                  | [OCI Networking](https://docs.oracle.com/en-us/iaas/Content/Network/Concepts/overview.htm)     |

## Deployment

### Docker

A multi-stage Dockerfile builds the SCSS, then copies the `dist/` directory into an `nginx-unprivileged` container. Published to Docker Hub as `subnetcanvas` with `latest`, `develop`, and semver tags.

## Testing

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
