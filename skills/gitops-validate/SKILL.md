---
name: GitOps Validate
description: Validate MPS-pattern GitOps repos (Helmfile + ArgoCD + SOPS) after editing values, manifests, or secrets. Works on Windows via WSL bridge.
triggers:
  - file_pattern: "**/*.{yaml,yaml.gotmpl,yml,yml.gotmpl}"
    paths:
      - "environments/**"
      - "releases/**"
      - "manifests/**"
      - "secrets/**"
      - "helmfile.yaml*"
      - "argocd-applicationset*.yaml"
  - command: "/gitops-validate"
    args:
      - name: environment
        description: "Helmfile environment to validate (default: production/vng-k8s)"
        required: false
---

# GitOps Validate Skill

Validate MPS-pattern GitOps repositories after configuration changes. This skill ensures your Helm values, Kubernetes manifests, and secrets are syntactically correct and pass `task lint` before you commit.

## When to run

**Auto-trigger**: After editing any file in:
- `environments/**`
- `releases/**`
- `manifests/**`
- `secrets/**`
- `helmfile.yaml*` or `argocd-applicationset*.yaml`

**Manual trigger**: `/gitops-validate [environment]`
- Default environment: `production/vng-k8s`
- Example: `/gitops-validate production/vng-k8s`

## Prerequisites check

Before validation, ensure the repo is an MPS-pattern GitOps repo:
1. `helmfile.yaml` exists
2. `Taskfile.yaml` exists
3. `.task/templates/` directory exists (cloned via `bootstrap.sh`)

If any of these are missing, this skill does not apply.

## Validation workflow

### Step 1: Extract repository metadata

Read `releases/default-state-values.yaml.gotmpl` to extract:
- `appName` (from `appName:` or default to directory name)
- `namespace` (from `namespace:` or default to `appName`)
- `chartVersion` (optional, from `chartVersion:`)

### Step 2: Set required environment variables

```bash
APP_NAME=<appName>
NAMESPACE=<namespace>
HELMFILE_TEMPLATE_DIR=.task/templates/helmfile
HELMFILE_ENVIRONMENT=<environment>
```

### Step 3: Detect OS and choose execution strategy

**On Windows (PowerShell/CMD):**
- Set `$env:TASK_X_REMOTE_TASKFILES = 1`
- Check if `task.exe` is available on Windows PATH
  - If YES: Run `task lint` directly in PowerShell
  - If NO: Bridge to WSL using `wsl.exe -e bash -c "..."`

**On Linux/macOS:**
- Run `task lint` directly

### Step 4: Windows → WSL bridge (when needed)

Convert Windows path to WSL path:
- `D:\` → `/mnt/d/`
- `C:\` → `/mnt/c/`
- Replace `\` with `/`

Execute in WSL:
```bash
cd <wsl_path> && \
export APP_NAME=<app_name> NAMESPACE=<namespace> HELMFILE_TEMPLATE_DIR=.task/templates/helmfile HELMFILE_ENVIRONMENT=<env> && \
task lint
```

### Step 5: Parse validation results

`task lint` runs three sub-commands:
1. `helmfile build` — validates helmfile syntax, values file references, template rendering
2. `helmfile list` — verifies release discovery
3. `helmfile lint` — runs `helm lint` on each chart (catches chart-level issues like invalid values types, missing required values)

**Success**: All three pass with exit code 0.

**Failure modes to detect:**

| Error pattern | Meaning | Auto-fixable? |
|--------------|---------|---------------|
| `failed to read ... Add the .gotmpl file extension` | Helmfile v1 strictness | No — requires file rename |
| `error calling exec: "/bin/sh": executable file not found` | Unix shell call on Windows | No — requires template fix (see known issues) |
| `in ./helmfile.yaml: failed to read` | Helmfile YAML parsing error | No — structural fix needed |
| `unexpected error: exec: "/bin/sh"` | Same as above, in gotmpl files | No — template fix needed |
| `missingFileHandler: Warn` with file not found | Missing values file | Yes — check if file should exist or remove reference |
| `helm lint` errors | Chart values validation | Maybe — check invalid value types |
| `remote Taskfiles are not enabled` | Missing `TASK_X_REMOTE_TASKFILES=1` | Yes — set env var and retry |
| `not trusted by user` | Remote taskfile trust prompt | Yes — run with `--yes` flag |

## Auto-fix logic

When validation fails, attempt these fixes in order:

### Fix 1: Missing `TASK_X_REMOTE_TASKFILES`

If error contains "Remote taskfiles are not enabled":
```powershell
$env:TASK_X_REMOTE_TASKFILES=1
# Retry task lint
```

### Fix 2: Remote taskfile trust prompt

If error contains "not trusted by user":
```powershell
$env:TASK_X_REMOTE_TASKFILES=1
task lint --yes
```

### Fix 3: Missing required env vars

If error contains `requiredEnv` or mentions missing environment variables:
- Infer missing vars from `releases/default-state-values.yaml.gotmpl`
- Set them and retry

### Fix 4: YAML formatting issues

For manifest files (not helmfile templates):
- Strip BOM (Byte Order Mark) if present
- Convert CRLF → LF
- Ensure file ends with a newline
- Remove trailing whitespace from each line

### Fix 5: Unencrypted secrets

If a `.secret` file exists and is not encrypted (no `sops:` header):
```bash
task encrypt
```
Then retry validation.

### Fix 6: KubeContext shell execution (Windows)

If error contains `exec: "/bin/sh"` and points to `environments.yaml.gotmpl` line 27:

This is a known cross-platform issue in the MPS template. The template uses:
```gotmpl
kubeContext: {{ env "KUBE_CONTEXT" | default ( exec "/bin/sh" (list "-c" "echo ${HELMFILE_ENVIRONMENT#*/}")) }}
```

**Fix**: Replace with pure Sprig function:
```gotmpl
kubeContext: {{ env "KUBE_CONTEXT" | default (env "HELMFILE_ENVIRONMENT" | regexReplaceAll "^.*/" "") }}
```

File to edit: `.task/templates/helmfile/environments.yaml` or `.task/templates/helmfile/environments.yaml.gotmpl`

After fixing, re-run `bootstrap.sh` to ensure the template repo gets the fix upstream.

## Re-run validation after fixes

After each auto-fix attempt, re-run `task lint`.

If all auto-fixes are exhausted and validation still fails, report:
1. The exact error message
2. The file and line causing the error
3. What fixes were attempted
4. Recommend manual intervention

## Success criteria

Validation passes when:
- `helmfile build` exits 0
- `helmfile list` shows expected releases
- `helmfile lint` finds no errors
- All manifest YAMLs are syntactically valid
- All secrets are properly encrypted

## Example invocation

### Auto-trigger after editing values

User edits `environments/production/vng-k8s/custom-values-discourse.yaml.gotmpl`.

Agent automatically:
1. Detects file change in `environments/`
2. Reads `releases/default-state-values.yaml.gotmpl` → appName=discourse, namespace=discourse
3. Sets env vars
4. Runs `task lint` (with WSL bridge if on Windows)
5. Reports: "✅ Validation passed" or "❌ Validation failed: ..."

### Manual trigger

User: `/gitops-validate staging/dev`

Agent:
1. Uses `staging/dev` as `HELMFILE_ENVIRONMENT`
2. Extracts appName/namespace from `releases/default-state-values.yaml.gotmpl`
3. Runs `task lint`
4. Reports results

## Known issues

### Helmfile v1 `.gotmpl` extension requirement

Helmfile v1 requires files containing Go template syntax (`{{ }}`) to use `.gotmpl` extension.

If you see:
```
failed to read helmfile.yaml: reading document at index 1. Started seeing this since Helmfile v1? Add the .gotmpl file extension
```

This is a repo-wide structural issue. The MPS templates may need updating for helmfile v1 compatibility. This skill does NOT auto-fix this — flag it to the user.

### Windows path conversion edge cases

- Network paths (`\\server\share`) cannot be bridged to WSL easily
- Paths with spaces must be quoted
- WSL path mount may differ from standard `/mnt/<drive>` if custom `wsl.conf` is used

### Remote taskfile caching

Task caches remote taskfiles. If the upstream template changes, you may need to clear Task's cache:
```bash
task --reset-cache
```

## Reference commands

```bash
# Fast validation
task lint

# Full validation with manifest checks
.\scripts\verify.ps1 -Mode all

# Encrypt secrets
task encrypt

# Template only (no lint)
task template
```
