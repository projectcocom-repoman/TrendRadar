# 40-scripts-utilities.md

This report details the purpose, invocation, and source code of the utility scripts included in the TrendRadar repository. These scripts automate the setup, dependency management, and execution of the application's components, particularly the MCP server.

---

### 1. `setup-mac.sh`

-   **Purpose:** Automates the setup and dependency installation process for macOS and Linux users.
-   **Core Functions:**
    1.  Checks if `uv`, the Python package manager, is installed. If not, it downloads and installs it using the official Astral installer.
    2.  Uses `uv sync` to create a local virtual environment (`.venv`) and install all required Python packages from `pyproject.toml`.
    3.  Checks for the existence of the `config/config.yaml` file.
    4.  Makes the `start-http.sh` script executable.
    5.  Displays the exact command and arguments needed to configure the TrendRadar MCP server in a client like Cherry Studio, using the absolute paths of the detected `uv` executable and the project directory.
-   **Invocation:**
    ```bash
    ./setup-mac.sh
    ```
-   **Full Source:**
    ```bash
    #!/bin/bash

    # 颜色定义
    RED='\033[0;31m'
    GREEN='\033[0;32m'
    YELLOW='\033[1;33m'
    BLUE='\033[0;34m'
    BOLD='\033[1m'
    NC='\033[0m' # No Color

    echo -e "${BOLD}╔════════════════════════════════════════╗${NC}"
    echo -e "${BOLD}║  TrendRadar MCP 一键部署 (Mac)        ║${NC}"
    echo -e "${BOLD}╚════════════════════════════════════════╝${NC}"
    echo ""

    # 获取项目根目录
    PROJECT_ROOT="$(cd "$(dirname "$0")" && pwd)"

    echo -e "📍 项目目录: ${BLUE}${PROJECT_ROOT}${NC}"
    echo ""

    # 检查 UV 是否已安装
    if ! command -v uv &> /dev/null; then
        echo -e "${YELLOW}[1/3] 🔧 UV 未安装，正在自动安装...${NC}"
        echo "提示: UV 是一个快速的 Python 包管理器，只需安装一次"
        echo ""
        curl -LsSf https://astral.sh/uv/install.sh | sh

        echo ""
        echo "正在刷新 PATH 环境变量..."
        echo ""

        # 添加 UV 到 PATH
        export PATH="$HOME/.cargo/bin:$PATH"

        # 验证 UV 是否真正可用
        if ! command -v uv &> /dev/null; then
            echo -e "${RED}❌ [错误] UV 安装失败${NC}"
            # ... (error handling)
            exit 1
        fi

        echo -e "${GREEN}✅ [成功] UV 已安装${NC}"
        echo -e "${YELLOW}⚠️  请重新运行此脚本以继续${NC}"
        exit 0
    else
        echo -e "${GREEN}[1/3] ✅ UV 已安装${NC}"
        uv --version
    fi

    echo ""
    echo "[2/3] 📦 安装项目依赖..."
    echo "提示: 这可能需要 1-2 分钟，请耐心等待"
    echo ""

    # 创建虚拟环境并安装依赖
    uv sync

    if [ $? -ne 0 ]; then
        echo ""
        echo -e "${RED}❌ [错误] 依赖安装失败${NC}"
        echo "请检查网络连接后重试"
        exit 1
    fi

    echo ""
    echo -e "${GREEN}[3/3] ✅ 检查配置文件...${NC}"
    # ... (config check and permission setting)

    # 获取 UV 路径
    UV_PATH=$(which uv)

    echo ""
    echo -e "${BOLD}╔════════════════════════════════════════╗${NC}"
    echo -e "${BOLD}║           部署完成！                   ║${NC}"
    echo -e "${BOLD}╚════════════════════════════════════════╝${NC}"
    echo ""
    echo "📋 下一步操作:"
    # ... (instructions for Cherry Studio)
    echo ""
    ```

---

### 2. `setup-windows.bat` & `setup-windows-en.bat`

-   **Purpose:** Automates the setup process for Windows users. An English version (`-en`) is provided for non-Chinese systems.
-   **Core Functions:**
    1.  Sets the console code page to UTF-8 (`65001`) for proper character display.
    2.  Checks for a valid Python installation.
    3.  Checks if `uv` is installed. If not, it uses PowerShell to download and run the official installer.
    4.  Uses `uv sync` to create the virtual environment and install dependencies.
    5.  Provides the necessary configuration details (command and arguments) for setting up the MCP client.
-   **Invocation:**
    ```batch
    .\setup-windows.bat
    ```
    or
    ```batch
    .\setup-windows-en.bat
    ```
-   **Full Source (`setup-windows.bat`):**
    ```batch
    @echo off
    chcp 65001 >nul
    setlocal enabledelayedexpansion
    echo ╔════════════════════════════════════════╗
    echo ║  TrendRadar MCP 一键部署 (Windows)    ║
    echo ╚════════════════════════════════════════╝
    echo.

    REM 获取当前目录
    set "PROJECT_ROOT=%CD%"
    echo 📍 项目目录: %PROJECT_ROOT%
    echo.

    REM 检查 Python
    python --version >nul 2>&1
    if %errorlevel% neq 0 (
        echo ❌ 未检测到 Python，请先安装 Python 3.10+
        pause
        exit /b 1
    )

    REM 检查 UV
    where uv >nul 2>&1
    if %errorlevel% neq 0 (
        echo [1/3] 🔧 UV 未安装，正在自动安装...
        echo.
        powershell -ExecutionPolicy Bypass -Command "irm https://astral.sh/uv/install.ps1 | iex"
        if %errorlevel% neq 0 (
            echo ❌ UV 安装失败
            pause
            exit /b 1
        )
        echo.
        echo ✅ UV 安装完成
        echo ⚠️  重要: 请按照以下步骤操作:
        echo   1. 关闭此窗口
        echo   2. 重新打开命令提示符（或 PowerShell）
        echo   3. 重新运行此脚本
        pause
        exit /b 0
    ) else (
        echo [1/3] ✅ UV 已安装
        uv --version
    )

    echo.
    echo [2/3] 📦 安装项目依赖...
    echo.

    REM 使用 UV 安装依赖
    uv sync
    if %errorlevel% neq 0 (
        echo ❌ 依赖安装失败
        pause
        exit /b 1
    )

    REM ... (config check and instructions)
    pause
    ```

---

### 3. `start-http.sh`

-   **Purpose:** Starts the TrendRadar MCP server in HTTP mode on macOS/Linux.
-   **Core Functions:**
    1.  Checks that the virtual environment (`.venv`) exists.
    2.  Uses `uv run` to execute the `mcp_server.server` module within the virtual environment.
    3.  Passes the `--transport http`, `--host 0.0.0.0`, and `--port 3333` arguments to run the server on all network interfaces on port 3333.
-   **Invocation:**
    ```bash
    ./start-http.sh
    ```
-   **Full Source:**
    ```bash
    #!/bin/bash

    echo "╔════════════════════════════════════════╗"
    echo "║  TrendRadar MCP Server (HTTP 模式)    ║"
    echo "╚════════════════════════════════════════╝"
    echo ""

    # 检查虚拟环境
    if [ ! -d ".venv" ]; then
        echo "❌ [错误] 虚拟环境未找到"
        echo "请先运行 ./setup-mac.sh 进行部署"
        echo ""
        exit 1
    fi

    echo "[模式] HTTP (适合远程访问)"
    echo "[地址] http://localhost:3333/mcp"
    echo "[提示] 按 Ctrl+C 停止服务"
    echo ""

    uv run python -m mcp_server.server --transport http --host 0.0.0.0 --port 3333
    ```

---

### 4. `start-http.bat`

-   **Purpose:** Starts the TrendRadar MCP server in HTTP mode on Windows.
-   **Core Functions:**
    1.  Checks for the existence of the Python executable within the virtual environment (`.venv\Scripts\python.exe`).
    2.  Uses `uv run` to start the MCP server with the same arguments as the shell script version.
-   **Invocation:**
    ```batch
    .\start-http.bat
    ```
-   **Full Source:**
    ```batch
    @echo off
    chcp 65001 >nul

    echo ╔════════════════════════════════════════╗
    echo ║  TrendRadar MCP Server (HTTP 模式)    ║
    echo ╚════════════════════════════════════════╝
    echo.

    REM 检查虚拟环境
    if not exist ".venv\Scripts\python.exe" (
        echo ❌ [错误] 虚拟环境未找到
        echo 请先运行 setup-windows.bat 或 setup-windows-en.bat 进行部署
        echo.
        pause
        exit /b 1
    )

    echo [模式] HTTP (适合远程访问)
    echo [地址] http://localhost:3333/mcp
    echo [提示] 按 Ctrl+C 停止服务
    echo.

    uv run python -m mcp_server.server --transport http --host 0.0.0.0 --port 3333

    pause
    ```

---
.

---
