# Woody Studio

Woody's personal portfolio, interactive resume & open-source showcase — **https://woody-studio.com**

## Architecture

- **Source & CI/CD**: GitHub (`oliverwudy0710-hue/woody-studio`) + GitHub Actions (`.github/workflows/deploy.yml`)
- **Hosting**: Google Cloud Compute Engine (`e2-small`, Ubuntu 24.04) behind Caddy 2 with automatic HTTPS
- **Zero-downtime release**: Versioned release directories (`/srv/portfolio/resume/releases/<timestamp>-<sha>`) switched atomically via symlink (`current -> releases/<id>`), retaining the latest 5 releases for instant rollback.

## Required GitHub Secrets

Configure in **Settings → Secrets and variables → Actions**:

- `DEPLOY_SSH_KEY`: Dedicated Ed25519 private key authorized for the `woody` deploy user
- `DEPLOY_HOST`: Server IP or hostname
- `DEPLOY_USER`: `woody`

## License

[MIT](./LICENSE)
