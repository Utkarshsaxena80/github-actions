# Module 6: Security Hardening & Troubleshooting 🛡️

Running CI/CD workflows opens your development lifecycle to external code execution. Securing your build jobs is as important as securing your code. This module outlines security best practices and troubleshooting routines.

---

## 🔒 1. Security Hardening Checklist

### Pin Actions to Commit SHAs
Using tag names (e.g., `uses: actions/checkout@v4`) leaves your project vulnerable to tag hijacking if the action repository is compromised. Pinning to a specific git commit hash is the safest approach.

```yaml
# ❌ Avoid: Tag reference
- uses: actions/checkout@v4

#  Recommended: Pin commit SHA and comment the tag name
- uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683 # v4.2.2
```

### Apply Least Privilege Permissions
Workflows are automatically granted access tokens (`GITHUB_TOKEN`) to perform API actions. By default, these tokens might have broad read/write access. You should explicitly restrict permissions in your YAML:

```yaml
permissions:
  contents: read      # Needed to checkout repository code
  pull-requests: write # Needed to add comments or labels to PRs
  packages: none
```

### Adopt OpenID Connect (OIDC)
Instead of storing long-lived cloud credentials (like AWS Secret Keys or GCP Service Account keys) as GitHub secrets, use OIDC to request short-lived identity tokens from the cloud provider at runtime.

```yaml
# AWS authentication configuration example
steps:
  - name: Configure AWS Credentials via OIDC
    uses: aws-actions/configure-aws-credentials@v4
    with:
      role-to-assume: arn:aws:iam::1234567890:role/github-actions-role
      aws-region: us-east-1
      audience: sigstore
```

---

## 🏎️ 2. Workflow Optimizations

1. **Timeout Control**: Set job-level and step-level timeouts to prevent run hangs that exhaust your monthly build minutes.
   ```yaml
   jobs:
     build:
       runs-on: ubuntu-latest
       timeout-minutes: 10 # Force stop if job hangs
   ```
2. **Path Filtering**: Prevent builds from running if only documentation files changed (see Module 2 triggers).
3. **Optimized Runners**: If you run massive integration test suites, evaluate self-hosted runner infrastructure to reduce virtualization overhead.

---

## 🛠️ 3. Troubleshooting & Debugging

When a step fails or behaves unexpectedly, use these tools to diagnose the cause:

### Step 1: Enable Step Debug Logging
You can configure your repository settings to output detailed debug logs. Alternatively, trigger a workflow run manually with **debug logging enabled**:

* Set repository secret/variable:
  * `ACTIONS_STEP_DEBUG` = `true` (details step transitions and environment)
  * `ACTIONS_RUNNER_DEBUG` = `true` (details runner system operations)

### Step 2: Use Runner Context Inspecting
Inject a diagnostic step to print runner file state or inspect context structures:

```yaml
- name: Inspect Runner State (Diagnostic Step)
  if: always() # Run even if a previous step failed
  run: |
    echo "Current working directory: $PWD"
    ls -la
    printenv | sort
```

### Step 3: Run Interactive Debugging (SSH into runner)
If a bug only manifests on the runner, you can use specialized actions to pause execution and start an interactive SSH session.

```yaml
- name: Setup SSH Debugging Session
  uses: mxschmitt/action-tmate@v3
  if: failure() # Trigger SSH connection only if preceding steps fail
```
This prints an SSH address in the runner logs. Connecting via terminal lets you explore the active runner filesystem in real time.
