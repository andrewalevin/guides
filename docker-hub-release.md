# 🐳 Docker Hub Release with GitHub Actions

Build and publish a multi-platform Docker image to Docker Hub after a successful PyPI release. The workflow also keeps the Docker Hub repository overview synchronized with the GitHub README.

## ⚙️ Setup

### 1. Docker Hub repository

Create the Docker Hub repository that will receive the image.

For this example:

- Docker Hub namespace: `andrewlevin`
- Repository: `ghostpost`
- Image: `andrewlevin/ghostpost`

### 2. Docker Hub access token

Create a Docker Hub Personal Access Token with **Read & Write & Delete** permissions.

The token is used both to push images and to update the repository description.

### 3. GitHub Actions variables and secrets

In GitHub Repository → **Settings → Secrets and variables → Actions**, configure:

| Name | Type | Value |
|---|---|---|
| `DOCKERHUB_USERNAME` | Variable (or Secret) | Docker Hub username / namespace |
| `DOCKERHUB_TOKEN` | Secret | Docker Hub Personal Access Token |

The workflow accepts `DOCKERHUB_USERNAME` from either repository variables or secrets. Never store the access token as a plain variable.

### 4. Dockerfile and README

The repository must contain a `Dockerfile` at its root. The workflow reads the Docker Hub overview from the root `README.md`.

## 🚀 Workflow behavior

The workflow has two triggers:

- **PyPI release completed:** after the `📦 PyPI Release` workflow succeeds for a version tag, build and push the Docker image for `linux/amd64` and `linux/arm64`.
- **README or workflow changed on `main`:** update the Docker Hub repository overview from `README.md`.

The release job publishes three tags:

| Tag | Meaning |
|---|---|
| `<version>` | Exact release version, for example `0.1.0` |
| `<major>.<minor>` | Latest patch release in that minor series, for example `0.1` |
| `latest` | Latest published release |

The README synchronization job also runs after a successful release workflow.

## 📄 .github/workflows/docker-release.yml

The following is the complete workflow used by [GhostPost](https://github.com/andrewalevin/ghostpost/blob/main/.github/workflows/docker-release.yml):

```yaml
name: 🐳 Docker Hub Release

on:
  push:
    branches:
      - main
    paths:
      - README.md
      - .github/workflows/docker-release.yml

  workflow_run:
    workflows:
      - "📦 PyPI Release"
    types:
      - completed

permissions:
  contents: read

concurrency:
  group: docker-publish-${{ github.event.workflow_run.head_sha || github.sha }}
  cancel-in-progress: false

jobs:
  publish:
    if: >-
      github.event_name == 'workflow_run' &&
      github.event.workflow_run.conclusion == 'success' &&
      github.event.workflow_run.event == 'push' &&
      github.event.workflow_run.head_repository.full_name == github.repository &&
      startsWith(github.event.workflow_run.head_branch, 'v')

    runs-on: ubuntu-latest

    env:
      DOCKERHUB_USERNAME: ${{ vars.DOCKERHUB_USERNAME || secrets.DOCKERHUB_USERNAME }}

    steps:
      - name: Checkout
        uses: actions/checkout@v4
        with:
          ref: ${{ github.event.workflow_run.head_sha }}
          persist-credentials: false

      - name: Extract version
        id: version
        env:
          TAG: ${{ github.event.workflow_run.head_branch }}
        run: |
          if [[ ! "$TAG" =~ ^v[0-9]+\.[0-9]+\.[0-9]+$ ]]; then
            echo "Invalid release tag: $TAG"
            exit 1
          fi

          VERSION="${TAG#v}"
          MINOR="${VERSION%.*}"

          echo "version=$VERSION" >> "$GITHUB_OUTPUT"
          echo "minor=$MINOR" >> "$GITHUB_OUTPUT"

      - name: Validate Docker Hub credentials
        run: |
          if [[ -z "$DOCKERHUB_USERNAME" ]]; then
            echo "::error::DOCKERHUB_USERNAME is missing in Variables and Secrets"
            exit 1
          fi

          if [[ -z "$DOCKERHUB_TOKEN" ]]; then
            echo "::error::DOCKERHUB_TOKEN is missing"
            exit 1
          fi
        env:
          DOCKERHUB_TOKEN: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Set up QEMU
        uses: docker/setup-qemu-action@v3

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Log in to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ env.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Build and push
        uses: docker/build-push-action@v6
        with:
          context: .
          platforms: linux/amd64,linux/arm64
          push: true
          tags: |
            ${{ env.DOCKERHUB_USERNAME }}/ghostpost:${{ steps.version.outputs.version }}
            ${{ env.DOCKERHUB_USERNAME }}/ghostpost:${{ steps.version.outputs.minor }}
            ${{ env.DOCKERHUB_USERNAME }}/ghostpost:latest
          cache-from: type=gha
          cache-to: type=gha,mode=max

  update-readme:
    if: >-
      github.event_name == 'push' ||
      (
        github.event_name == 'workflow_run' &&
        github.event.workflow_run.conclusion == 'success' &&
        github.event.workflow_run.event == 'push' &&
        github.event.workflow_run.head_repository.full_name == github.repository &&
        startsWith(github.event.workflow_run.head_branch, 'v')
      )

    runs-on: ubuntu-latest

    env:
      DOCKERHUB_USERNAME: ${{ vars.DOCKERHUB_USERNAME || secrets.DOCKERHUB_USERNAME }}

    steps:
      - name: Checkout
        uses: actions/checkout@v4
        with:
          ref: ${{ github.event_name == 'workflow_run' && github.event.workflow_run.head_sha || github.sha }}
          persist-credentials: false

      - name: Validate Docker Hub credentials
        run: |
          if [[ -z "$DOCKERHUB_USERNAME" ]]; then
            echo "::error::DOCKERHUB_USERNAME is missing in Variables and Secrets"
            exit 1
          fi

          if [[ -z "$DOCKERHUB_TOKEN" ]]; then
            echo "::error::DOCKERHUB_TOKEN is missing"
            exit 1
          fi
        env:
          DOCKERHUB_TOKEN: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Update Docker Hub README
        uses: peter-evans/dockerhub-description@v5
        with:
          username: ${{ env.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}
          repository: ${{ env.DOCKERHUB_USERNAME }}/ghostpost
          readme-filepath: README.md
```

## 🔗 References

- [Docker Hub Description action](https://github.com/peter-evans/dockerhub-description)
- [Docker documentation: Update Docker Hub description with GitHub Actions](https://docs.docker.com/build/ci/github-actions/update-dockerhub-desc/)
- [Docker Buildx GitHub Actions](https://docs.docker.com/build/ci/github-actions/)
