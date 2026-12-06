# Github Workflows for Ansible Roles

[![Integration](https://github.com/systemli/github-ansible-workflow/actions/workflows/integration.yml/badge.svg)](https://github.com/systemli/github-ansible-workflow/actions/workflows/integration.yml)

## Continuous Integration (Molecule)

### Configuration

| Variable               | Type    | Default                                                             | Description                                        |
| ---------------------- | ------- | ------------------------------------------------------------------- | -------------------------------------------------- |
| distros                | string  | '[ "debian13", "debian12" ]'                                        | List of distributions to test against the Role     |
| python-dependencies    | string  | [see workflow](.github/workflows/ansible-integration-workflow.yaml) | Default pip dependencies for molecule              |
| molecule-config        | string  | [see workflow](.github/workflows/ansible-integration-workflow.yaml) | Configuration for molecule                         |
| disable-apparmor-mysql | boolean |  false                                                              |  Disable AppArmor MySQL Profile for the Job Runner |

### Usage

Create a workflow, e.g. `.github/workflows/integration.yaml`

```yaml
---
name: Integration

on:
  push:
    branches:
      - main
  pull_request:

jobs:
  integration:
    name: Integration
    uses: systemli/github-ansible-workflow/.github/workflows/ansible-integration-workflow.yaml@v1.6.1
    with:
      distros: '[ "debian13", "debian12", "ubuntu2404", "ubuntu2204" ]'
```

### Merge Dependabot pull requests

To merge Dependabot pull requests automatically once all tests passed, add a job to the
calling workflow that depends on the integration job:

```yaml
  auto-merge:
    name: Merge Automatically
    needs: integration
    if: >-
      github.event_name == 'pull_request' &&
      github.event.pull_request.user.login == 'dependabot[bot]'
    runs-on: ubuntu-24.04
    permissions: {}
    steps:
      - name: Obtain Access Token
        id: access_token
        uses: actions/create-github-app-token@f418cff399f7aef4c2f0ad47e25ca7a6abbdd6fc # v3.4.0
        with:
          app-id: ${{ vars.SYSTEMLI_APP_ID }}
          private-key: ${{ secrets.SYSTEMLI_APP_PRIVATE_KEY }}
          permission-contents: write
          permission-pull-requests: write

      - name: Merge
        env:
          GH_TOKEN: ${{ steps.access_token.outputs.token }}
          GH_REPO: ${{ github.repository }}
          PR_NUMBER: ${{ github.event.pull_request.number }}
          HEAD_SHA: ${{ github.event.pull_request.head.sha }}
        run: gh pr merge "$PR_NUMBER" --admin --squash --delete-branch --match-head-commit "$HEAD_SHA"
```

## Ansible Galaxy

### Configuration

| Variable     | Type   | Default | Description                                   |
| ------------ | ------ | ------- | --------------------------------------------- |
| git-branch   | string | main    | Git branch or tag Ansible Galaxy imports from |
| galaxy-token | secret |         | Secret for Ansible Galaxy                     |

### Usage

Create a workflow, e.g. `.github/workflows/galaxy.yaml`

```yaml
---
name: Ansible Galaxy

on:
  push:
    tags:
      - "*"

jobs:
  galaxy:
    name: Ansible Galaxy
    uses: systemli/github-ansible-workflow/.github/workflows/ansible-galaxy-workflow.yaml@main
    with:
      git-branch: ${{ github.ref_name }}
    secrets:
      galaxy-token: ${{ secrets.galaxy_api_key }}
```
