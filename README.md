# Woody Studio

Woody's personal homepage, interactive resume & open-source portfolio showcase — **https://woody-studio.com**

## Live Endpoints

- **Primary Homepage & Resume**: `https://woody-studio.com` (`www.woody-studio.com` redirects 301 to apex)
- **Open-Source Static Demos**: `https://demo.woody-studio.com`

## Repository Structure

```text
.
├── .github/workflows/deploy.yml   # Zero-downtime atomic deploy to GCP via SSH
├── site/                          # Static site output deployed to woody-studio.com
│   ├── index.html                 # Homepage entry
│   ├── favicon.svg                # Primary vector browser icon
│   ├── favicon.ico                # Multi-size ICO fallback (16/32/48px)
│   ├── favicon-32x32.png          # 32x32 PNG favicon
│   └── apple-touch-icon.png       # 180x180 iOS/macOS icon
├── LICENSE                        # MIT License
└── README.md
```

## Brand & Icon Spec

- **Mark**: Geometric `W` monogram with emerald spark dot inside a rounded dark slate squircle
- **Palette**: Background `#0f172a` → `#1e293b`, Accent gradient `#38bdf8` (sky) → `#34d399` (emerald)
- **Assets**: `site/favicon.svg`, `site/favicon.ico`, `site/favicon-32x32.png`, `site/apple-touch-icon.png`

## Automated Deployment Architecture

- **CI/CD**: `.github/workflows/deploy.yml` runs automatically on pushes to `main` (touching `site/**` or the workflow file) and supports manual triggers (`workflow_dispatch`).
- **Zero-downtime Release**: Streams a compressed release tarball over SSH to `/srv/portfolio/resume/releases/<timestamp>-<sha>`, atomically swaps `/srv/portfolio/resume/current -> releases/<id>`, retains the latest 5 releases for rollback, and verifies `https://woody-studio.com/` returns HTTP 200.
- **Future Framework Upgrade**: When migrating `site/` to a frontend build tool (Vite / Astro / Next.js static export), add the build step in `.github/workflows/deploy.yml` and point the `tar -C` source directory from `site` to `dist` (keep favicon files in `public/`).

## Required GitHub Secrets

Configure under **Settings → Secrets and variables → Actions**:

- `DEPLOY_SSH_KEY`: Dedicated Ed25519 private key authorized for the deploy user
- `DEPLOY_HOST`: Target server IP or hostname
- `DEPLOY_USER`: Deploy SSH username (`woody`)

## License

[MIT](./LICENSE)
