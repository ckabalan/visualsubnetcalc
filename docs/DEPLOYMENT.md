# Deployment Guide

Subnet Canvas can be deployed in several ways. This document covers all supported deployment methods.

## Deployment Methods

| Method    | Best For                    | Infrastructure                  |
| --------- | --------------------------- | ------------------------------- |
| Docker    | Self-hosting, local testing | Docker / Docker Compose         |
| Static    | Any static hosting provider | Manual file copy                |

## Docker Deployment

### Pre-built Image

```bash
docker run -d -p 8080:8080 --name subnetcanvas subnetcanvas:latest
```

### Available Tags

| Tag       | Source                             |
| --------- | ---------------------------------- |
| `latest`  | Most recent semver tag from `main` |
| `develop` | Latest build from `develop` branch |
| `v1.x.x`  | Specific version from git tag      |

### Building Your Own Image

```bash
docker build -t subnetcanvas .
docker run -d -p 8080:8080 --name subnetcanvas subnetcanvas
```

### Docker Compose

```yaml
services:
  subnetcanvas:
    image: subnetcanvas:latest
    ports:
      - "8080:8080"
    restart: unless-stopped
```

### Container Details

- Base image: `nginxinc/nginx-unprivileged:stable-alpine`
- Exposed port: `8080`
- Runs as non-root `nginx` user
- Multi-arch: `linux/amd64`, `linux/arm64`

## Static Hosting

The `dist/` directory contains the complete application and can be served by any static hosting provider:

1. Build the project (see [Development Guide](DEVELOPMENT.md))
2. Upload the entire `dist/` folder to your hosting provider
3. Configure your web server to serve `index.html` as the default document

Compatible with: Netlify, Vercel, GitHub Pages, Cloudflare Pages, or any web server.
