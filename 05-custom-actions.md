# Module 5: Authoring Custom Actions 🛠️

When standard repository scripts become too complex or are used across multiple projects, you can pack them into **Custom Actions**. GitHub supports three types of custom actions.

---

## 🗺️ Custom Action Types Comparison

| Feature | Composite Actions | JavaScript Actions | Docker Actions |
| :--- | :--- | :--- | :--- |
| **Speed** | Fast (runs inline steps) | Fast (executes Node directly) | Slower (requires container build/pull) |
| **Runner Support** | Windows, Linux, macOS | Windows, Linux, macOS | Linux only |
| **Language** | Shell scripts & other actions | JavaScript/TypeScript (Node) | Any language (packaged in image) |
| **Complexity** | Low (simple scripts/combos) | Medium-High (Node dependencies) | High (isolated envs/OS packages) |

---

## 🔗 1. Composite Actions

Composite actions allow you to bundle multiple workflow steps into a single, clean action. This is great for simplifying long setups.

### Folder Structure
```text
my-composite-action/
└── action.yml
```

### Configuration (`action.yml`)
```yaml
name: 'Setup and Build Project'
description: 'Installs Node modules, runs audit, and builds the codebase'
inputs:
  build-directory:
    description: 'Path to target directory'
    required: false
    default: '.'
outputs:
  build-time:
    description: 'The timestamp when building finished'
    value: ${{ steps.record-time.outputs.time }}

runs:
  using: 'composite'
  steps:
    - name: Set up Node
      uses: actions/setup-node@v4
      with:
        node-version: '20'

    - name: Install dependencies
      shell: bash # Note: 'shell' is REQUIRED for composite runs
      run: npm ci
      working-directory: ${{ inputs.build-directory }}

    - name: Run Build
      shell: bash
      run: npm run build
      working-directory: ${{ inputs.build-directory }}

    - name: Record Timestamp
      id: record-time
      shell: bash
      run: echo "time=$(date)" >> $GITHUB_OUTPUT
```

---

## 🟨 2. JavaScript Actions

JavaScript actions execute directly in node environments. They run natively on the runner's operating system without container overhead.

### Folder Structure
```text
my-javascript-action/
├── action.yml
├── index.js
└── package.json
```

### Configuration (`action.yml`)
```yaml
name: 'Custom Welcomer'
description: 'Logs a greeting and sets an output'
inputs:
  who-to-greet:
    description: 'Who to greet'
    required: true
    default: 'World'
outputs:
  greeting:
    description: 'The output greeting message'

runs:
  using: 'node20'
  main: 'index.js'
```

### Implementation (`index.js`)
Use the official packages `@actions/core` and `@actions/github` to interact with GitHub Actions context:

```javascript
const core = require('@actions/core');
const github = require('@actions/github');

try {
  // 1. Get inputs
  const nameToGreet = core.getInput('who-to-greet');
  console.log(`Hello ${nameToGreet}!`);
  
  // 2. Set outputs
  const time = (new Date()).toTimeString();
  core.setOutput("greeting", `Hello ${nameToGreet} at ${time}`);
  
  // 3. Access current context payload
  const payload = JSON.stringify(github.context.payload, undefined, 2);
  console.log(`The event payload: ${payload}`);
} catch (error) {
  core.setFailed(error.message);
}
```

---

## 🐳 3. Docker Container Actions

Docker container actions package the environment and code together, ensuring that actions run in the exact same environment regardless of runner tools.

### Folder Structure
```text
my-docker-action/
├── action.yml
├── Dockerfile
└── entrypoint.sh
```

### Configuration (`action.yml`)
```yaml
name: 'Docker Checker'
description: 'Runs custom code checks within an isolated Alpine Docker image'
inputs:
  target-file:
    description: 'Path of the file to check'
    required: true

runs:
  using: 'docker'
  image: 'Dockerfile'
  args:
    - ${{ inputs.target-file }}
```

### Dockerfile
```dockerfile
FROM alpine:3.18
COPY entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh
ENTRYPOINT ["/entrypoint.sh"]
```

### Implementation (`entrypoint.sh`)
```bash
#!/bin/sh -l

TARGET_FILE=$1
echo "Checking $TARGET_FILE..."

if [ -f "$TARGET_FILE" ]; then
  echo "File exists!"
  exit 0
else
  echo "Error: File not found!"
  exit 1
fi
```
