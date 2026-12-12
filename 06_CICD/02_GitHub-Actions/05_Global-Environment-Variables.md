# Day 05 – GitHub Actions: Global Environment Variables

## 1. Goal

Use workflow-level (global) environment variables to avoid repeating values across multiple jobs and steps.

**Workflow:** `ci-cd.yml`  
**File Path:** `.github/workflows/ci-cd.yml`  
**Branch:** `feature/environment-variable`

### Workflow Overview

| Workflow | Purpose |
|---|---|
| `ci-cd.yml` | Complete CI/CD workflow using global environment variables |

---

## 2. Complete `ci-cd.yml`

```yaml
# ==========================================================
# Goal: Lint, Test, Build & Push Docker Images to DockerHub
# ==========================================================

# Workflow Name
name: CI/CD - Workflow (with environment variables)

# Workflow Triggers
on:
  push:
    branches:
      - feature/environment-variable

# Global Environment Variables
env:
  DOCKERHUB_USERNAME: ${{ vars.DOCKERHUB_USERNAME }}
  FRONTEND_IMAGE: devboard-frontend
  BACKEND_IMAGE: devboard-backend

# Jobs
jobs:
  # ==========================================================
  # JOB 1: FRONTEND CI
  # ==========================================================
  frontend-ci:
    name: Frontend - Lint & Test
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v7

      - name: Setup Node.js
        uses: actions/setup-node@v7
        with:
          node-version: 24
          cache: npm
          cache-dependency-path: ./frontend/package-lock.json

      - name: Install Dependencies
        run: npm ci
        working-directory: ./frontend

      - name: Run ESLint
        run: npm run lint
        working-directory: ./frontend

      - name: Run Frontend Tests
        run: npm run test
        working-directory: ./frontend

  # ==========================================================
  # JOB 2: BACKEND CI
  # ==========================================================
  backend-ci:
    name: Backend - Lint, Test & Vet
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v7

      - name: Setup Go
        uses: actions/setup-go@v7
        with:
          go-version-file: ./backend/go.mod
          cache-dependency-path: ./backend/go.sum

      - name: Check Go Formatting
        run: |
          files=$(gofmt -l .)
          if [ -n "$files" ]; then
            echo "Files need formatting:"
            echo "$files"
            exit 1
          fi
        working-directory: ./backend

      - name: Run GolangCI-Lint
        uses: golangci/golangci-lint-action@v9
        with:
          version: v2.13
          working-directory: ./backend

      - name: Run Go Vet
        run: go vet ./...
        working-directory: ./backend

      - name: Run Backend Tests
        run: go test -v -race ./...
        working-directory: ./backend

  # ==========================================================
  # JOB 3: DOCKER BUILD & PUSH
  # ==========================================================
  docker-build-push:
    name: Docker - Build & Push
    runs-on: ubuntu-latest

    needs:
      - frontend-ci
      - backend-ci

    # Simple Matrix
    strategy:
      matrix:
        folder: ["frontend", "backend"]

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v7

      - name: Login to DockerHub
        uses: docker/login-action@v4
        with:
          username: ${{ env.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Build & Push Docker Image
        uses: docker/build-push-action@v7
        with:
          context: ./${{ matrix.folder }}
          push: true
          tags: ${{ env.DOCKERHUB_USERNAME }}/${{ matrix.folder == 'frontend' && env.FRONTEND_IMAGE || env.BACKEND_IMAGE }}:latest

  # ==========================================================
  # JOB 4: DEPLOY
  # ==========================================================
  deploy:
    name: CD - Deploy Application
    runs-on: self-hosted

    needs:
      - frontend-ci
      - backend-ci
      - docker-build-push

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v7

      - name: Copy Example env to Main env
        run: cp .env.example .env

      - name: Docker Login
        uses: docker/login-action@v4
        with:
          username: ${{ env.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Pull Latest Images
        run: docker compose pull

      - name: Deploy with Docker Compose
        run: docker compose up -d
```

---

## 3. Global Environment Variables

Global environment variables are declared outside the `jobs` section.

```yaml
env:
  DOCKERHUB_USERNAME: ${{ vars.DOCKERHUB_USERNAME }}
  FRONTEND_IMAGE: devboard-frontend
  BACKEND_IMAGE: devboard-backend
```

These variables are available to all jobs and steps in this workflow.

### Access Global Variables

```yaml
${{ env.DOCKERHUB_USERNAME }}
${{ env.FRONTEND_IMAGE }}
${{ env.BACKEND_IMAGE }}
```

**Important:**
- `env` defines environment variables.
- `vars` reads GitHub configuration variables.
- `secrets` reads sensitive values.
- Workflow-level `env` is available throughout the workflow unless overridden at a lower scope.