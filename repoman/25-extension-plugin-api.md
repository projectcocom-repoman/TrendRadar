# 25-extension-plugin-api.md

## Extension API: Model Context Protocol (MCP) Server

TrendRadar does not have a traditional plugin system. Instead, it exposes its core data and analysis capabilities through a powerful, standards-based **Model Context Protocol (MCP) server**. This server allows external AI clients and applications to interact with the news data programmatically using natural language queries, effectively acting as an extensible API.

The MCP server is implemented in `mcp_server/server.py` using the `FastMCP` library. It can be run in two modes:
-   **STDIO:** For local communication with desktop clients like Cherry Studio or Cursor.
-   **HTTP:** For network-based access, allowing remote clients to connect.

### Available Tools

The server exposes 13 distinct tools, grouped into four categories. These tools are the public API of the TrendRadar system.

---

### 1. Basic Data Query Tools

These tools provide fundamental access to the collected news data.

| Tool Name | Description | Parameters |
| :--- | :--- | :--- |
| `get_latest_news` | Fetches the most recent batch of crawled news. | `platforms: Optional[List[str]]`, `limit: int = 50`, `include_url: bool = False` |
| `get_news_by_date` | Retrieves news for a specific date using natural language ("yesterday") or standard formats ("2025-11-15"). | `date_query: Optional[str]`, `platforms: Optional[List[str]]`, `limit: int = 50`, `include_url: bool = False` |
| `get_trending_topics`| Gets statistics on the frequency of user-defined keywords from `frequency_words.txt`. | `top_n: int = 10`, `mode: str = 'current'` (`daily` or `current`) |

---

### 2. Intelligent Search Tools

These tools offer more advanced search and retrieval functionalities.

| Tool Name | Description | Parameters |
| :--- | :--- | :--- |
| `search_news` | A unified search interface supporting keyword, fuzzy, and entity-based searches across a specified date range. | `query: str`, `search_mode: str`, `date_range: Optional[Dict]`, `platforms: Optional[List[str]]`, `limit: int`, `sort_by: str`, `threshold: float`, `include_url: bool` |
| `search_related_news_history` | Finds news articles in the historical database that are related to a given reference text or title. | `reference_text: str`, `time_preset: str` (`yesterday`, `last_week`, etc.), `threshold: float`, `limit: int`, `include_url: bool` |

---

### 3. Advanced Data Analysis Tools

This suite of tools performs complex analysis on the dataset, providing insights beyond simple data retrieval.

| Tool Name | Description | Parameters |
| :--- | :--- | :--- |
| `analyze_topic_trend` | A unified tool to analyze a topic's trend, lifecycle, viral potential, or future trajectory. | `topic: str`, `analysis_type: str` (`trend`, `lifecycle`, etc.), `date_range: Optional[Dict]`, `granularity: str`, and other type-specific parameters. |
| `analyze_data_insights` | Provides insights like platform-to-platform comparisons, platform activity levels, and keyword co-occurrence. | `insight_type: str` (`platform_compare`, etc.), `topic: Optional[str]`, `date_range: Optional[Dict]`, and other type-specific parameters. |
| `analyze_sentiment` | Analyzes the sentiment (positive, negative, neutral) of news related to a specific topic or platform. | `topic: Optional[str]`, `platforms: Optional[List[str]]`, `date_range: Optional[Dict]`, `limit: int`, `sort_by_weight: bool`, `include_url: bool` |
| `find_similar_news` | Finds news articles that are semantically similar to a given reference title. | `reference_title: str`, `threshold: float`, `limit: int`, `include_url: bool` |
| `generate_summary_report` | Automatically generates a daily or weekly summary report of hot topics. | `report_type: str`, `date_range: Optional[Dict]` |

---

### 4. System and Configuration Management Tools

These tools are for inspecting the system's state and managing its operation.

| Tool Name | Description | Parameters |
| :--- | :--- | :--- |
| `get_current_config`| Retrieves the current system configuration from `config.yaml`. | `section: str = "all"` (`crawler`, `push`, `keywords`, etc.) |
| `get_system_status` | Provides a health check of the system, including version, data statistics, and cache status. | None |
| `trigger_crawl` | Manually triggers a news crawl for specified platforms. | `platforms: Optional[List[str]]`, `save_to_local: bool = False`, `include_url: bool = False` |

### Sample "Hello World" Extension

There is no code-based plugin system. An extension is any external client that can communicate via the MCP protocol.

Here is a conceptual example of how a third-party Python script could use the `trigger_crawl` tool via an HTTP request if the MCP server is running in HTTP mode.

```python
import requests
import json

# MCP server endpoint
MCP_URL = "http://localhost:3333/mcp"

# The request payload for the 'trigger_crawl' tool
payload = {
    "method": "tool/run",
    "params": {
        "toolName": "trigger_crawl",
        "args": {
            "platforms": ["zhihu", "weibo"],
            "save_to_local": True
        }
    }
}

try:
    response = requests.post(MCP_URL, json=payload, stream=True)
    response.raise_for_status()

    print("Successfully triggered crawl. Server response:")
    for line in response.iter_lines():
        if line:
            # Decode and parse the JSONL stream from the server
            data = json.loads(line.decode('utf-8'))
            print(json.dumps(data, indent=2, ensure_ascii=False))

except requests.exceptions.RequestException as e:
    print(f"An error occurred: {e}")

```

This example demonstrates how the MCP server provides a clear, structured, and powerful API for extending and integrating TrendRadar's functionality into other systems.

---
.

---
