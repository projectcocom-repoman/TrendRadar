# 48-openapi-grpc-graphql-md.md

The TrendRadar project does not expose a traditional REST (OpenAPI), gRPC, or GraphQL API. Instead, its primary machine-to-machine interface is the **Model Context Protocol (MCP) server**, which allows AI models and other clients to interact with the system's data and functions as a set of callable "tools".

This document serves as a reference for the schema of these tools, defining their function signatures, parameters, and return types. All tools return a stringified JSON object.

---

### MCP Tool Schema

```typescript
// All tools are exposed via the MCP server and are asynchronous.
// The return type for all tools is `Promise<string>`, which is a JSON string.

interface MCP_API {
  // === Basic Data Query Tools ===

  /**
   * Fetches the latest batch of crawled news.
   */
  get_latest_news(params: {
    platforms?: string[]; // Optional: List of platform IDs, e.g., ["zhihu", "weibo"]
    limit?: number;       // Optional: Number of items to return. Default: 50, Max: 1000.
    include_url?: boolean;// Optional: Whether to include the source URL. Default: false.
  }): Promise<string>; // Returns JSON string of news list.

  /**
   * Retrieves news for a specific date.
   */
  get_news_by_date(params: {
    date_query?: string;  // Optional: Natural language ("today", "yesterday") or "YYYY-MM-DD". Default: "today".
    platforms?: string[]; // Optional: List of platform IDs.
    limit?: number;       // Optional: Number of items to return. Default: 50, Max: 1000.
    include_url?: boolean;// Optional: Whether to include the source URL. Default: false.
  }): Promise<string>; // Returns JSON string of news list.

  /**
   * Gets frequency statistics for user-defined keywords.
   */
  get_trending_topics(params: {
    top_n?: number;       // Optional: Number of top topics to return. Default: 10.
    mode?: 'daily' | 'current'; // Optional: 'daily' for full day, 'current' for latest batch. Default: 'current'.
  }): Promise<string>; // Returns JSON string of topic statistics.


  // === Intelligent Search Tools ===

  /**
   * Unified search for news with keyword, fuzzy, and entity modes.
   */
  search_news(params: {
    query: string;        // Required: The search query.
    search_mode?: 'keyword' | 'fuzzy' | 'entity'; // Optional: Default: 'keyword'.
    date_range?: { start: string; end: string }; // Optional: Date range in "YYYY-MM-DD". Default: today.
    platforms?: string[]; // Optional: List of platform IDs.
    limit?: number;       // Optional: Default: 50, Max: 1000.
    sort_by?: 'relevance' | 'weight' | 'date'; // Optional: Default: 'relevance'.
    threshold?: number;   // Optional: Similarity threshold (0.0-1.0) for fuzzy mode. Default: 0.6.
    include_url?: boolean;// Optional: Default: false.
  }): Promise<string>; // Returns JSON string of search results.

  /**
   * Finds historical news related to a reference text.
   */
  search_related_news_history(params: {
    reference_text: string; // Required: The title or text to find related news for.
    time_preset?: 'yesterday' | 'last_week' | 'last_month'; // Optional: Default: 'yesterday'.
    threshold?: number;   // Optional: Relevance threshold (0.0-1.0). Default: 0.4.
    limit?: number;       // Optional: Default: 50, Max: 100.
    include_url?: boolean;// Optional: Default: false.
  }): Promise<string>; // Returns JSON string of related news.


  // === Advanced Data Analysis Tools ===

  /**
   * Unified tool for various topic trend analyses.
   */
  analyze_topic_trend(params: {
    topic: string;        // Required: The topic keyword.
    analysis_type?: 'trend' | 'lifecycle' | 'viral' | 'predict'; // Optional: Default: 'trend'.
    date_range?: { start: string; end: string }; // Optional: Default: last 7 days.
    // ... other parameters specific to analysis_type
  }): Promise<string>; // Returns JSON string of analysis results.

  /**
   * Provides high-level data insights like platform comparisons.
   */
  analyze_data_insights(params: {
    insight_type?: 'platform_compare' | 'platform_activity' | 'keyword_cooccur'; // Optional: Default: 'platform_compare'.
    topic?: string;       // Optional: Required for 'platform_compare'.
    date_range?: { start: string; end: string }; // Optional.
    // ... other parameters specific to insight_type
  }): Promise<string>; // Returns JSON string of insight results.

  /**
   * Analyzes sentiment for a given topic or platform.
   */
  analyze_sentiment(params: {
    topic?: string;
    platforms?: string[];
    date_range?: { start: string; end: string };
    limit?: number; // Default: 50, Max: 100
    sort_by_weight?: boolean; // Default: true
    include_url?: boolean;
  }): Promise<string>; // Returns JSON string of sentiment analysis.

  /**
   * Finds news semantically similar to a reference title.
   */
  find_similar_news(params: {
    reference_title: string;
    threshold?: number; // Default: 0.6
    limit?: number; // Default: 50, Max: 100
    include_url?: boolean;
  }): Promise<string>; // Returns JSON string of similar news.

  /**
   * Generates a daily or weekly summary report.
   */
  generate_summary_report(params: {
    report_type?: 'daily' | 'weekly'; // Default: 'daily'
    date_range?: { start: string; end: string };
  }): Promise<string>; // Returns JSON string containing a markdown report.


  // === System and Configuration Management Tools ===

  /**
   * Retrieves the current system configuration.
   */
  get_current_config(params: {
    section?: 'all' | 'crawler' | 'push' | 'keywords' | 'weights'; // Optional: Default: 'all'.
  }): Promise<string>; // Returns JSON string of the configuration.

  /**
   * Provides a system health check.
   */
  get_system_status(): Promise<string>; // Returns JSON string of system status.

  /**
   * Manually triggers a news crawl.
   */
  trigger_crawl(params: {
    platforms?: string[];
    save_to_local?: boolean; // Optional: Default: false.
    include_url?: boolean;
  }): Promise<string>; // Returns JSON string of the crawl status and results.
}
```

### Example Request/Response

This is a conceptual example of how a client would call the `search_news` tool.

**Client Request (sent to MCP server):**

```json
{
  "method": "tool/run",
  "params": {
    "toolName": "search_news",
    "args": {
      "query": "Tesla",
      "date_range": {
        "start": "2025-11-14",
        "end": "2025-11-15"
      },
      "limit": 2
    }
  }
}
```

**MCP Server Response (streamed back to client as JSONL):**

```json
{"type": "tool/run/result", "result": "[{\"title\": \"Tesla's new model faces production delays\", \"platform\": \"wallstreetcn-hot\", \"rank\": 5, \"timestamp\": \"2025-11-15T10:30:00Z\", \"weight\": 85.5}, {\"title\": \"Analysts divided on Tesla stock future\", \"platform\": \"weibo\", \"rank\": 12, \"timestamp\": \"2025-11-14T18:00:00Z\", \"weight\": 72.0}]"}
```

---
.

---
