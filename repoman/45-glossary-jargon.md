# 45-glossary-jargon.md

This document provides a glossary of terms, acronyms, and project-specific jargon used within the TrendRadar repository and its documentation.

---

### A

-   **Actions (GitHub Actions)**
    -   The CI/CD service provided by GitHub, used by TrendRadar to automate the news crawling and notification process on a schedule.

### C

-   **`config.yaml`**
    -   The central configuration file for the project, located in the `config/` directory. It controls nearly all aspects of the application's behavior, from data sources to notification webhooks.

-   **Crawler**
    -   Refers to the core data fetching logic in `main.py` that queries the `newsnow` API to get the latest hot topics from various platforms.

### D

-   **Daily Mode**
    -   One of the three report modes (`report.mode: daily`). It compiles a summary of all news that matched the user's keywords throughout the entire day.

-   **Docker**
    -   A containerization platform. TrendRadar provides a `Dockerfile` and `docker-compose.yml` to allow users to run the application in a self-hosted, containerized environment.

### F

-   **FastMCP**
    -   A Python library used to create the Model Context Protocol (MCP) server in `mcp_server/server.py`.

-   **Feishu**
    -   A popular collaboration and communication platform, and one of the supported notification channels for TrendRadar.

-   **`frequency_words.txt`**
    -   A configuration file in the `config/` directory where users list the keywords they want to monitor. It supports plain keywords, must-include keywords (`+`), and exclusion keywords (`!`).

### G

-   **GitHub Pages**
    -   A static site hosting service from GitHub. TrendRadar uses it to generate a public, web-accessible HTML report of the latest news.

### I

-   **Incremental Mode**
    -   One of the three report modes (`report.mode: incremental`). In this mode, notifications are only sent when a *new* news item matching the keywords appears, preventing repeated alerts for the same ongoing topic.

### M

-   **`main.py`**
    -   The primary executable script of the project. It contains the logic for crawling, data processing, ranking, and sending notifications.

-   **MCP (Model Context Protocol)**
    -   A standardized protocol that allows AI models (like those from OpenAI or Anthropic) to interact with external tools and data sources. TrendRadar implements an MCP server to expose its data and analysis functions as "tools" for an AI to use.

-   **MCP Server**
    -   The component of TrendRadar, located in `mcp_server/`, that implements the MCP protocol. It allows users to "chat" with their news data using natural language via a compatible AI client.

### N

-   **`newsnow`**
    -   The upstream, third-party open-source project that provides the API from which TrendRadar sources all its news data.

-   **ntfy**
    -   A free, open-source, publish-subscribe notification service. It is one of the supported notification channels.

### O

-   **`output/`**
    -   The directory where TrendRadar persists its data. It stores daily news archives in JSON format and the latest HTML report.

### P

-   **Platforms**
    -   Refers to the different news and social media sources monitored by TrendRadar (e.g., `zhihu`, `weibo`, `douyin`).

### S

-   **Secrets (GitHub Secrets)**
    -   An encrypted storage feature in GitHub repositories. It is the recommended way to store sensitive information like webhook URLs and API tokens for the GitHub Actions workflow.

### U

-   **`uv`**
    -   An extremely fast Python package installer and resolver from Astral, used in all setup scripts to manage project dependencies.

### W

-   **Webhook**
    -   A URL that acts as a simple, one-way API for receiving messages. TrendRadar uses webhooks to send notifications to platforms like Feishu, DingTalk, and Enterprise WeChat.

-   **Weight (Algorithm)**
    -   Refers to the personalized ranking algorithm in `main.py`. It calculates a "weight" or score for each news item based on its rank, frequency of appearance, and other metrics, as configured in `config.yaml`.

---
.

---
