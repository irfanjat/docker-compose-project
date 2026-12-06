# Docker Compose Node.js + MongoDB Demo

A small Docker Compose project that runs a Node.js/Express app alongside a MongoDB container. The app serves a simple status page and connects to MongoDB using the Compose service name.

## Overview

- `app` builds the local Node.js image and exposes the web app on port `3000`.
- `mongo` runs the official MongoDB 6 image.
- MongoDB data is stored in a named Docker volume (`mongo-data`).
- The included GitHub Actions workflow is a template for build/test/push/deploy and requires AWS/ECR/EC2 secrets.

## Architecture

```mermaid
flowchart LR
    B[Browser] -->|http://localhost:3000| A[Node.js + Express app container]
    A -->|mongodb://mongo:27017/myapp| M[(MongoDB container)]
    M --> V[(mongo-data volume)]
```

## Tech Stack

- Node.js 18 (Alpine image)
- Express 4
- Mongoose 7
- MongoDB 6
- Docker / Docker Compose
- GitHub Actions (workflow template)

## Prerequisites

- Docker with Docker Compose plugin (`docker compose`)
- Git

## Quick Start

```bash
git clone https://github.com/irfanjat/docker-compose-project.git
cd docker-compose-project
docker compose up --build
```

Open `http://localhost:3000`.

Expected response:
- Page title/text: `Docker Compose is Working!`
- App log shows a MongoDB connection message.

Stop the stack:

```bash
docker compose down
```

Remove containers and the MongoDB volume:

```bash
docker compose down -v
```

## Usage

Useful commands:

```bash
docker compose up -d --build   # start in background
docker compose ps              # show running services
docker compose logs -f app     # follow app logs
docker compose logs -f mongo   # follow MongoDB logs
docker compose restart         # restart services
```

## Project Structure

```text
.
├── .github/workflows/deploy.yml  # CI/CD workflow template (requires secrets)
├── .gitignore
├── app.js                        # Express app + MongoDB connection
├── docker-compose.yaml           # Compose services (app, mongo, volume)
├── Dockerfile                    # Node.js image build
├── package.json                  # Node dependencies and start script
└── README.md
```

## Verification

Local checks (without Docker):

```bash
node --check app.js
```

Runtime check (with Docker):

```bash
docker compose up --build
# then visit http://localhost:3000
```

## CI/CD Workflow Notes

`.github/workflows/deploy.yml` builds and tests on every push and pull request. ECR push and EC2 deployment run only when valid AWS credentials and deployment secrets are configured; otherwise the deployment stages are skipped with a warning. Required secrets: `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION`, `ECR_REPOSITORY`, `EC2_HOST`, `EC2_USERNAME`, and `EC2_SSH_KEY`. The workflow assumes an ECR repository and EC2 host already exist.

## Limitations

- No automated test suite is included; the workflow performs only a basic container startup/curl check.
- The app has a single route and no authentication/input validation.
- MongoDB credentials and app configuration are hardcoded for local demo use.
