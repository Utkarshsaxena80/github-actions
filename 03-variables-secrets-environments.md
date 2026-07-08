# Module 3: Variables, Secrets, and Environments 🔒

Managing configuration values, API tokens, passwords, and target environments securely is critical in a modern CI/CD pipeline. This module explains how to configure and isolate these values in GitHub Actions.

---

## 🌐 Environment Variables (`env`)

Environment variables are simple key-value string pairs that are set dynamically. They can be defined at the **workflow, job, or step** levels.

```yaml
name: Variable Scoping Example

env:
  GLOBAL_VAR: "Accessible everywhere in this workflow"

jobs:
  build:
    runs-on: ubuntu-latest
    env:
      JOB_VAR: "Accessible only inside the 'build' job"
      
    steps:
      - name: Print variables
        env:
          STEP_VAR: "Accessible only inside this specific step"
        run: |
          echo "Global: $GLOBAL_VAR"
          echo "Job: $JOB_VAR"
          echo "Step: $STEP_VAR"
          
      - name: Set dynamic variable in step
        # Write to $GITHUB_ENV to propagate the variable to subsequent steps in the job
        run: echo "DYNAMIC_VAR=computed_value_123" >> $GITHUB_ENV
        
      - name: Use dynamic variable
        run: echo "Dynamic var is $DYNAMIC_VAR"
```

---

## 🧠 GitHub Contexts

GitHub Contexts are collections of metadata about the workflow run, the runner environment, the job, and the event that triggered the run. You access context variables using expression syntax: `${{ context.property }}`.

| Context | Purpose | Common Attributes |
| :--- | :--- | :--- |
| **`github`** | Details about the workflow run | `github.sha` (Commit SHA), `github.actor` (Who triggered), `github.repository` (Repo name) |
| **`env`** | Current environment variables | `env.MY_VAR` |
| **`secrets`** | Decryptable sensitive values | `secrets.API_TOKEN` |
| **`runner`** | Information about the runner machine | `runner.os` (Linux/Windows/macOS), `runner.temp` (Temp dir) |

Example of using a context:

```yaml
- name: Log event details
  run: |
    echo "Triggered by actor: ${{ github.actor }}"
    echo "Running on commit SHA: ${{ github.sha }}"
    echo "Current branch or tag: ${{ github.ref }}"
```

---

## 🔑 Encrypted Secrets

Secrets are variables that you create in an organization, repository, or environment. They are encrypted at rest and masked in execution logs.

### Best Practices for Secrets:
1. **Never** log secrets directly. GitHub attempts to redact (`***`) secret values from logs, but formatting may expose them.
2. Pass secrets to scripts as environment variables or arguments.

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Deploy application
        env:
          API_KEY: ${{ secrets.DEPLOYMENT_API_KEY }} # Safe injection
        run: ./deploy.sh
```

---

## 🌳 Environments and Deployment Protection

Environments allow you to describe target deployment environments (e.g., `staging`, `production`) and configure protection gates.

* **Required Reviewers**: Pause the job until one or more specific users or teams approve the deployment.
* **Wait Timer**: Delay the job for a specified amount of time after it's triggered.
* **Deployment Branches**: Restrict deployments to specific branches (e.g., only `main` can deploy to `production`).

```yaml
jobs:
  production-deployment:
    runs-on: ubuntu-latest
    # Maps this job to the 'production' environment configured in GitHub repository settings
    environment:
      name: production
      url: https://myapp.example.com
      
    steps:
      - name: Deploy
        env:
          PROD_PASSWORD: ${{ secrets.PRODUCTION_PASSWORD }} # Scoped to the environment
        run: echo "Deploying using environment secret..."
```
