# ntqq-sign-server (GHCR Auto-Build)

Automated Docker image builds for [Micuks/ntqq-sign-server](https://github.com/Micuks/ntqq-sign-server), published to GitHub Container Registry (`ghcr.io`).

## How It Works

A GitHub Actions workflow runs every 6 hours (and supports manual `workflow_dispatch`):

1. Resolves the latest commit SHA of `Micuks/ntqq-sign-server@master`.
2. Checks whether `ghcr.io/axycri7/ntqq-sign-server:sha-<short_sha>` already exists in GHCR.
3. If it already exists, the workflow exits immediately without building.
4. If upstream has a new commit, it checks out upstream at that commit, builds the `linux/amd64` Docker image, and pushes it to GHCR with:
   - `latest`
   - `sha-<short_sha>`
   - `<qq-version>` (extracted from upstream `Dockerfile`, e.g. `3.2.36-55123`)

## Usage

```bash
docker pull ghcr.io/axycri7/ntqq-sign-server:latest
docker run -d --name ntqq-sign-server -p 8080:8080 ghcr.io/axycri7/ntqq-sign-server:latest
```

For client configuration and API documentation, see the upstream repository: [Micuks/ntqq-sign-server](https://github.com/Micuks/ntqq-sign-server).
