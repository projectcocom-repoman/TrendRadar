# Package Metadata

This document provides a detailed breakdown of the package metadata for the TrendRadar project, based on the `pyproject.toml` file.

## 1. `pyproject.toml` Verbatim

```toml
[project]
name = "trendradar-mcp"
version = "1.0.1"
description = "TrendRadar MCP Server - 新闻热点聚合工具"
requires-python = ">=3.10"
dependencies = [
    "requests>=2.32.5,<3.0.0",
    "pytz>=2025.2,<2026.0",
    "PyYAML>=6.0.3,<7.0.0",
    "fastmcp>=2.12.0,<2.14.0",
    "websockets>=13.0,<14.0",
]

[project.scripts]
trendradar = "mcp_server.server:run_server"

[dependency-groups]
dev = []

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[tool.hatch.build.targets.wheel]
packages = ["mcp_server"]
```

## 2. Interpreted Dependency Tree

The following is an interpreted dependency tree for the TrendRadar project, including the sub-dependencies of the main runtime dependencies.

```
trendradar-mcp==1.0.1
├── requests>=2.32.5,<3.0.0
│   ├── charset-normalizer>=2,<4
│   ├── idna>=2.5,<4
│   ├── urllib3>=1.21.1,<3
│   └── certifi>=2017.4.17
├── pytz>=2025.2,<2026.0
├── PyYAML>=6.0.3,<7.0.0
├── fastmcp>=2.12.0,<2.14.0
│   └── websockets>=13.0,<14.0
└── websockets>=13.0,<14.0
```

- **`requests`**: A popular library for making HTTP requests, it brings in several of its own dependencies for character encoding, internationalized domain names, and certificate validation.
- **`pytz`**: Used for handling timezones.
- **`PyYAML`**: Used for parsing the `config.yaml` file.
- **`fastmcp`**: The core framework for the MCP server. It has a dependency on `websockets`.
- **`websockets`**: Used by `fastmcp` for handling websocket connections.

---

---
