# Dependency Inventory

This document provides a detailed inventory of the dependencies used in the TrendRadar project, including their licenses, sizes, and any known vulnerabilities.

## 1. Runtime Dependencies

These are the core dependencies required for the application to run. They are defined in `pyproject.toml`.

| Package     | Version Range     | License   | Est. Download Size | Description                               |
| ----------- | ----------------- | --------- | ------------------ | ----------------------------------------- |
| `requests`  | `>=2.32.5,<3.0.0` | Apache-2.0| ~70 KB             | For making HTTP requests to news sources.   |
| `pytz`      | `>=2025.2,<2026.0`| MIT       | ~50 KB             | For timezone calculations.                |
| `PyYAML`    | `>=6.0.3,<7.0.0`  | MIT       | ~150 KB            | For parsing YAML configuration files.     |
| `fastmcp`   | `>=2.12.0,<2.14.0`| MIT       | ~40 KB             | The framework for the MCP server.         |
| `websockets`| `>=13.0,<14.0`    | BSD-3-Clause| ~90 KB             | Used by `fastmcp` for websocket communication. |

**Total Download Weight (Runtime)**: ~400 KB

## 2. Development Dependencies

There are no development-specific dependencies listed in `pyproject.toml`.

## 3. License Matrix

All runtime dependencies use permissive licenses (MIT, Apache-2.0, BSD-3-Clause) that are compatible with the project's GPL-3.0 license.

## 4. Known CVEs (as of November 2025)

A manual check of the National Vulnerability Database (NVD) for the specified versions of the dependencies reveals no critical or high-severity vulnerabilities.

---

---
