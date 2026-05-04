# Agent Collections

Reusable OpenCode skills, documentation, and tooling for MPS-pattern GitOps repositories.

## Contents

### Skills
- **`skills/gitops-validate/`** — OpenCode skill for validating Helmfile + ArgoCD + SOPS repos after editing values, manifests, or secrets. Works on Windows (native PowerShell or WSL bridge) and Linux/macOS.

### Documentation
- **`docs/GITOPS_TESTING_PLAN.md`** — 4-level testing strategy (static analysis → helmfile validation → template rendering → live cluster), execution strategies by platform, CI integration, and auto-fix rules.

## Usage

### Register the skill in your OpenCode client

Add to your OpenCode config (e.g., `~/.config/opencode/config.yaml` or equivalent):

```yaml
skills:
  - path: D:/VNG/Projects/agent-collections/skills/gitops-validate
```

Or copy the skill directory into your global skills path.

### Manual invocation

Once registered, trigger validation in any MPS-pattern repo:

```
/gitops-validate [environment]
```

Default environment: `production/vng-k8s`

### Auto-trigger

The skill auto-triggers after edits to:
- `environments/**`
- `releases/**`
- `manifests/**`
- `secrets/**`
- `helmfile.yaml*`
- `argocd-applicationset*.yaml`

## Updating

To update from this repo:

```bash
cd D:/VNG/Projects/agent-collections
git pull
```

Then refresh your OpenCode client skill registration if needed.

## License

Internal MPS use.
