# 📦 PyPI Release with GitHub Actions

Build and publish a Python package to PyPI automatically when a version tag is pushed. This workflow uses **PyPI Trusted Publishing** (OIDC), so no PyPI API token or GitHub secret is required.

## ⚙️ Setup

### 1. Configure a Trusted Publisher on PyPI

Open the PyPI project → **Manage → Publishing → Add a new publisher**.

For the [GhostPost](https://github.com/andrewalevin/ghostpost) repository, use:

| Field | Value |
|---|---|
| PyPI project | Your package name |
| Owner | `andrewalevin` |
| Repository name | `ghostpost` |
| Workflow name | `pypi-release.yml` |
| Environment name | Leave empty |

The environment field is empty because this workflow does not declare a GitHub Actions environment. If you later add an environment to the `publish` job, configure the same environment name in the PyPI Trusted Publisher.

Each PyPI project needs its own Trusted Publisher configuration.

### 2. Check the package configuration

The repository must have a valid Python packaging configuration (for example, `pyproject.toml`) and build successfully with:

```bash
python -m pip install build twine
python -m build
python -m twine check dist/*
```

The version in the package metadata must match the version represented by the Git tag.

### 3. Add the workflow

Create `.github/workflows/pypi-release.yml` with the complete workflow below.

No `PYPI_TOKEN`, username, or password is needed. The `id-token: write` permission on the publish job enables GitHub OIDC authentication.

## 🚀 Release

Update the package version, commit and push your changes, then create and push a matching version tag:

```bash
git add .
git commit -m "Release v0.1.0"
git push origin main

git tag v0.1.0
git push origin v0.1.0
```

Pushing a tag matching `v*` starts the workflow. The build job creates and validates the source distribution and wheel; the publish job downloads those artifacts and uploads them to PyPI.

## 📄 .github/workflows/pypi-release.yml

The following is the complete workflow used by [GhostPost](https://github.com/andrewalevin/ghostpost/blob/main/.github/workflows/pypi-release.yml):

```yaml
name: 📦 PyPI Release

on:
  push:
    tags:
      - "v*"

permissions:
  contents: read

concurrency:
  group: pypi-publish-${{ github.ref }}
  cancel-in-progress: false

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-python@v5
        with:
          python-version: "3.x"

      - name: Build package
        run: |
          python -m pip install build twine
          python -m build
          python -m twine check dist/*

      - uses: actions/upload-artifact@v4
        with:
          name: python-package
          path: dist/

  publish:
    needs: build
    runs-on: ubuntu-latest

    permissions:
      id-token: write

    steps:
      - uses: actions/download-artifact@v4
        with:
          name: python-package
          path: dist/

      - uses: pypa/gh-action-pypi-publish@release/v1
```

## 🔍 Troubleshooting

- **Trusted publisher not found:** verify the PyPI project, owner, repository name, workflow filename, and environment field. They must match the GitHub workflow.
- **OIDC permission error:** keep `id-token: write` on the `publish` job.
- **Build or metadata error:** run the build and `twine check` commands locally and verify the package version.
- **Tag mismatch:** ensure the pushed tag and package metadata use the same version, including the `v` prefix only in the Git tag (for example, tag `v0.1.0`, package version `0.1.0`).

## 🔗 References

- [PyPI Trusted Publishers](https://docs.pypi.org/trusted-publishers/)
- [Configuring OpenID Connect in PyPI](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-pypi)
- [PyPA: Publishing package distribution releases using GitHub Actions](https://packaging.python.org/en/latest/guides/publishing-package-distribution-releases-using-github-actions-ci-cd-workflows/)
- [pypa/gh-action-pypi-publish](https://github.com/pypa/gh-action-pypi-publish)
