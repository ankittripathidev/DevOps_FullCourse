# Day 4 – GitHub Actions: Matrix Workflows

## 1. `matrix-demo.yml` – Test Multiple Go Versions

``` yaml
name: Matrix-Demo

on:
  workflow_dispatch:

jobs:
  code-format:
    runs-on: ubuntu-latest

    strategy:
      # Continue the other matrix jobs even if one version fails.
      fail-fast: false
      matrix:
        go-ver: ["1.24", "1.25", "1.26"]

    steps:
      - name: Checkout Code
        uses: actions/checkout@v7

      - name: Setup Go
        uses: actions/setup-go@v7
        with:
          go-version: ${{ matrix.go-ver }}
          cache-dependency-path: ./backend/go.sum

      - name: Check Go Formatting
        run: |
          if [ -n "$(gofmt -l .)" ]; then
            echo "Go formatting issues found!"
            gofmt -l .
            exit 1
          fi
        working-directory: ./backend

      - name: Go-lang Linter
        uses: golangci/golangci-lint-action@v9
        with:
          version: v2.13
          working-directory: ./backend

      - name: Run Go Vet
        run: go vet ./...
        working-directory: ./backend

      - name: Run Tests
        run: go test -v -race ./...
        working-directory: ./backend
```

---

## 2. `matrix-ci.yml` – Frontend, Backend & Docker Build

``` yaml
name: Matrix-CI

on:
  push:
    branches:
      - main

jobs:
  # JOB 1: FRONTEND CI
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

  # JOB 2: BACKEND CI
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

  # JOB 3: DOCKER BUILD & PUSH
  docker-build-push:
    name: Docker - Build & Push
    runs-on: ubuntu-latest

    needs:
      - frontend-ci
      - backend-ci

    strategy:
      matrix:
        folder: ["frontend", "backend"]

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v7

      - name: Login to DockerHub
        uses: docker/login-action@v4
        with:
          username: ${{ vars.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Build & Push Docker Image
        uses: docker/build-push-action@v7
        with:
          context: ./${{ matrix.folder }}
          push: true
          tags: ${{ vars.DOCKERHUB_USERNAME }}/devboard-${{ matrix.folder }}:latest

  # JOB 4: DEPLOY
  deploy:
    name: CD - Deploy Application
    needs:
      - frontend-ci
      - backend-ci
      - docker-build-push

    uses: ./.github/workflows/matrix-cd.yml
    secrets: inherit
```

---

## 3. `matrix-cd.yml` – Reusable Deployment Workflow

``` yaml
name: Matrix-CD

on:
  workflow_call:

jobs:
  deploy:
    runs-on: self-hosted

    steps:
      - name: Checkout Code
        uses: actions/checkout@v7

      - name: Copy Example env to Main env
        run: cp .env.example .env

      - name: Docker Login
        uses: docker/login-action@v4
        with:
          username: ${{ vars.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Deploy with Docker Compose
        run: |
          docker compose pull
          docker compose up -d
```
