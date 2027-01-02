# 🏷️ README Release Badges

Add release badges and the repository link to a project's `README.md`.

## 📍 Placement

Keep the README entirely in English.

1. Add badges directly below the project title.
2. Put the repository URL near the top, directly below the badges.
3. Keep the existing README structure and content. Do not rewrite unrelated sections.

## 🏷️ Badges

Add badges in this order. Include only services actually used by the project.

### GitHub

Latest Git tag:

```markdown
[![GitHub Tag](https://img.shields.io/github/v/tag/OWNER/REPOSITORY?logo=github)](https://github.com/OWNER/REPOSITORY/tags)
```

### PyPI

Add both badges only if the project is published on PyPI and has a PyPI publishing workflow.

```markdown
[![PyPI](https://github.com/OWNER/REPOSITORY/actions/workflows/WORKFLOW_FILE/badge.svg)](https://github.com/OWNER/REPOSITORY/actions/workflows/WORKFLOW_FILE)
[![PyPI](https://img.shields.io/pypi/v/PACKAGE?logo=pypi&logoColor=white)](https://pypi.org/project/PACKAGE/)
```

### Docker Hub

Add both badges only if the project publishes an image to Docker Hub and has a Docker publishing workflow.

```markdown
[![Docker Hub](https://github.com/OWNER/REPOSITORY/actions/workflows/WORKFLOW_FILE/badge.svg)](https://github.com/OWNER/REPOSITORY/actions/workflows/WORKFLOW_FILE)
[![Docker](https://img.shields.io/docker/v/USERNAME/IMAGE?label=Docker&logo=docker&sort=semver)](https://hub.docker.com/r/USERNAME/IMAGE/tags)
```

Replace every placeholder with the project's actual values. Use the exact workflow filename from `.github/workflows/`.

## 🤖 Instructions for LLM

When updating a README:

1. Inspect the repository, `README.md`, Git tags, `.github/workflows/`, `pyproject.toml` and Docker configuration.
2. Identify the actual GitHub repository, PyPI package name, Docker Hub image and publishing workflow filenames. Do not guess.
3. Add the GitHub latest-tag badge first.
4. Add the PyPI workflow and version badges when PyPI is used.
5. Add the Docker Hub workflow and version badges when Docker Hub is used.
6. Add the repository URL near the top.
7. Keep badges directly below the title and in the order specified above.
8. Preserve the existing README style and content. Keep the entire README in English.
9. Do not add badges for services or workflows the project does not use.

Use this guide as the standard whenever preparing or updating a project README.
