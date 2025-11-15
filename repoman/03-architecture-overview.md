# Architecture Overview

This document provides a high-level overview of TrendRadar's architecture, including its module graph, data flow, and deployment topology.

## 1. Module Graph

The following diagram illustrates the key modules in the TrendRadar application and their relationships:

```mermaid
graph TD
    subgraph "Core Logic"
        A[main.py] --> B[DataFetcher];
        A --> C[NewsAnalyzer];
        A --> D[PushRecordManager];
    end

    subgraph "MCP Server"
        E[mcp_server/server.py] --> F[fastmcp];
        E --> G[mcp_server/tools];
        G --> H[mcp_server/services];
        H --> A;
    end

    subgraph "Configuration"
        I[config/config.yaml] --> A;
        J[config/frequency_words.txt] --> A;
    end

    subgraph "Deployment"
        K[Dockerfile] --> L[Docker Image];
        M[.github/workflows/crawler.yml] --> N[GitHub Actions];
    end

    A --> I;
    A --> J;
    C --> B;
```

- **Core Logic**: `main.py` is the primary entry point for the core application, orchestrating the data fetching, analysis, and notification processes.
- **MCP Server**: The `mcp_server` module provides an AI-powered analysis server, which can be accessed through various clients.
- **Configuration**: The application's behavior is configured through `config.yaml` and `frequency_words.txt`.
- **Deployment**: TrendRadar can be deployed as a Docker container or through GitHub Actions.

## 2. Data Flow

The following diagram illustrates the flow of data through the TrendRadar application:

```mermaid
sequenceDiagram
    participant User
    participant GitHub Actions / Docker
    participant TrendRadar
    participant News Sources
    participant Notification Channels

    User->>TrendRadar: Configure keywords and settings
    GitHub Actions / Docker->>TrendRadar: Trigger execution
    TrendRadar->>News Sources: Fetch news data
    News Sources-->>TrendRadar: Return news data
    TrendRadar->>TrendRadar: Analyze and filter news
    TrendRadar->>Notification Channels: Send notifications
    Notification Channels-->>User: Receive notifications
```

- **User**: Configures the application by defining keywords and notification settings.
- **GitHub Actions / Docker**: Triggers the execution of the TrendRadar application on a schedule.
- **TrendRadar**: Fetches news data from various sources, analyzes and filters it, and sends notifications.
- **News Sources**: Provide the raw news data to the TrendRadar application.
- **Notification Channels**: Deliver the filtered and analyzed news data to the user.

## 3. Deployment Topology

The following diagram illustrates the deployment topology of the TrendRadar application:

```mermaid
graph TD
    subgraph "Local Development"
        A[Developer Machine] --> B[Python Environment];
        B --> C[uv];
        C --> D[TrendRadar];
    end

    subgraph "Docker Deployment"
        E[Docker Host] --> F[Docker Engine];
        F --> G[TrendRadar Container];
    end

    subgraph "GitHub Actions Deployment"
        H[GitHub Actions Runner] --> I[Python Environment];
        I --> J[uv];
        J --> K[TrendRadar];
    end
```

- **Local Development**: Developers can run TrendRadar locally using a Python environment and the `uv` package manager.
- **Docker Deployment**: TrendRadar can be deployed as a Docker container, providing a consistent and isolated environment.
- **GitHub Actions Deployment**: TrendRadar can be deployed using GitHub Actions, allowing for automated and scheduled execution.

---

---
