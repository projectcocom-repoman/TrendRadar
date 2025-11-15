# CI/CD Pipeline

This document provides a detailed analysis of the CI/CD pipelines for the TrendRadar project, as defined in the `.github/workflows` directory.

## 1. `crawler.yml` - Main Application Pipeline

This workflow is responsible for the core functionality of the project: crawling news data, analyzing it, and sending notifications.

-   **Triggers**:
    -   **Scheduled**: The workflow is triggered on a cron schedule (`0 * * * *`), which runs it at the beginning of every hour.
    -   **Manual**: The workflow can be manually triggered through the GitHub Actions UI (`workflow_dispatch`).

-   **Job**: `crawl`
    -   **Runner**: `ubuntu-latest`
    -   **Steps**:
        1.  **Checkout**: Checks out the repository code.
        2.  **Set up Python**: Sets up a Python 3.10 environment.
        3.  **Install dependencies**: Installs the Python dependencies from `requirements.txt`.
        4.  **Verify required files**: Checks for the existence of `config/config.yaml` and `config/frequency_words.txt`.
        5.  **Run crawler**: Executes the main application script (`main.py`). It uses GitHub Secrets to inject the necessary webhook URLs and credentials as environment variables.
        6.  **Commit and push if changes**: After the script runs, this step checks if any files have been modified (e.g., the generated `index.html` report). If so, it commits and pushes the changes to the repository.

-   **Cache Strategy**: There is no explicit caching of dependencies in this workflow. This means that the dependencies will be downloaded and installed on every run.

## 2. `docker.yml` - Docker Image Pipeline

This workflow is responsible for building and pushing the multi-architecture Docker image to Docker Hub.

-   **Triggers**:
    -   **Tag Push**: The workflow is triggered whenever a new tag starting with `v` (e.g., `v1.2.3`) is pushed to the repository.
    -   **Manual**: The workflow can be manually triggered through the GitHub Actions UI (`workflow_dispatch`).

-   **Job**: `build`
    -   **Runner**: `ubuntu-latest`
    -   **Steps**:
        1.  **Checkout**: Checks out the repository code.
        2.  **Set up QEMU**: Sets up QEMU to enable multi-architecture builds.
        3.  **Set up Docker Buildx**: Sets up Docker Buildx, which is required for multi-architecture builds.
        4.  **Login to Docker Hub**: Logs in to Docker Hub using secrets.
        5.  **Extract metadata**: Extracts metadata from the Git tag to generate Docker image tags (e.g., `latest`, `v1.2.3`, `1.2`).
        6.  **Build and push**: Builds the Docker image for `linux/amd64` and `linux/arm64` platforms and pushes it to Docker Hub.

-   **Cache Strategy**: This workflow uses `type=gha` for caching, which means that Docker layers will be cached using GitHub Actions' cache. This can significantly speed up subsequent builds.

---

---
