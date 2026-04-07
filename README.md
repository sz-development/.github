# sz-development shared workflows

Reusable GitHub Actions workflow templates for repos tagged `claude-managed`.

## Available Workflows

| Workflow | Purpose | Trigger |
|----------|---------|---------|
| `ci.yml` | Lint, build, test, security scan | `workflow_call` from PR workflows |
| `cd.yml` | Build container, deploy to Azure Container Apps | `workflow_call` from push-to-main workflows |
| `release.yml` | Tag release, generate changelog, notify Teams | `workflow_call` from tag workflows |
| `notify-teams.yml` | Post adaptive card to Teams channel | `workflow_call` from other workflows |

## Usage

In a `claude-managed` repo, create `.github/workflows/main.yml`:

```yaml
name: CI/CD
on:
  pull_request:
  push:
    branches: [main]
    tags: ["v*"]

jobs:
  ci:
    if: github.event_name == 'pull_request'
    uses: sz-development/.github/.github/workflow-templates/ci.yml@main

  cd:
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'
    uses: sz-development/.github/.github/workflow-templates/cd.yml@main
    with:
      acr-name: szdevacr
      image-name: my-app
      container-app-name: my-app
      resource-group: sz-dev-rg
    secrets: inherit

  release:
    if: startsWith(github.ref, 'refs/tags/v')
    uses: sz-development/.github/.github/workflow-templates/release.yml@main
    secrets: inherit
```
