===================================================================================

# 🚀 DAY-2: GitHub Actions – Multiple Jobs, Reusable Workflows & CI/CD Pipeline

====================================================================================

## Introduction
- GitHub Actions allows us to automate tasks using workflows.

We can create:

- **Single Job Workflow:** Executes tasks inside one job.
- **Multiple Job Workflow:** Executes multiple independent or dependent jobs.
- **Reusable Workflow:** Allows one workflow to call another workflow using `workflow_call`.


**Note:** The examples below use GitHub-hosted runners (`ubuntu-latest`). Self-hosted runners are a separate concept.

---

## Example 1: Basic Workflow

**Goal:** Run a simple Hello message manually.

```yaml
# Workflow Name
name: Hello

# Trigger On
on:
  workflow_dispatch:

# Jobs
jobs:
  say-hello:
    runs-on: ubuntu-latest
    steps:
      - name: Hello Bolo
        run: echo "Hello Dosto"
```

**Key Points:**

- `workflow_dispatch`: Manually triggers the workflow.
- `runs-on`: Specifies the runner environment.
- `steps`: Contains tasks to execute.
- `run`: Executes shell commands.

---

## Example 2: Multiple Jobs CI/CD Workflow

**Goal:** Create a basic CI/CD pipeline with four jobs.

```yaml
# Workflow Name
name: CICD

# Triggers on
on:
  workflow_dispatch:

# Jobs
jobs:
  # Job.1
  code-clone:
    runs-on: ubuntu-latest
    steps:
      - name: Clone the Code
        run: echo "Cloning the Code"

  # Job.2
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Build Using Docker
        run: echo "Building Docker Image"

  # Job.3
  test:
    runs-on: ubuntu-latest
    steps:
      - name: Test Code Quality
        run: echo "Test the Code Quality"

  # Job.4
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Deploy on Machine
        run: echo "Deploying code on Machine"
```

**Key Points:**

- Multiple jobs execute independently by default.
- Jobs can execute in parallel.
- `needs` is used to define job dependencies.
- This example only prints messages; it does not actually clone, build, test, or deploy code.

---

## Example 3: Reusable Workflows Using `workflow_call`

**Goal:** Divide a CI/CD pipeline into separate reusable workflows.

### Step 1: Create Separate Workflows

**1. code-clone.yml**

```yaml
name: CODE

on:
  workflow_call:

jobs:
  code-clone:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Code/ Code Clone
        uses: actions/checkout@v7

      - name: Print Message
        run: echo "Code Cloned Successfully"
```

**2. test.yml**

```yaml
name: TEST

on:
  workflow_call:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Test the Code Quality
        run: echo "Testing the Code Quality"
```

**3. build.yml**

```yaml
name: BUILD

on:
  workflow_call:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - name: Build Image
        run: echo "Building Docker Image"
```

**4. deploy.yml**

```yaml
name: DEPLOY

on:
  workflow_call:

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Deploy on Machine
        run: echo "Deploying the Code"
```

### Step 2: Create Main CI/CD Workflow

**cicd.yml**

```yaml
name: CICD Pipeline

on:
  push:

jobs:
  code-clone:
    uses: ./.github/workflows/code-clone.yml


  test:
    needs: code-clone
    uses: ./.github/workflows/test.yml

  build:
    needs: test
    uses: ./.github/workflows/build.yml

 

  deploy:
    needs: [test, build]
    uses: ./.github/workflows/deploy.yml
```

### Key Points

- `workflow_call`: Makes a workflow reusable.
- `uses`: Calls another reusable workflow.
- `needs`: Defines dependencies between jobs.
- `needs: [test, build]`: Runs deploy only after both jobs succeed.
- Reusable workflows must be stored inside `.github/workflows/`.
- Reusable workflows are called at the job level, not inside steps.

### Execution Flow

```text
        CODE CLONE
            |
          TEST
            |
          BUILD
            |
          DEPLOY
```

**Important:** Each job gets its own runner environment. Files checked out in the `code-clone` job are not automatically available in the `build`, `test`, or `deploy` jobs. Use checkout again or pass files using artifacts when required.

---

## Example 4: Automate Python Code Quality Using Ruff

**Goal:** Whenever Python files are pushed, GitHub Actions automatically runs Ruff to check code quality and formatting.

### Step 1: Create Python Application

**app.py**

```python
# This code is from https://github.com/ankittripathidev/flask-app-ec2.git

from flask import Flask, render_template

app = Flask(__name__)

@app.route('/')
def hello_world():
    return render_template('index.html')

@app.route('/health')
def health():
    return 'Server is up and running'
```

### Step 2: Create GitHub Actions Workflow

**.github/workflows/linter.yml**

```yaml
name: Auto-Linter

on:
  push:
    paths:
      - "**/*.py"

jobs:
  code:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Code
        uses: actions/checkout@v7

      # Setup Python
      - name: Set up Python
        uses: actions/setup-python@v7
        with:
          python-version: 3.13

      # Install Ruff & Run Checks
      - name: Run Ruff Checks
        run: |
          pip install ruff
          ruff check .
          ruff format --check .
```

### What is Ruff?

Ruff is a fast Python linter and code formatter.

**Ruff checks:**

- Python code quality.
- Syntax and common coding errors.
- Import sorting.
- Code formatting (when configured).

### Important Commands

| Command                 | Purpose                                      |
| ----------------------- | -------------------------------------------- |
| `pip install ruff`      | Installs Ruff                                |
| `ruff check .`          | Checks linting errors                        |
| `ruff check . --fix`    | Automatically fixes supported linting errors |
| `ruff format .`         | Automatically formats Python files           |
| `ruff format --check .` | Checks formatting without modifying files    |



## 6. Important GitHub Actions Concepts

| Concept                | Purpose                                         |
| ---------------------- | ----------------------------------------------- |
| `workflow_dispatch`    | Manually runs a workflow                        |
| `workflow_call`        | Makes a workflow reusable                       |
| `push`                 | Runs when commits are pushed                    |
| `pull_request`         | Runs on pull request events                     |
| `schedule`             | Runs on a cron schedule                         |
| `runs-on`              | Specifies the runner environment                |
| `uses`                 | Uses an action or reusable workflow             |
| `run`                  | Executes shell commands                         |
| `needs`                | Defines job dependencies                        |
| `paths`                | Filters workflow triggers by changed file paths |
| `actions/checkout`     | Checks out repository code                      |
| `actions/setup-python` | Sets up Python                                  |

---