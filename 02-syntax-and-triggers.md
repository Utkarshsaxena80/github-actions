# Module 2: Workflow Syntax and Triggers ⚙️

GitHub Actions uses YAML syntax to declare workflows. This module details the structure of workflow files, the various triggers available, and filtering options to control precisely when code is run.

---

## 🗂️ YAML File Syntax Structure

The key structure of a GitHub Actions workflow YAML is broken down below:

```yaml
name: Continuous Integration # (Optional) Display name in GitHub UI

# The event(s) that trigger the workflow
on: [push, pull_request]

# Default settings applied to all jobs in this workflow
defaults:
  run:
    shell: bash
    working-directory: ./src

# Jobs list (runs in parallel by default)
jobs:
  test-app:
    runs-on: ubuntu-latest
    timeout-minutes: 15 # (Optional) Job level timeout
    
    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Build
        run: npm run build
```

---

## ⚡ Workflow Triggers (`on:`)

GitHub Actions provides highly customizable triggers for workflows.

### 1. Webhook Events (Automatic)
The most common triggers are webhook events relating to Git flow:

```yaml
on:
  push:
    branches:
      - main
      - 'releases/**' # Glob pattern matching
    tags:
      - v*
    paths-ignore:
      - '**.md' # Do not trigger if ONLY markdown files changed
      - 'docs/**'

  pull_request:
    types: [opened, synchronize, reopened] # Types of PR events
    branches:
      - main
```

### 2. Manual Triggers (`workflow_dispatch` / `repository_dispatch`)
To trigger a workflow manually through the GitHub UI or an API call:

```yaml
on:
  workflow_dispatch:
    inputs:
      environment:
        description: 'Deploy target environment'
        required: true
        default: 'staging'
        type: choice
        options:
          - staging
          - production
      debug_mode:
        description: 'Enable debug logging'
        required: false
        default: false
        type: boolean
```

### 3. Scheduled Events (`schedule`)
Runs workflows on a regular schedule using POSIX cron format:

```yaml
on:
  schedule:
    # Runs at 00:00 every Sunday UTC
    - cron: '0 0 * * 0'
```

> [!NOTE]
> Scheduled workflows run using UTC time and are subject to minor delays based on GitHub load.

---

## 🧬 Conditional Execution (`if`)

You can prevent a job or step from running unless a specific condition is met. This uses the expression syntax `${{ <expression> }}` (the outer syntax can be omitted in `if` statements).

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    # Only run deploy if the branch is main AND the preceding jobs succeeded
    if: github.ref == 'refs/heads/main'
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Report failure if it happens
        if: failure() # Runs only if a previous step failed
        run: echo "Something went wrong!"
```

### Key Job/Step Status Functions:
* `success()`: True if no previous steps failed (default if no status is specified).
* `always()`: True even if previous steps failed or were cancelled.
* `cancelled()`: True if the workflow run was cancelled.
* `failure()`: True if any previous step in the job failed.
