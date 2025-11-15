# Dockerfile Telemetry

This document provides a detailed analysis of the `docker/Dockerfile` used to build the TrendRadar application image.

## 1. Dockerfile Analysis

The `Dockerfile` is a multi-stage build that starts from a `python:3.10-slim` base image.

### Image Layers

1.  **Base Image**: `python:3.10-slim` - A lightweight base image with Python 3.10 pre-installed.
2.  **Supercronic Installation**: This layer installs `supercronic`, a cron replacement that is used to run the application on a schedule. It includes logic to download the correct binary for the target architecture (`amd64` or `arm64`).
3.  **Dependency Installation**: This layer installs the Python dependencies listed in `requirements.txt`.
4.  **Application Code**: This layer copies the main application script (`main.py`) and the Docker-specific management script (`manage.py`).
5.  **Entrypoint**: This layer copies the `entrypoint.sh` script, converts it to LF line endings, and makes it executable.
6.  **Environment**: This layer sets the `PYTHONUNBUFFERED`, `CONFIG_PATH`, and `FREQUENCY_WORDS_PATH` environment variables.
7.  **Final Command**: The `ENTRYPOINT` is set to the `entrypoint.sh` script.

### Build-Time Arguments

-   **`TARGETARCH`**: This argument is used to select the correct `supercronic` binary to download. It is automatically set by Docker during the build process.

### Exposed Ports

The `Dockerfile` does not explicitly expose any ports. However, the `mcp_server` can be run in HTTP mode, which defaults to port `3333`. To access this port from outside the container, it would need to be published at runtime (e.g., `docker run -p 3333:3333 ...`).

### Health Check

There is no `HEALTHCHECK` instruction in the `Dockerfile`. This means that Docker will only monitor whether the container's main process is running, not whether the application is actually healthy.

### Signal Handling

The `entrypoint.sh` script is a simple shell script that executes `supercronic`. `supercronic` is designed to handle `SIGINT` and `SIGTERM` signals gracefully, which means that the container should shut down cleanly when stopped.

## 2. Final Image Size

The final image size is estimated to be around **200-250 MB**.

-   `python:3.10-slim`: ~115 MB
-   `supercronic`: ~10 MB
-   Python dependencies: ~140 MB
-   Application code: <1 MB

The use of a `-slim` base image and the cleanup of `apt` caches help to keep the image size relatively small.

---

---
