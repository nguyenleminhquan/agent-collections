# GitOps Testing Plan — MPS Pattern Repos

> Applies to: discourse-chart, descheduler-chart, n8n-chart, and any MPS-pattern GitOps repo.
> Environment: Windows dev machine with WSL containing GitOps toolchain.

## 1. Problem Statement

**Goal**: Validate GitOps repository changes locally before committing, without requiring live cluster access.

**Constraints**:
- Dev machine is Windows; GitOps tools (`task`, `helmfile`, `helm`, `kustomize`, `yq`, `sops`) run inside WSL
- No live cluster access during validation phase
- Must work across multiple MPS repos (discourse-chart, descheduler-chart, etc.)
- Must catch syntax errors, missing values, and structural issues before CI

## 2. Testing Levels

### Level 1: Static Analysis (Fast, no cluster)
**Goal**: Catch YAML syntax errors, missing files, and basic structural issues.

| Check | Command | What it catches |
|-------|---------|---------------|
| YAML syntax | `yq eval '.' <file>` | Malformed YAML, indentation errors |
| Kustomize build (manifests) | `kustomize build environments/<env>/manifests` | Missing resources, invalid kustomization |
| Kustomize build (secrets) | `kustomize build environments/<env>/secrets` | Invalid SopsSecret references |
| SOPS encryption check | `grep "^sops:" <file>` | Unencrypted `.secret` files |

**Execution time**: < 5 seconds  
**Runs on**: Every file save or pre-commit

### Level 2: Helmfile Validation (Medium, no cluster)
**Goal**: Validate Helmfile syntax, values rendering, and chart linting.

| Check | Command | What it catches |
|-------|---------|---------------|
| Helmfile build | `helmfile build` | Invalid gotmpl syntax, missing values files, env var errors |
| Helmfile list | `helmfile list` | Release discovery failures |
| Helm lint | `helmfile lint` | Chart-level validation (invalid values types, missing required fields) |

**Execution time**: 10-30 seconds  
**Runs on**: Before commit, in CI

### Level 3: Template Rendering (Medium, no cluster)
**Goal**: Generate actual Kubernetes manifests and verify they look correct.

| Check | Command | What it catches |
|-------|---------|---------------|
| Template rendering | `task template` | Rendering errors, invalid Kubernetes manifests |
| Manifest inspection | Manual review of `.local/` output | Logical errors, missing labels, wrong namespaces |

**Execution time**: 15-45 seconds  
**Runs on**: Before PR, before `task release`

### Level 4: Live Cluster Validation (Requires cluster access)
**Goal**: Verify rendered manifests against the live cluster state.

| Check | Command | What it catches |
|-------|---------|---------------|
| Diff against live | `task diff-live` | Drift detection, unexpected changes |
| Dry-run apply | `helmfile apply --dry-run` | RBAC issues, missing CRDs, resource conflicts |

**Execution time**: 30-120 seconds  
**Runs on**: Before deployment, in CI (with cluster credentials)

## 3. Execution Strategy by Platform

### On Windows (Primary environment)

#### Option A: Native PowerShell (Recommended if tools available)

If `task.exe`, `helmfile.exe`, `helm.exe`, `kustomize.exe`, `yq.exe` are on Windows PATH:

```powershell
# Set required env vars
$env:APP_NAME = "discourse"
$env:NAMESPACE = "discourse"
$env:HELMFILE_TEMPLATE_DIR = ".task/templates/helmfile"
$env:HELMFILE_ENVIRONMENT = "production/vng-k8s"

# Required for remote taskfiles
$env:TASK_X_REMOTE_TASKFILES = 1

# Run validation
task lint --yes
```

**Pros**: Fast, no path translation, direct error output  
**Cons**: Requires all tools installed on Windows

#### Option B: WSL Bridge (Fallback)

If tools are only in WSL:

```powershell
$env:TASK_X_REMOTE_TASKFILES = 1
.\scripts\verify.ps1 -Mode all
```

Or manually:

```powershell
$wslPath = "D:\VNG\Projects\GitOps\discourse-chart" -replace '^D:\', '/mnt/d/' -replace '\\', '/'
wsl.exe -e bash -c "cd $wslPath && export APP_NAME=discourse NAMESPACE=discourse HELMFILE_TEMPLATE_DIR=.task/templates/helmfile HELMFILE_ENVIRONMENT=production/vng-k8s && task lint --yes"
```

**Pros**: Works with existing WSL setup  
**Cons**: Path translation overhead, harder to parse errors

### On Linux/macOS (CI, or devs with native setups)

```bash
export APP_NAME=discourse
export NAMESPACE=discourse
export HELMFILE_TEMPLATE_DIR=.task/templates/helmfile
export HELMFILE_ENVIRONMENT=production/vng-k8s

task lint
```

## 4. CI/CD Integration

### GitLab CI (MPS standard)

```yaml
validate:
  stage: test
  image: alpine/helm:latest
  before_script:
    - apk add --no-cache bash curl
    - curl -sL https://taskfile.dev/install.sh | sh
    - mv ./bin/task /usr/local/bin/
  script:
    - export APP_NAME=${CI_PROJECT_NAME%-chart}
    - export NAMESPACE=$APP_NAME
    - export HELMFILE_TEMPLATE_DIR=.task/templates/helmfile
    - export HELMFILE_ENVIRONMENT=production/vng-k8s
    - task lint --yes
  rules:
    - if: $CI_MERGE_REQUEST_ID
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
```

### Pre-commit Hook (Local)

```bash
#!/bin/bash
# .git/hooks/pre-commit
set -e

echo "Running GitOps validation..."

# Level 1: Static analysis
for f in environments/*/*/*/manifests/*.yaml; do
    yq eval '.' "$f" > /dev/null
done
kustomize build environments/${HELMFILE_ENVIRONMENT}/manifests > /dev/null
kustomize build environments/${HELMFILE_ENVIRONMENT}/secrets > /dev/null

# Level 2: Helmfile validation
if [ -n "$HELMFILE_ENVIRONMENT" ]; then
    task lint --yes
fi

echo "Validation passed"
```

## 5. Auto-fix Rules

When validation fails, attempt fixes in this order:

| Issue | Detection | Fix | Retry |
|-------|-----------|-----|-------|
| Missing `TASK_X_REMOTE_TASKFILES` | "Remote taskfiles are not enabled" | `$env:TASK_X_REMOTE_TASKFILES=1` | Yes |
| Trust prompt | "not trusted by user" | Add `--yes` flag | Yes |
| Missing env vars | `requiredEnv` error | Infer from `releases/default-state-values.yaml.gotmpl` | Yes |
| Unencrypted secrets | `.secret` file without `sops:` header | Run `task encrypt` | Yes |
| BOM/CRLF in YAML | `yq` parse errors | Strip BOM, convert CRLF→LF | Yes |
| Missing final newline | Git diff shows `\ No newline at end of file` | Add newline | Yes |
| Shell execution on Windows | `exec: "/bin/sh"` in template | Replace with Sprig `regexReplaceAll` | Yes |
| Helmfile v1 `.gotmpl` | "Add the .gotmpl file extension" | Manual fix required | No |
| Structural YAML errors | Helmfile parse failures | Manual fix required | No |

## 6. Success Criteria

A GitOps repo change is considered "tested" when:

1. ✅ All manifest YAMLs pass `yq eval`
2. ✅ `kustomize build` succeeds for both `manifests/` and `secrets/`
3. ✅ `helmfile build` renders without errors
4. ✅ `helmfile list` discovers all expected releases
5. ✅ `helmfile lint` passes with no errors
6. ✅ All `.secret` files are encrypted (have `sops:` header)
7. ✅ (Optional) `task template` produces expected output in `.local/`

## 7. Implementation Checklist

### Per-repo setup
- [ ] Ensure `scripts/verify.ps1` exists (Windows bridge)
- [ ] Ensure `scripts/pre-commit.sh` exists
- [ ] Ensure `releases/default-state-values.yaml.gotmpl` has correct `appName` and `namespace`
- [ ] Document `HELMFILE_ENVIRONMENT` default in AGENTS.md

### Dev machine setup
- [ ] Install `task` on Windows OR in WSL
- [ ] Install `helmfile`, `helm`, `kustomize`, `yq`, `sops` in WSL
- [ ] Set `$env:TASK_X_REMOTE_TASKFILES=1` in PowerShell profile
- [ ] Configure WSL path mounting (standard `/mnt/<drive>`)

### CI setup
- [ ] Add `validate` job to `.gitlab-ci.yml`
- [ ] Install `task` in CI image
- [ ] Set required env vars in CI variables
- [ ] Run `task lint --yes` on MR and main branch

## 8. Troubleshooting

### "Remote taskfiles are not enabled"
```powershell
$env:TASK_X_REMOTE_TASKFILES=1
task lint --yes
```

### "not trusted by user"
```powershell
$env:TASK_X_REMOTE_TASKFILES=1
task lint --yes
```

### "exec: \"/bin/sh\": executable file not found"
This is a cross-platform template issue. See [Auto-fix Rules](#5-auto-fix-rules).

### "Add the .gotmpl file extension"
Helmfile v1 strictness. Check if the repo needs structural updates for v1 compatibility.

### WSL path not found
Verify WSL is running:
```powershell
wsl.exe -e bash -c "pwd"
```
If WSL is not responding, start it:
```powershell
wsl.exe
```

## 9. OpenCode Skill Integration

The `gitops-validate` skill should:

1. Auto-trigger after editing GitOps files
2. Support manual `/gitops-validate [environment]` command
3. Execute the validation workflow above
4. Apply auto-fix rules when validation fails
5. Report structured results to the user

See `skills/gitops-validate/SKILL.md` for the skill definition.
