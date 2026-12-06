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
