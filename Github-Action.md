# Github Actions Examples
You will need to configure your [secrets](https://docs.github.com/en/actions/security-for-github-actions/security-guides/using-secrets-in-github-actions#creating-secrets-for-a-repository) and [variables](https://docs.github.com/en/actions/writing-workflows/choosing-what-your-workflow-does/variables#creating-configuration-variables-for-a-repository) in your repository before continuing.

## Basic Usage with Github Actions

```yaml
name: git2kandji
on:
  push:
    branches: 
      - main
jobs:
  sync_kandji:
    runs-on: ubuntu-latest
    name: git2kandji
    steps:
      - name: checkout
        uses: actions/checkout@main
      - name: git2kandji
        uses: moojomoore/git2kandji@main
        with: 
          KANDJI_SUBDOMAIN: ${{ vars.KANDJI_SUBDOMAIN }}
          KANDJI_REGION: ${{ vars.KANDJI_REGION }}
          KANDJI_TOKEN: ${{ secrets.KANDJI_TOKEN }}
```

## Example with Only Updating Scripts
```yaml
name: git2kandji
on:
  push:
    branches: 
      - main
jobs:
  sync_kandji:
    runs-on: ubuntu-latest
    name: git2kandji
    steps:
      - name: checkout
        uses: actions/checkout@main
      - name: git2kandji
        uses: moojomoore/git2kandji@main
        with: 
          KANDJI_SUBDOMAIN: ${{ vars.KANDJI_SUBDOMAIN }}
          KANDJI_REGION: ${{ vars.KANDJI_REGION }}
          KANDJI_TOKEN: ${{ secrets.KANDJI_TOKEN }}
          ONLY_SCRIPTS: true
```

## Example with Only Updating Profiles
```yaml
name: git2kandji
on:
  push:
    branches: 
      - main
jobs:
  sync_kandji:
    runs-on: ubuntu-latest
    name: git2kandji
    steps:
      - name: checkout
        uses: actions/checkout@main
      - name: git2kandji
        uses: moojomoore/git2kandji@main
        with: 
          KANDJI_SUBDOMAIN: ${{ vars.KANDJI_SUBDOMAIN }}
          KANDJI_REGION: ${{ vars.KANDJI_REGION }}
          KANDJI_TOKEN: ${{ secrets.KANDJI_TOKEN }}
          ONLY_PROFILES: true
```

## Example with Passing Different Values
```yaml
name: git2kandji
on:
  push:
    branches: 
      - main
jobs:
  sync_kandji:
    runs-on: ubuntu-latest
    name: git2kandji
    steps:
      - name: checkout
        uses: actions/checkout@main
      - name: git2kandji
        uses: moojomoore/git2kandji@main
        with: 
          KANDJI_SUBDOMAIN: ${{ vars.KANDJI_SUBDOMAIN }}
          KANDJI_REGION: ${{ vars.KANDJI_REGION }}
          KANDJI_TOKEN: ${{ secrets.KANDJI_TOKEN }}
          DELETE: true
          SCRIPT_DIR: 'custom-scripts'
```