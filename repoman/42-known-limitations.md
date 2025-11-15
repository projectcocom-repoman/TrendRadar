# 42-known-limitations.md

This report outlines the known limitations, scalability ceilings, and areas of potential technical debt within the TrendRadar project. The codebase is notably clean, with no "FIXME" or "TODO" comments found during the analysis. The limitations listed here are primarily architectural or inherent to the current design choices.

### Hard-coded Limits and Configuration Constraints

-   **MCP Tool `limit` Parameters:** Several tools in the `mcp_server` have hard-coded maximum return limits to prevent excessive memory usage and token consumption by the AI client.
    -   `get_latest_news`: Max limit of **1000** items.
    -   `get_news_by_date`: Max limit of **1000** items.
    -   `analyze_sentiment`: Max limit of **100** items.
    -   `find_similar_news`: Max limit of **100** items.
    -   `search_news`: Max limit of **1000** items.
    -   `search_related_news_history`: Max limit of **100** items.
-   **Notification Message Size:** The core `main.py` script contains logic to truncate or batch messages for platforms with known size limits (e.g., Feishu, DingTalk). While this prevents errors, it means that for extremely high-volume news days, the full report may not be delivered in a single, cohesive message.
-   **Static Data Source:** The primary data source, the `newsnow` API, is hard-coded. Adding new, fundamentally different types of data sources (e.g., RSS feeds, direct website scraping) would require significant refactoring of the data ingestion logic in `main.py`.

### Scalability Ceilings

-   **Single-Node, In-Memory Processing:** The entire data processing workflow runs as a single Python script (`main.py`). All data for a given run is fetched, stored, and processed in memory on a single machine (or GitHub Actions runner). This design is simple and effective for its purpose but has natural scaling limits. It would struggle to process hundreds of platforms or millions of news items per hour without significant architectural changes.
-   **File-Based Data Storage:** The project uses a file-based persistence model, storing daily news data in JSON files within the `output/` directory. This is robust for the current scale but is not a scalable database solution. Querying historical data across many days requires iterating through and loading multiple large JSON files, which can become slow and memory-intensive as history grows. The `mcp_server`'s performance for historical analysis is directly tied to the efficiency of this file I/O.
-   **GitHub Actions as a Cron Job:** While ingenious for a free, zero-maintenance setup, using GitHub Actions as the scheduler has inherent limitations. The execution frequency is limited (e.g., minimum 5-minute intervals for scheduled workflows), and performance can be inconsistent based on the availability of GitHub's runners. It is not suitable for high-frequency, low-latency monitoring required by professional trading or real-time intelligence operations.
-   **Reliance on Upstream API:** The entire system's functionality is critically dependent on the availability and performance of the `newsnow` API. Any downtime, rate limiting, or breaking changes from this single upstream dependency will disable the core functionality of TrendRadar.

### Technical Debt and Refactoring Hotspots

-   **Monolithic `main.py`:** The primary application logic is contained within a single, large Python script (`main.py`). While well-structured internally, its monolithic nature makes it difficult to test individual components in isolation. Refactoring the data fetching, processing, ranking, and notification logic into separate, reusable modules or classes would improve maintainability and testability.
-   **Lack of Automated Testing:** The project has **0% test coverage**. There are no unit, integration, or end-to-end tests. This means that every change, no matter how small, carries a risk of introducing regressions that can only be caught through manual testing. The absence of a test suite is the most significant item of technical debt.
-   **Configuration Management in MCP Server:** The `mcp_server` tools directly read from the `config/config.yaml` file. While this works, a more robust solution would involve a dedicated configuration management object that is dependency-injected into the tool classes. This would decouple the tools from the file system and make them easier to test with mock configurations.

---
.

---
