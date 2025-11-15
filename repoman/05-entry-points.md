# Entry Points

This document traces every public CLI, API, UI, and library entry point for the TrendRadar application.

## 1. Command-Line Interface (CLI)

The primary CLI entry points are the setup and execution scripts.

- **`setup-mac.sh` / `setup-windows.bat` / `setup-windows-en.bat`**
  - **File Path**: Root directory
  - **Purpose**: Initializes the project by installing dependencies and preparing the environment.
  - **Usage**: `./setup-mac.sh` or `setup-windows-en.bat`

- **`main.py`**
  - **File Path**: `main.py`
  - **Purpose**: The main execution script for the core data crawling and notification logic.
  - **Usage**: `python main.py`

- **`mcp_server/server.py`**
  - **File Path**: `mcp_server/server.py`
  - **Purpose**: Starts the AI analysis MCP server.
  - **Usage**: `python mcp_server/server.py [--transport http] [--port 3333]`

## 2. API Endpoints

When the MCP server is run in HTTP mode, it exposes the following API endpoint:

- **Endpoint**: `/mcp`
  - **File Path**: `mcp_server/server.py`
  - **Purpose**: The primary endpoint for all MCP tool calls. It accepts JSON-RPC 2.0 requests.
  - **Request Shape**:
    ```json
    {
      "jsonrpc": "2.0",
      "method": "<tool_name>",
      "params": { "<param_name>": "<param_value>" },
      "id": "<request_id>"
    }
    ```
  - **Response Shape**:
    ```json
    {
      "jsonrpc": "2.0",
      "result": "<tool_output>",
      "id": "<request_id>"
    }
    ```

## 3. Library Entry Points

The core logic of TrendRadar is primarily script-based, but the following classes and functions can be considered library entry points:

- **`NewsAnalyzer`**
  - **File Path**: `main.py`
  - **Purpose**: The main class that orchestrates the entire analysis process.
  - **Methods**:
    - `run()`: The main entry point to start the analysis.

- **`DataFetcher`**
  - **File Path**: `main.py`
  - **Purpose**: Handles the fetching of data from news sources.
  - **Methods**:
    - `fetch_data()`: Fetches data for a single source.
    - `crawl_websites()`: Fetches data for all configured sources.

## 4. User Interface (UI)

The primary user interface is the generated HTML report.

- **`index.html`**
  - **File Path**: Root directory (and generated in `output` directories)
  - **Purpose**: A web-based report that displays the analyzed news data.
  - **Features**:
    - Interactive links to news articles.
    - "Save as Image" functionality.

---

---
