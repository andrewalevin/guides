# 🚀 PyPI Trusted Publishing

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

### 3. GitHub Actions

Create `.github/workflows/publish.yml` using the [PyPI publishing workflow](https://packaging.python.org/en/latest/guides/publishing-package-distribution-releases-using-github-actions-ci-cd-workflows/).

## 📤 Release

Update the version in `pyproject.toml`, then:

```bash
git add .
git commit -m "Release v0.1.0"
git push origin main

git tag v0.1.0
git push origin v0.1.0
```

GitHub Actions builds and publishes the package automatically.

## 📚 References

- [PyPI Trusted Publishers](https://docs.pypi.org/trusted-publishers/)
- [Adding a Publisher](https://docs.pypi.org/trusted-publishers/adding-a-publisher/)
