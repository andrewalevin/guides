# 📦 PyPI Trusted Publishing

Publish Python packages to PyPI automatically via GitHub Actions — without API tokens or GitHub Secrets.

## ⚙️ Setup

### 1. PyPI Trusted Publisher

Open [PyPI Publishing Settings](https://pypi.org/manage/projects/) → Project → **Manage → Publishing → Add a new publisher**.

| Field | Value |
|---|---|
| Owner | `andrewalevin` |
| Repository | `<repository>` |
| Workflow | `publish.yml` |
| Environment | `pypi` |

⚠️ Each PyPI project requires its own publisher.

### 2. GitHub Environment

GitHub Repository → **Settings → Environments → New environment**

Create: `pypi`

### 3. Add Workflow

Create `.github/workflows/publish.yml` using the template below.

Replace `<package>` with the PyPI package name.

## 📤 Release

Update the version in `pyproject.toml`, then:

```bash
git add .
git commit -m "Release v0.1.0"
git push origin main

git tag v0.1.0
git push origin v0.1.0
```

⚠️ The Git tag must match the package version.

GitHub Actions builds and publishes the package automatically.

## 📄 publish.yml

```yaml
name: 📦 Publish to PyPI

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

    environment:
      name: pypi
      url: https://pypi.org/p/<package>

    permissions:
      id-token: write

    steps:
      - uses: actions/download-artifact@v4
        with:
          name: python-package
          path: dist/

      - uses: pypa/gh-action-pypi-publish@release/v1
```

## 📚 References

- [PyPI Trusted Publishers](https://docs.pypi.org/trusted-publishers/)
- [Adding a Publisher](https://docs.pypi.org/trusted-publishers/adding-a-publisher/)
- [Python Package Publishing Guide](https://packaging.python.org/en/latest/guides/publishing-package-distribution-releases-using-github-actions-ci-cd-workflows/)
