======================================================================

# 🧣 DAY-1: GitHub Actions – Introduction & First Workflow

======================================================================

## 1. Introduction to GitHub Actions
- GitHub Actions is a CI/CD automation platform that allows developers to automate software 
development workflows directly from GitHub.

**What can we automate?**

- Running tests and code quality checks.
- Building applications and Docker Images.
- Deploying applications.
- Executing workflows on push or pull requests.

### What is CI/CD?

- **CI (Continuous Integration):** Automatically validates code whenever developers push changes.
- **CD (Continuous Delivery/Deployment):** Automates software release and deployment.

---

## 2. Create Your First Repository

**Step 1:** Go to [GitHub](https://github.com) and create a new repository.

**Step 2:** Create the following directory structure:

```text
Github-Actions-demoProject/
│
└── .github/
    └── workflows/
        └── hello.yml
```

**Important:**

- `.github/workflows/` stores workflow files.
- Workflow files must use `.yml` or `.yaml` extensions.

---

## 3. GitHub Actions Architecture

```text
Workflow
   |
   |---- Trigger (on)
   |
   |---- Jobs
           |
           |---- Runner
           |
           |---- Steps
                   |
                   |---- Action (uses)
                   |
                   |---- Command (run)
```

### Important Components

| Component | Description                  |
| --------- | ---------------------------- |
| `name`    | Workflow name                |
| `on`      | Workflow trigger             |
| `jobs`    | Contains jobs                |
| `runs-on` | Runner environment           |
| `steps`   | Individual tasks             |
| `run`     | Executes shell commands      |
| `uses`    | Uses existing GitHub Actions |

---

## 4. Create Your First Workflow – Hello World

Create `hello.yml` inside `.github/workflows/`.

```yaml
# Workflow Name
name: Hello

# Workflow Trigger
on:
  workflow_dispatch:

# Jobs
jobs:
  say-hello:
    # Runner
    runs-on: ubuntu-latest

    # Steps
    steps:
      - name: Say Hello to Everyone
        run: echo "Hello Dosto"
```

### Explanation

1. `name` – Defines the workflow name.
2. `on` – Defines when the workflow runs.
3. `workflow_dispatch` – Allows manual execution.
4. `jobs` – Contains one or more jobs.
5. Job ID (`say-hello`) – Unique identifier of a job.
6. `runs-on` – Defines the runner environment.
7. `steps` – Contains tasks executed sequentially.
8. `run` – Executes shell commands.
9. `uses` – Executes an existing GitHub Action.

**Example of `uses`:**

```yaml
- name: Checkout repository
  uses: actions/checkout@v7
```

This action checks out your repository code into the runner.

---

## 5. Workflow Trigger – Push Event

To execute the workflow automatically whenever code is pushed:

```yaml
name: Hello

on:
  push:

jobs:
  say-hello:
    runs-on: ubuntu-latest

    steps:
      - name: Say hello to everyone
        run: echo "Hello Dosto"
```

### Common Workflow Triggers

| Trigger             | Purpose                                                        |
| ------------------- | -------------------------------------------------------------- |
| `push`              | Runs when commits are pushed to a repository                   |
| `workflow_dispatch` | Allows manually executing a workflow                           |
| `workflow_call`     | Allows one workflow to be called or reused by another workflow |
| `pull_request`      | Runs on pull request events                                    |
| `schedule`          | Runs on a cron schedule                                        |

---

## 6. Execute Your Workflow

After pushing your YAML file to GitHub:
- This is only for workflow_dispatch (Maunal Workflow Schedule)

1. Open your repository.
2. Go to **Actions**.
3. Select the `Hello` workflow.
4. Click **Run workflow**.
5. Select the branch and confirm.

### Verify Execution

Open the workflow run → `say-hello` job → `Say hello to everyone` step.

**Expected Output:**

```text
Hello Dosto
```

---

## 7. Important Difference: `run` vs `uses`

| `run`                   | `uses`                |
| ----------------------- | --------------------- |
| Executes shell commands | Uses existing actions |
| `echo "Hello"`          | `actions/checkout@v7` |
| Runs commands on runner | Reuses an action      |

---