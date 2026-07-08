# The Ultimate Guide to GitHub Actions 🚀

Welcome to the **Comprehensive Guide to GitHub Actions**. This resource is designed to take you from a complete beginner to an advanced automation engineer, covering everything from core orchestration patterns to security hardening.

---

## 🗺️ Learning Path & File Navigation

This guide is structured into logical modules. Each file contains annotated code, diagrams, and best practices.

| Chapter | Topic | Key Focus Areas |
| :--- | :--- | :--- |
| **[01. Core Concepts](01-core-concepts.md)** | The Anatomy of CI/CD | Workflows, Jobs, Steps, Runners, and GitHub Events. |
| **[02. Syntax & Triggers](02-syntax-and-triggers.md)** | Workflow YAML Reference | Triggers (Push, PR, Manual, Schedule), Filters, and Syntax. |
| **[03. Variables & Secrets](03-variables-secrets-environments.md)** | Configuration & Security | Contexts, Environment Variables, Encrypted Secrets, & Environments. |
| **[04. Advanced Workflows](04-advanced-workflows.md)** | Optimizing and Scaling | Matrix strategies, Caching, Artifacts, and Reusable Workflows. |
| **[05. Custom Actions](05-custom-actions.md)** | Extending the Platform | Authoring JS Actions, Docker Actions, and Composite Actions. |
| **[06. Best Practices & Security](06-best-practices-security.md)** | Hardening & Optimization | Security (least-privilege, OIDC), Troubleshooting, & Performance. |

---

## 🛠️ Quick Start: Your First Workflow

To get started with GitHub Actions, you must place your workflow YAML files in the `.github/workflows/` directory of your repository.

Here is a minimal hello-world workflow (`.github/workflows/hello-world.yml`):

```yaml
name: Hello World Workflow

# 1. Trigger the workflow on push events to the main branch
on:
  push:
    branches:
      - main

# 2. Define the jobs to execute
jobs:
  say-hello:
    name: Run Greeting
    runs-on: ubuntu-latest # Run on hosted Linux runner

    steps:
      - name: Checkout repository code
        uses: actions/checkout@v4

      - name: Print greeting
        run: echo "Hello, GitHub Actions!"
```

---

## 🚀 How to Use This Guide

1. Read through the files sequentially starting with **[01-core-concepts.md](01-core-concepts.md)**.
2. Examine the syntax patterns and copy the examples to experiment on your own GitHub repositories.
3. Apply the security practices in **[06-best-practices-security.md](06-best-practices-security.md)** to production workflows.
