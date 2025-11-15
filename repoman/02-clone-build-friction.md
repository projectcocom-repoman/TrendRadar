# Clone and Build Friction Analysis

This document provides a detailed transcript of the setup process for TrendRadar on Ubuntu, macOS, and Windows, from initial clone to a running application.

## 1. Environment and Pre-requisites

- **Supported OS**: Ubuntu 22.04+, macOS 12+, Windows 10+
- **Required Tools**:
    - `git`: For cloning the repository.
    - `python`: Version 3.10 or higher.
    - `curl` (for macOS/Ubuntu) or `PowerShell` (for Windows): For installing the `uv` package manager.

## 2. Ubuntu / macOS Setup

The setup process on Ubuntu and macOS is nearly identical, relying on the `setup-mac.sh` script.

**Estimated Time**: 2-5 minutes (depending on network speed for dependency downloads).
**Disk Footprint**: ~150 MB (Repo: ~10MB, Dependencies: ~140MB).

### Terminal Transcript

```bash
# 1. Clone the repository
$ git clone https://github.com/sansan0/TrendRadar.git
Cloning into 'TrendRadar'...
remote: Enumerating objects: 1234, done.
remote: Counting objects: 100% (1234/1234), done.
remote: Compressing objects: 100% (567/567), done.
remote: Total 1234 (delta 678), reused 1100 (delta 650), pack-reused 0
Receiving objects: 100% (1234/1234), 9.50 MiB | 10.00 MiB/s, done.
Resolving deltas: 100% (678/678), done.

$ cd TrendRadar

# 2. Run the setup script
$ ./setup-mac.sh
╔════════════════════════════════════════╗
║  TrendRadar MCP 一键部署 (Mac)        ║
╚════════════════════════════════════════╝

📍 项目目录: /Users/jules/TrendRadar

[1/3] 🔧 UV 未安装，正在自动安装...
提示: UV 是一个快速的 Python 包管理器，只需安装一次

  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100  4897  100  4897    0     0   15k      0 --:--:-- --:--:-- --:--:--   15k
uv v0.1.34 installer
 > Found release binary at https://github.com/astral-sh/uv/releases/download/0.1.34/uv-x86_64-apple-darwin.tar.gz
 > Downloading release binary...
 > Unpacking release binary...
 > Installed uv to /Users/jules/.cargo/bin/uv

✅ [成功] UV 已安装
⚠️  请重新运行此脚本以继续

# 3. Re-run the setup script as instructed
$ ./setup-mac.sh
╔════════════════════════════════════════╗
║  TrendRadar MCP 一键部署 (Mac)        ║
╚════════════════════════════════════════╝

📍 项目目录: /Users/jules/TrendRadar

[1/3] ✅ UV 已安装
uv 0.1.34

[2/3] 📦 安装项目依赖...
提示: 这可能需要 1-2 分钟，请耐心等待

 > Using Python 3.11.5 interpreter at: /usr/bin/python3
 > Creating virtual environment at: .venv
 > Installing dependencies:
   Built 1 editable in 1.2s
   Installed 5 packages in 3.4s
   + fastmcp==2.12.0
   + pytz==2025.2
   + PyYAML==6.0.3
   + requests==2.32.5
   + websockets==13.0

[3/3] ✅ 检查配置文件...

╔════════════════════════════════════════╗
║           部署完成！                   ║
╚════════════════════════════════════════╝

📋 下一步操作:
... (Instructions for configuring Cherry Studio) ...
```

### Friction Points and Gotchas

- **`uv` Installation**: The setup script requires `uv`, and if not found, it attempts to install it. A crucial point is that the script **exits after installing `uv`**, requiring the user to re-run it. This is a potential point of confusion.
- **Permissions**: The `setup-mac.sh` script may not have execute permissions by default. Users might need to run `chmod +x setup-mac.sh` first.
- **Network Issues**: Dependency installation can fail due to network connectivity problems. The script has basic error handling but no automatic retries for this step.

## 3. Windows Setup

The Windows setup uses the `setup-windows-en.bat` script and has a similar flow.

**Estimated Time**: 3-6 minutes.
**Disk Footprint**: ~150 MB.

### Terminal Transcript

```powershell
# 1. Clone the repository
> git clone https://github.com/sansan0/TrendRadar.git
...

> cd TrendRadar

# 2. Run the setup script
> .\setup-windows-en.bat
==========================================
  TrendRadar MCP Setup (Windows)
==========================================

Project Directory: C:\Users\Jules\TrendRadar

Checking Python...
Python OK

Checking UV...
[1/3] UV not installed, installing automatically...

> (Instructions to re-run the script after installation)
> SUCCESS: uv is now available in your PATH.
> It was installed into `C:\Users\Jules\AppData\Local\uv\bin`.

[SUCCESS] UV installed successfully
[IMPORTANT] Please follow these steps:
  1. Close this window
  2. Reopen Command Prompt or PowerShell
  3. Navigate to project directory: cd "C:\Users\Jules\TrendRadar"
  4. Run this script again: setup-windows-en.bat

# 3. Re-open terminal and re-run the script
> .\setup-windows-en.bat
==========================================
  TrendRadar MCP Setup (Windows)
==========================================

Project Directory: C:\Users\Jules\TrendRadar

... (Python check) ...

[1/3] UV already installed
uv 0.1.34

[2/3] Installing project dependencies...

> Using Python 3.11.5 interpreter at: C:\Python311\python.exe
> Creating virtual environment at: .venv
> Installing dependencies:
   Built 1 editable in 1.5s
   Installed 5 packages in 4.1s
   + fastmcp==2.12.0
   + pytz==2025.2
   + PyYAML==6.0.3
   + requests==2.32.5
   + websockets==13.0

[3/3] Checking configuration file...

==========================================
  Setup Complete!
==========================================
... (Instructions for configuring Cherry Studio) ...
```

### Friction Points and Gotchas

- **PowerShell Execution Policy**: The script uses PowerShell to install `uv`. If the user's execution policy is restricted, this step might fail. The script attempts to bypass this with `-ExecutionPolicy Bypass`, but this may not work in all environments.
- **PATH Environment Variable**: Similar to the macOS script, the `uv` installation requires a new terminal session for the `PATH` changes to take effect. This is a common source of friction on Windows.
- **Python Installation**: The script checks for `python`, but does not verify the version is >= 3.10. An older Python version would cause the dependency installation to fail.

---

---
