# 🚀 DAY 8 – SonarQube Setup and GitHub Actions Integration

## CI/CD — DevSecOps

The repository contains GitHub Actions workflows integrated with **SonarQube (SAST)** and **OWASP ZAP (DAST)** scanning.

## 1. Install and Set Up SonarQube on AWS EC2

**Prerequisite:** EC2 instance must have at least **4 GB RAM**.

### Step 1: Start SonarQube Container

Ensure Docker is installed, then run:

```bash
docker run -d \
  --name SonarQube-Server \
  -p 9000:9000 \
  sonarqube:community
```

### Step 2: Access SonarQube

1. Allow port `9000` in your EC2 Security Group inbound rules.
2. Open `http://<YOUR_EC2_PUBLIC_IP>:9000`.
3. Login using default credentials:
   - Username: `admin`
   - Password: `admin`
4. Change the default password when prompted.

**New Password:** `SonarQube@12345`

## 2. Configure SonarQube Secrets and Variables

### Step 1: Generate SonarQube Token

1. Open SonarQube.
2. Navigate to **Profile → My Account → Security**.
3. Under **Generate Tokens**, enter a token name.
4. Select **User Token** and click **Generate**.
5. Copy the generated token.

### Step 2: Add GitHub Secrets and Variables

Navigate to **GitHub Repository → Settings → Secrets and variables → Actions**.

**Repository Secrets:**

| Name          | Value                     |
| ------------- | ------------------------- |
| `SONAR_TOKEN` | Generated SonarQube token |

**Repository Variables:**

| Name             | Value                         |
| ---------------- | ----------------------------- |
| `SONAR_HOST_URL` | `http://<EC2_PUBLIC_IP>:9000` |

## 3. Create SonarQube Configuration File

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

## 4. Create SonarQube GitHub Actions Workflow

Create the workflow file:

**File:** `.github/workflows/sonarqube-scan.yml`

Configure the SonarQube scan using the official GitHub Action.

- Checkout repository.
- Authenticate using `SONAR_TOKEN`.
- Connect using `SONAR_HOST_URL`.
- Analyze source code using `sonar-project.properties`.

## 5. Notes to Remember

- EC2 public IP may change after stopping and starting the instance.
- If the public IP changes, update `SONAR_HOST_URL` in GitHub Repository Variables.
- Example: `http://<NEW_EC2_PUBLIC_IP>:9000`.
- Use an **Elastic IP** to avoid updating the URL after every restart.

## Official Documentation

- [SonarQube Documentation](https://docs.sonarsource.com/sonarqube-server/)
- [SonarQube GitHub Action](https://github.com/SonarSource/sonarqube-scan-action)

## Architecture

![DevSecOps GitHub-Actions CI/CD Pipeline](images/devsecops.png)
