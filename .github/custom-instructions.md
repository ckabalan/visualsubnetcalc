# Subnet Canvas — Copilot Custom Instructions

## What This Is

Subnet Canvas (`subnetcanvas.com`) is a vanilla JS/HTML/CSS single-page application for visual IPv4 subnet design. Fork of [ckabalan/visualsubnetcalc](https://github.com/ckabalan/visualsubnetcalc).

## Critical Constraints

- **Edit `dist/` files directly** — `dist/index.html`, `dist/js/main.js`, `dist/css/main.css` are the source files. No transpilation or bundling.
- **SCSS only** — Run `cd src && npm run build` only when changing `src/scss/custom.scss`.
- **No framework** — Vanilla JS (ES6+), Bootstrap 5, jQuery. No React/Vue/TypeScript in app code.
- **All npm commands run from `src/`**, not the repo root.

## File Map

| Purpose            | Path                        |
| ------------------ | --------------------------- |
| HTML               | `dist/index.html`           |
| JavaScript         | `dist/js/main.js`           |
| App CSS            | `dist/css/main.css`         |
| Bootstrap SCSS     | `src/scss/custom.scss`      |
| Tests              | `src/tests/*.spec.ts`       |

## Operating Modes

Standard, AWS, Azure, OCI — each has different reserved address counts and minimum subnet sizes. Always handle all four.

## URL Sharing

LZString-compressed coordinate-based format. Two versions (v1, v2). Maintain backward compatibility when touching serialisation.

## Testing

```bash
cd src && npm test   # Playwright E2E, https://localhost:8443, Chromium/Firefox/WebKit
```
