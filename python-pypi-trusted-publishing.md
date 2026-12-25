# PyPI Trusted Publishing

## Purpose

Publish Python packages to PyPI automatically using GitHub Actions and Trusted Publishing (OIDC). No PyPI API tokens or GitHub Secrets are required.

## 1. Configure PyPI Trusted Publisher

Open the project's PyPI settings:

https://pypi.org/manage/projects/

Select the project → **Manage → Publishing → Add a new publisher**.

Configure:

| Field | Value |
|---|---|
| Owner | `andrewalevin` |
| Repository name | `<repository>` |
| Workflow name | `publish.yml` |
| Environment name | `pypi` |

**Important:** Each PyPI project must have its own matching repository configuration.

## 2. Configure GitHub Environment

In the GitHub repository:

Settings → Environments → New environment

Create an environment named:

`pypi`

## 3. Add publishing workflow

Create `.github/workflows/publish.yml`.

The workflow should:
- Trigger on version tags (`v*`).
- Build the package using `python -m build`.
- Validate distributions using `twine check`.
- Publish using `pypa/gh-action-pypi-publish@release/v1`.
- Use `environment: pypi`.
- Grant `id-token: write` to the publishing job.

## 4. Release a new version

Update the version in `pyproject.toml`.

```bash
git add .
git commit -m "Release v0.1.0"
git push origin main

git tag v0.1.0
git push origin v0.1.0
```

GitHub Actions will automatically build and publish the package.

## Troubleshooting

`invalid-publisher` usually means the Trusted Publisher configuration does not match the GitHub OIDC claims.

Check:
- Repository owner
- Repository name
- Workflow filename
- GitHub Environment name

The values must match exactly.

## References

- https://docs.pypi.org/trusted-publishers/
- https://docs.pypi.org/trusted-publishers/adding-a-publisher/
- https://packaging.python.org/en/latest/guides/publishing-package-distribution-releases-using-github-actions-ci-cd-workflows/
