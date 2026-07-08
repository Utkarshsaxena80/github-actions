# Module 1: Core Concepts of GitHub Actions 🤖

GitHub Actions is an API-driven automation orchestrator integrated directly into GitHub. It allows you to build, test, and deploy code directly from your repository on specified triggers.

---

## 🏗️ Architecture & Component Flow

The platform is structured into five fundamental building blocks:

```mermaid
graph TD
    Event["1. Event (e.g., git push, PR)"] --> |Triggers| Workflow["2. Workflow (YAML file)"]
    Workflow --> |Contains| Job1["3. Job 1 (Runs on Runner A)"]
    Workflow --> |Contains| Job2["3. Job 2 (Runs on Runner B)"]
    Job1 --> |Executes step-by-step| Step1["4. Step 1 (Checkout Code)"]
    Job1 --> |Executes step-by-step| Step2["4. Step 2 (Run test script)"]
    Step1 --> |Uses| Action["5. Action (Reusable module)"]
```

---

## 🔍 The Core Components Explained

### 1. Workflows
A **Workflow** is an automated procedure that you add to your repository. It is defined by a YAML configuration file in the `.github/workflows/` directory.
- A repository can have multiple workflows (e.g., one for testing, one for release, one for welcoming new contributors).

### 2. Events / Triggers
An **Event** is a specific activity in your repository that triggers a workflow run.
* **Webhook events**: e.g., pushing code, opening a Pull Request, creating an issue.
* **Scheduled events**: Using POSIX cron syntax to run a task periodically.
* **Manual events**: Triggering a workflow run manually via the GitHub UI or API.

### 3. Jobs
A **Job** is a set of steps that execute on the same runner virtual machine or container.
* By default, jobs run **in parallel** (simultaneously).
* You can define dependencies so that jobs run **sequentially** (e.g., Deploy depends on Build succeeding).
* Jobs share no state or filesystem between them unless you use caches or upload artifacts.

### 4. Steps
A **Step** is an individual task that runs commands in a job.
* Steps run **sequentially** (one after the other) on the runner.
* A step can either run a shell script (`run:`) or use an Action (`uses:`).
* Steps run on the same runner instance, allowing them to share data via the filesystem (e.g., checking out code in Step 1, then building it in Step 2).

### 5. Actions
An **Action** is a reusable standalone application that performs complex, repetitive tasks.
* Actions save you from writing custom scripts to interact with platforms or tools.
* Example: `actions/checkout@v4` handles checking out your repository code into the runner's workspace directory.

### 6. Runners
A **Runner** is the server/virtual machine that runs the jobs in your workflow when it is triggered.
* **GitHub-hosted runners**: Managed entirely by GitHub. Clean VMs initialized for each job (Ubuntu, Windows, macOS).
* **Self-hosted runners**: Custom machines configured by you (physical, virtual, or containerized) where you install the GitHub Actions runner agent. Useful for custom hardware or private network environments.

---

## 📝 Conceptual Workflow Example

Let's dissect how these concepts map to a YAML workflow layout:

```yaml
name: Node.js CI

on: [push, pull_request] # <-- Events triggering the workflow

jobs:
  build-and-test: # <-- Job identifier
    runs-on: ubuntu-latest # <-- Runner environment
    
    steps: # <-- List of steps running sequentially
      - name: Checkout Code
        uses: actions/checkout@v4 # <-- Using a pre-built Action
        
      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          
      - name: Install dependencies
        run: npm ci # <-- Running standard shell commands
        
      - name: Run Test Suite
        run: npm test
```
