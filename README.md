# ai-notes-xyz-deploy

Deployment repository for **AI Notes XYZ** — builds and ships the client + API as a single Docker image.

This repo contains a multi-stage `Dockerfile` that clones, builds, and bundles the two main services into one production container served on port `2000`.

## Architecture

```
ai-notes-xyz-client  (Vite + React + Tailwind)
        +
ai-notes-xyz-api     (Node.js + TypeScript + Express)
        ↓
ai-notes-xyz-deploy  (Docker multi-stage build → single image)
        ↓
  Node 22 production image — API serves built frontend from ./dist
```

Related repositories:

| Repo | Description | URL |
|------|-------------|-----|
| `ai-notes-xyz-client` | Frontend (Vite, React, Tailwind) | https://github.com/thenbthoughts/ai-notes-xyz-client |
| `ai-notes-xyz-api` | Backend API (TypeScript, Express) | https://github.com/thenbthoughts/ai-notes-xyz-api |
| `ai-notes-xyz-deploy` | This repo — Docker deploy | https://github.com/thenbthoughts/ai-notes-xyz-deploy |

## Dockerfile Stages

Defined in `Dockerfile:1-40`:

| Stage | Base | Purpose |
|-------|------|---------|
| `gitclone` | `alpine:latest` | Clones `ai-notes-xyz-client` and `ai-notes-xyz-api` |
| `buildfrontend` | `node:22-trixie-slim` | `npm install` + `npm run build` → `dist/` |
| `buildapi` | `node:22-trixie-slim` | `npm install` (dev), `npm run build` → `build/`, then `npm prune --omit=dev` |
| `production` | `node:22-trixie-slim` | Copies `build/`, `node_modules`, `dist/`, writes `DEPLOY_DATE.txt`, exposes `2000`, runs `npm start` |

The production image installs `bash` (`Dockerfile:30`) and sets `NODE_ENV=production`.

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/) >= 20.10
- Git (only if building locally without the `gitclone` stage)

## Quick Start

### Build and run with Docker

```bash
# Build the image
docker build -t ai-notes-docker .

# Run on port 2000
docker run -p 2000:2000 ai-notes-docker

# Open in browser
# http://localhost:2000
```

### Run with environment variables

```bash
docker run -p 2000:2000 \
  -e NODE_ENV=production \
  -e PORT=2000 \
  ai-notes-docker
```

> Pass any API-required env vars (DB URL, JWT secret, AI keys, etc.) via `-e` or an env file. See the API repo's `.env.sample` / docs for the full list.

```bash
docker run -p 2000:2000 --env-file .env ai-notes-docker
```

## Self-Hosting

See full guide at [ai-notes.xyz/docs/selfhost/selfhost-coolify](https://ai-notes.xyz/docs/selfhost/selfhost-coolify).

For **Coolify** / PaaS deployments:

1. Create a new service from this repository.
2. Set build method to **Dockerfile**.
3. Expose port `2000`.
4. Add required environment variables.
5. Deploy.

## Configuration

| Variable | Required | Description |
|----------|----------|-------------|
| `NODE_ENV` | No | Set to `production` in the image (`Dockerfile:32`) |
| `PORT` | No | Server port, defaults to `2000` |
| API env vars | Depends on API | See `ai-notes-xyz-api` README / `.env.sample` for DB, auth, and AI provider keys |

A `DEPLOY_DATE.txt` is written to `dist/` at build time (`Dockerfile:37`) for cache-busting / version tracking.

## Project Structure

```
.
├── Dockerfile   # Multi-stage build (client + api → production)
└── README.md
```

At runtime inside the container:

```
/app/
├── build/              # Compiled API (from buildapi stage)
├── node_modules/       # Production deps only
├── package.json
└── dist/               # Built frontend (from buildfrontend stage)
    └── DEPLOY_DATE.txt
```

## Development

To work on client or API separately, clone those repos directly:

```bash
# Client
git clone https://github.com/thenbthoughts/ai-notes-xyz-client.git
cd ai-notes-xyz-client && npm install && npm run dev

# API
git clone https://github.com/thenbthoughts/ai-notes-xyz-api.git
cd ai-notes-xyz-api && npm install && npm start
```

Changes are picked up by this deploy repo on the next `docker build` (fresh `git clone` in stage 1).

## Ports

- **2000** — HTTP (API + static frontend). Mapped via `EXPOSE 2000` (`Dockerfile:38`).

## License

No license file currently in this repository. Check the client and API repos for their respective licenses.
