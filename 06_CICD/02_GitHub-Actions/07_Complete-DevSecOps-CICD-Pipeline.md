# 🚀 DAY 7 – GitHub Actions: Complete DevSecOps CI/CD Pipeline

**Repository:** [Devboard-DevSecOps](https://github.com/ankittripathidev/Devboard-DevSecOps)

## Step 1. Create AWS EC2 Instance

- Instance Name: `GitHub-Action-DevBoard`
- OS: Ubuntu
- RAM: 4 GB
- Architecture: x64

## Serp 2. Install Docker & Docker Compose

```bash
sudo apt update -y
sudo apt upgrade -y

sudo apt install -y docker.io docker-compose-v2

sudo systemctl enable docker
sudo systemctl start docker

sudo usermod -aG docker ubuntu
newgrp docker

docker --version
docker compose version
docker ps
```

## Step 3. Configure Self-Hosted GitHub Actions Runner

Navigate to:

**GitHub Repository → Settings → Actions → Runners → New self-hosted runner**

Select:

- Runner Image: Linux
- Architecture: x64

### Copy and Paste the Instructions below to EC2

```bash
mkdir actions-runner && cd actions-runner
```

Download and extract the runner package using the commands provided by GitHub.

Configure the runner:

```bash
./config.sh --url https://github.com/OWNER/REPOSITORY --token <REGISTRATION_TOKEN>
```

Configuration:

| Setting      | Value             |
| ------------ | ----------------- |
| Runner Group | Default           |
| Runner Name  | `devBoard_runner` |
| Labels       | Default           |
| Work Folder  | `devBoard_work`   |

### Start Runner

For manual execution:

```bash
./run.sh
```

Recommended: Install as a service.

```bash
sudo ./svc.sh install
sudo ./svc.sh start
sudo ./svc.sh status
```

Verify: **GitHub → Settings → Actions → Runners → Idle / Online**

---

## Step 4. SonarQube Community Server Setup

Run SonarQube on EC2:

```bash
docker run -d \
  --name SonarQube-Server \
  --restart always \
  -p 9000:9000 \
  sonarqube:community
```

### Access SonarQube

```text
http://<EC2_PUBLIC_IP>:9000
```

- Allow port `9000` in the EC2 Security Group.
- Default username: `admin`
- Default password: `admin`
- Change the default password after login: `SonarQube@12345`

### Generate SonarQube Token

Navigate to:

**Profile → My Account → Security → Generate Token**

Generate and copy the token.

### Configure GitHub Secrets

Navigate to:

**Repository → Settings → Secrets and variables → Actions**

**Secrets:**

| Name              | Value                            |
| ----------------- | -------------------------------- |
| `SONAR_TOKEN`     | SonarQube authentication token   |
| `DOCKERHUB_TOKEN` | Docker Hub Personal Access Token |

**Variables:**

| Name                 | Value                         |
| -------------------- | ----------------------------- |
| `SONAR_HOST_URL`     | `http://<EC2_PUBLIC_IP>:9000` |
| `EC2_HOST_URL`       | `http://<EC2_PUBLIC_IP>`      |
| `DOCKERHUB_USERNAME` | `ankittripathidocker`         |

---

## **Create SonarQube Configuration File**

Create `sonar-project.properties` in your project root directory.

**File: `sonar-project.properties`**

```properties
# Project Information
sonar.projectKey=devboard
sonar.projectName=DevBoard-DevSecOps
sonar.projectVersion=1.0

# Source Code
sonar.sources=.

# Exclude unnecessary files
sonar.exclusions=**/node_modules/**,**/dist/**,**/build/**,**/.github/**
```

---


## Step 5. Create GitHub Actions Workflows

Create the directory:

```bash
mkdir -p .github/workflows
```

Create the reusable workflows for the following eight goals.

### Goal 1 – Code Quality, Testing & SAST

**File:** `code-quality-tests.yml`

**Frontend:**

- Setup Node.js 24.
- Install dependencies using `npm ci`.
- Run ESLint.
- Execute frontend tests.

**Backend:**

- Setup Go.
- Check formatting using `gofmt`.
- Run `golangci-lint`.
- Execute `go vet`.
- Run backend tests using `go test -v -race ./...`.

**SAST – CodeQL:**

- Analyze JavaScript/TypeScript and Go.
- Perform static application security analysis.
- Upload findings to GitHub Code Scanning.

```yaml
name: Code-Quality-and-Testing

on:
  workflow_call:

jobs:
  code-quality-tests:
    name: Code Quality & Testing
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Code
        uses: actions/checkout@v7

      # FRONTEND
      - name: Setup Node.js
        uses: actions/setup-node@v7
        with:
          node-version: 24
          cache: npm
          cache-dependency-path: frontend/package-lock.json

      - name: Install Frontend Dependencies
        run: npm ci
        working-directory: ./frontend

      - name: Run Frontend Linter
        run: npm run lint
        working-directory: ./frontend

      - name: Run Frontend Tests
        run: npm run test
        working-directory: ./frontend

      # BACKEND
      - name: Setup Go
        uses: actions/setup-go@v7
        with:
          go-version-file: backend/go.mod
          cache-dependency-path: backend/go.sum

      - name: Check Go Formatting
        working-directory: ./backend
        run: |
          if [ -n "$(gofmt -l .)" ]; then
            echo "Go formatting issues found!"
            gofmt -l .
            exit 1
          fi

      - name: Go Linter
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

  # SAST - CODEQL
  code-quality:
    name: SAST - CodeQL
    runs-on: ubuntu-latest

    permissions:
      contents: read
      security-events: write

    steps:
      - name: Checkout Code
        uses: actions/checkout@v7

      - name: Initialize CodeQL
        uses: github/codeql-action/init@v4
        with:
          languages: javascript-typescript, go

      - name: Autobuild
        uses: github/codeql-action/autobuild@v4

      - name: Perform CodeQL Analysis
        uses: github/codeql-action/analyze@v4
```

### Goal 2 – Secrets Scanning

**File:** `secret-scanning.yml`

**Tool: GitLeaks**

- Checkout complete Git history.
- Scan commits for exposed secrets.
- Detect accidentally committed credentials, tokens, and API keys.

```yaml
name: Secrets-Scanning

on:
  workflow_call:

jobs:
  scan-secrets:
    name: GitLeaks Secret Scanning
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Code
        uses: actions/checkout@v7
        with:
          fetch-depth: 0

      - name: GitLeaks Scanner
        uses: gitleaks/gitleaks-action@v3
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

### Goal 3 – Dependency Security Scanning

**File:** `dependencies-scan.yml`

**Frontend – npm audit**

- Install Node.js dependencies.
- Scan npm packages for vulnerabilities.
- Generate frontend vulnerability report.

**Backend – govulncheck**

- Setup Go.
- Install govulncheck.
- Scan Go dependencies and application packages.

**Upload Reports:**

- Upload security reports as GitHub Actions artifacts.
- Retain reports for 5 days.

```yaml
name: Dependency-Security-Scan

on:
  workflow_call:

jobs:
  dependency-scan:
    name: Dependency Security Scan
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Code
        uses: actions/checkout@v7

      - name: Create Reports Directory
        run: mkdir -p reports

      # FRONTEND SCAN
      - name: Setup Node.js
        uses: actions/setup-node@v7
        with:
          node-version: 24
          cache: npm
          cache-dependency-path: frontend/package-lock.json

      - name: Install npm Packages
        run: npm ci
        working-directory: frontend

      - name: Run NPM Vulnerability Scan
        working-directory: frontend
        run: npm audit | tee ../reports/frontend-npm-audit.txt
        continue-on-error: true

      # BACKEND SCAN
      - name: Setup Go
        uses: actions/setup-go@v7
        with:
          go-version-file: backend/go.mod
          cache-dependency-path: backend/go.sum

      - name: Install Go-Vulnerability Check
        run: go install golang.org/x/vuln/cmd/govulncheck@latest

      - name: Run Go-Vulnerability Check
        working-directory: backend
        run: govulncheck ./... | tee ../reports/backend-govulncheck.txt
        continue-on-error: true

      # UPLOAD REPORTS
      - name: Upload Dependency Scan Reports
        if: always()
        uses: actions/upload-artifact@v7
        with:
          name: dependency-scan-report
          path: reports/
          retention-days: 5
```

### Goal 4 – Dockerfile Linting & Image Scanning

**File:** `docker-scan.yml`

**Tools: Hadolint & Trivy**

Uses a matrix strategy for frontend and backend.

**Hadolint:**

- Check Dockerfile syntax and best practices.

**Docker Build:**

- Build frontend and backend images.

**Trivy:**

- Scan OS packages and application libraries.
- Detect HIGH and CRITICAL vulnerabilities.
- Ignore vulnerabilities without available fixes.
- Fail the job for matching vulnerabilities.

```yaml
name: Docker-Scan

on:
  workflow_call:

jobs:
  docker-lint-and-scan:
    name: Dockerfile Lint - ${{ matrix.folders }}
    runs-on: ubuntu-latest

    strategy:
      fail-fast: false
      matrix:
        folders: ["frontend", "backend"]

    steps:
      - name: Checkout Code
        uses: actions/checkout@v7

      - name: ${{ matrix.folders }} Dockerfile Linting
        uses: hadolint/hadolint-action@v3.3.0
        with:
          dockerfile: ${{ matrix.folders }}/Dockerfile
          failure-threshold: warning

      - name: Docker Login [Setup]
        uses: docker/login-action@v4
        with:
          username: ${{ vars.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Docker Build ${{ matrix.folders }}
        working-directory: ${{ matrix.folders }}
        run: docker build --pull -t ${{ vars.DOCKERHUB_USERNAME }}/devboard-${{ matrix.folders }}:latest .

      - name: Run Trivy Vulnerability Scanner
        uses: aquasecurity/trivy-action@v0.36.0
        with:
          image-ref: "${{ vars.DOCKERHUB_USERNAME }}/devboard-${{ matrix.folders }}:latest"
          format: table
          exit-code: "1"
          ignore-unfixed: true
          vuln-type: os,library
          severity: HIGH,CRITICAL
```

### Goal 5 – SonarQube Analysis

**File:** `sonarqube-scan.yml`

**Tool: SonarQube**

- Connect to SonarQube server.
- Authenticate using `SONAR_TOKEN`.
- Analyze source code using configured project properties.
- Report code quality issues, vulnerabilities, security hotspots, and maintainability findings.

```yaml
name: SonarQube-Analysis

on:
  workflow_call:

jobs:
  sonarqube-scan:
    name: SonarQube Scanner
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Code
        uses: actions/checkout@v7
        with:
          fetch-depth: 0

      - name: SonarQube Scan
        uses: SonarSource/sonarqube-scan-action@v8.3.0
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
          SONAR_HOST_URL: ${{ vars.SONAR_HOST_URL }}
```

### Goal 6 – Docker Image Build & Push

**File:** `docker-push.yml`

**Registry: Docker Hub**

- Authenticate with Docker Hub.
- Build frontend and backend Docker images.
- Push images to Docker Hub.

```yaml
name: Docker-Push

on:
  workflow_call:

jobs:
  build-and-push:
    name: Docker Build & Push - ${{ matrix.folders }}
    runs-on: ubuntu-latest

    strategy:
      fail-fast: false
      matrix:
        folders: ["frontend", "backend"]

    steps:
      - name: Checkout Code
        uses: actions/checkout@v7

      - name: Docker Login
        uses: docker/login-action@v4
        with:
          username: ${{ vars.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Docker Build and Push
        uses: docker/build-push-action@v7
        with:
          context: ./${{ matrix.folders }}
          push: true
          tags: ${{ vars.DOCKERHUB_USERNAME }}/devboard-${{ matrix.folders }}:latest
```

**Published Images:**

```text
ankittripathidocker/devboard-frontend:latest
ankittripathidocker/devboard-backend:latest
```

### Goal 7 – Continuous Deployment to AWS EC2

<mark>**IMPORTANT: Runs on SELF-HOSTED GitHub Actions Runner installed on AWS EC2.**</mark>

**File:** `deploy.yml`

Steps:

1. Checkout repository.
2. Configure environment variables.
3. Authenticate with Docker Hub.
4. Pull latest Docker images.
5. Deploy using Docker Compose.
6. Verify running containers.

```yaml
name: Continuous-Deployment

on:
  workflow_call:

jobs:
  deploy:
    name: Deploy DevBoard to EC2
    runs-on: self-hosted

    steps:
      - name: Checkout Code
        uses: actions/checkout@v7

      - name: Setup Environment File
        run: |
          if [ ! -f .env ]; then
            cp .env.example .env
          fi

      - name: Docker Login [Setup]
        uses: docker/login-action@v4
        with:
          username: ${{ vars.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Pull Docker Images
        run: docker compose pull

      - name: Deploy with Docker Compose
        run: docker compose up -d

      - name: Verify Deployment
        run: docker compose ps
```

**Important:** Keep the existing production `.env` file. Do not overwrite production credentials with `.env.example`.

### Goal 8 – DAST with OWASP ZAP

**File:** `dast-scan.yml`

**Tool: OWASP ZAP Baseline Scan**

- Wait for the application to become available.
- Scan the running application.
- Identify common web security issues.
- Generate and publish the DAST report.

```yaml
name: DAST-OWASP-ZAP

on:
  workflow_call:

jobs:
  dast-scan:
    name: OWASP ZAP DAST Scan
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Code
        uses: actions/checkout@v7

      - name: Wait for Application
        env:
          TARGET_URL: ${{ vars.EC2_HOST_URL }}
        run: |
          until curl -fsS "$TARGET_URL" -o /dev/null; do
            echo "Waiting for application..."
            sleep 5
          done

      - name: OWASP ZAP Baseline Scan
        uses: zaproxy/action-baseline@v0.15.0
        with:
          token: ${{ secrets.GITHUB_TOKEN }}
          target: ${{ vars.EC2_HOST_URL }}
          fail_action: false
          allow_issue_writing: false
          artifact_name: dast-scan-report
```

---

## Step 6. Main Workflow – Call All Reusable Workflows

**File:** `devSecOps.yml`

Pipeline trigger: Push to `main`.

```yaml
name: DevSecOps-Pipeline

on:
  push:
    branches:
      - main

# GLOBAL PERMISSIONS
permissions:
  contents: read
  security-events: write

jobs:
  # CI - CONTINUOUS INTEGRATION

  # (1) CODE QUALITY & TESTING
  code-quality-tests:
    name: Code Quality & Testing
    uses: ./.github/workflows/code-quality-tests.yml

  # (2) SECRET SCANNING
  secret-scanning:
    name: Secret Scanning
    uses: ./.github/workflows/secret-scanning.yml

  # (3) DEPENDENCY SECURITY SCAN
  dependency-scan:
    name: Dependency Security Scan
    uses: ./.github/workflows/dependencies-scan.yml

  # (4) DOCKER SECURITY SCAN
  docker-scan:
    name: Docker Security Scan
    uses: ./.github/workflows/docker-scan.yml
    secrets: inherit

  # (5) SONARQUBE ANALYSIS
  sonarqube-scan:
    name: SonarQube Analysis
    uses: ./.github/workflows/sonarqube-scan.yml
    secrets: inherit

  # (6) BUILD & PUSH DOCKER IMAGES
  docker-push:
    name: Build & Push Docker Images
    needs:
      - code-quality-tests
      - secret-scanning
      - dependency-scan
      - docker-scan
      - sonarqube-scan

    uses: ./.github/workflows/docker-push.yml
    secrets: inherit

  # CD - CONTINUOUS DEPLOYMENT

  # (7) DEPLOY TO AWS EC2
  deploy:
    name: Deploy DevBoard to EC2
    needs:
      - docker-push

    uses: ./.github/workflows/deploy.yml
    secrets: inherit

  # (8) DAST - OWASP ZAP
  dast-scan:
    name: DAST - OWASP ZAP
    needs:
      - deploy

    uses: ./.github/workflows/dast-scan.yml
```

---

## Step 7. GitHub Actions Secrets & Variables

Navigate to:

**Repository → Settings → Secrets and variables → Actions**

### Repository Secrets

| Name              | Purpose                   |
| ----------------- | ------------------------- |
| `DOCKERHUB_TOKEN` | Docker Hub authentication |
| `SONAR_TOKEN`     | SonarQube authentication  |

### Repository Variables

| Name                 | Purpose                  |
| -------------------- | ------------------------ |
| `DOCKERHUB_USERNAME` | Docker Hub username      |
| `SONAR_HOST_URL`     | SonarQube server URL     |
| `EC2_HOST_URL`       | Deployed application URL |

`GITHUB_TOKEN` is automatically provided by GitHub Actions.

### Generate Docker Hub Personal Access Token (PAT)

1. Open **Docker Hub**.
2. Navigate to **Profile → Account Settings**.
3. Select **Personal access tokens**.
4. Click **Generate new token**.
5. Enter a token description and select the required permissions.
6. Generate and copy the token.
7. Add the token as `DOCKERHUB_TOKEN` under GitHub Repository Secrets.

**Important:** Copy and save the token securely because it may not be visible again.

---

## Setp 8. Environment Configuration

**File:** `.env.example`

```env
# PostgreSQL
POSTGRES_USER=devboard
POSTGRES_PASSWORD=CHANGE_ME
POSTGRES_DB=devboard

# Go Backend
POSTGRES_URL=postgres://devboard:CHANGE_ME@postgres:5432/devboard?sslmode=disable

# Docker Image
IMAGE_TAG=latest
```

Create `.env` only when it does not already exist:

```bash
cp .env.example .env
```

**Security Notes:**

- Never commit production `.env` to GitHub.
- Add `.env` to `.gitignore`.
- Use strong database credentials.
- Keep production `.env` on EC2.
- Ensure the database password matches `POSTGRES_URL`.

---

## Step 9. CI/CD Pipeline Overview

### Continuous Integration (CI)

1. Code Quality & Testing
2. CodeQL – SAST
3. Gitleaks – Secret Scanning
4. npm audit & govulncheck – Dependency Scanning
5. Hadolint – Dockerfile Linting
6. Trivy – Container Image Scanning
7. SonarQube – Code Quality Analysis

### Continuous Deployment (CD)

1. Docker Image Build & Push
2. AWS EC2 Deployment
3. Docker Compose
4. OWASP ZAP – DAST

### Security Scanning Overview

| Stage         | Tool                         | Purpose                       |
| ------------- | ---------------------------- | ----------------------------- |
| Code Quality  | ESLint, golangci-lint, gofmt | Code quality                  |
| Testing       | Frontend Tests, Go Tests     | Application testing           |
| SAST          | CodeQL                       | Static security analysis      |
| Secrets       | Gitleaks                     | Secret detection              |
| Dependencies  | npm audit, govulncheck       | Vulnerability scanning        |
| Dockerfile    | Hadolint                     | Dockerfile linting            |
| Container     | Trivy                        | Image vulnerability scanning  |
| Code Analysis | SonarQube                    | Quality and security analysis |
| DAST          | OWASP ZAP                    | Runtime security testing      |

---

## Step 10. EC2 Restart – Important Checklist

**EC2 Public IP may change after stopping and starting the instance.**

### Step 1 – Update GitHub Variables

Update:

```text
EC2_HOST_URL
SONAR_HOST_URL
```

### Step 2 – Start GitHub Runner

Navigate to the runner directory:

```bash
cd ~/actions-runner
```

If installed as a service:

```bash
sudo ./svc.sh status
sudo ./svc.sh start
```

If running manually:

```bash
./run.sh
```

### Step 4 – Check SonarQube

```bash
docker ps -a
```

If stopped:

```bash
docker start SonarQube-Server
```

If deleted, recreate the container and restore its persistent data if configured.

If the SonarQube instance is recreated, verify whether `SONAR_TOKEN` needs to be regenerated and updated in GitHub Secrets.

### Step 5 – Verify Application

```bash
docker ps -a
docker compose ps
```

If required:

```bash
docker compose up -d
```

**Important Reminders:**

- Update EC2 and SonarQube URLs after IP changes.
- Start the GitHub Actions runner.
- Verify SonarQube is running.
- Keep the existing production `.env`.
- Preserve PostgreSQL data using its Docker volume.
- Prefer an Elastic IP to avoid changing public IPs.

---

## Project Objective

Build an automated DevSecOps CI/CD pipeline integrating code quality, testing, SAST, secret scanning, dependency scanning, Docker image security, SonarQube, AWS EC2 deployment, and DAST using reusable GitHub Actions workflows.


![DevSecOps GitHub-Actions CI/CD Pipeline](images/devsecops.png)
