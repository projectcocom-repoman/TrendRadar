# 22-changelog-release-notes.md

## Release History

This document provides a comprehensive log of all releases for the TrendRadar project. The project follows Semantic Versioning (SemVer) principles, where version numbers are structured as `MAJOR.MINOR.PATCH`.

- **MAJOR** version changes indicate incompatible API changes.
- **MINOR** version changes add functionality in a backward-compatible manner.
- **PATCH** version changes make backward-compatible bug fixes.

### Upgrade Guidance

- **Patch Version (e.g., v2.1.1 to v2.1.2):** Typically involves replacing the `main.py` file.
- **Minor/Major Version (e.g., v1.x to v2.x):** It is strongly recommended to delete the existing fork and re-fork the repository to ensure all configuration changes and new files are correctly applied, preventing potential conflicts.

---

### v3.0.5 (2025-11-12)

- **Fix:** Corrected an SSL/TLS port configuration logic error for email sending.
- **Enhancement:** Optimized default port for major email providers (QQ/163/126) to 465 (SSL).
- **Feature:** Added Docker environment variable support for core configuration items (`enable_crawler`, `report_mode`, `push_window`, etc.) to override `config.yaml` settings. This is particularly useful for NAS users where file modifications might not take effect as expected.

### mcp-v1.0.1 (2025-10-26)

- **MCP Module Fix:** Corrected an error in passing date query parameters.
- **MCP Module Fix:** Standardized the time parameter format across all analysis tools.

### v3.0.4 (2025-10-31)

- **Fix:** Resolved an issue where Feishu notifications failed due to excessive content length by implementing message batching.

### v3.0.3 (2025-10-23)

- **Fix:** Expanded the scope of error message display for ntfy notifications to aid in debugging.

### v3.0.2 (2025-10-21)

- **Fix:** Addressed a character encoding issue with ntfy push notifications.

### v3.0.0 (2025-10-20)

- **Major Feature: AI Analysis Server**
  - Introduced a new AI analysis server based on the Model Context Protocol (MCP).
  - Provides 13 distinct analysis tools covering basic queries, intelligent retrieval, trend analysis, and system management.
  - Enables natural language interaction for querying and analyzing news data.
  - Supports multiple MCP clients, including Claude Desktop, Cherry Studio, Cursor, and Cline.
  - **Analysis Capabilities:** Includes topic trend tracking, cross-platform data comparison, sentiment analysis, summary generation, and historical data retrieval.
  - **Note:** This is an optional, standalone feature that does not affect the existing news crawler and push notification functionalities.

### v2.4.4 (2025-10-15)

- **Fix:** Addressed another character encoding issue in ntfy push notifications.
- **Fix:** Corrected a logic error in the push time window judgment.

### v2.4.3 (2025-10-10)

- **Refactor:** Renamed "silent push mode" to "push time window control" for better clarity.
- **Docs:** Clarified that the push time window is an optional feature compatible with all three report modes.
- **Docs:** Improved comments and documentation for better usability.

### v2.4.2 (2025-10-08)

- **Fix:** Resolved a character encoding issue for ntfy notifications.
- **Fix:** Addressed an issue where a missing configuration file could cause errors.
- **Enhancement:** Optimized the display effect of ntfy push messages.
- **Feature:** Added functionality to export GitHub Pages reports as segmented images.

### v2.4.0 (2025-10-02)

- **Feature: ntfy Push Notifications**
  - Added support for ntfy, a publish-subscribe notification service.
  - Supports both the public `ntfy.sh` service and self-hosted instances.
  - Ideal for privacy-conscious users and provides cross-platform notifications.

### v2.3.2 (2025-09-26)

- **Fix:** Corrected a bug where the email notification configuration check was missed, causing a "no webhook configured" error even with a valid setup. (See issue #88).

### v2.3.1 (2025-09-22)

- **Feature: Email Push Notifications**
  - Added the capability to send news reports to specified email addresses.
  - **Smart SMTP Recognition:** Automatically configures SMTP settings for over 10 popular email providers (Gmail, QQ, Outlook, etc.).
  - **HTML Formatting:** Emails use the same rich HTML format as the GitHub Pages report.
  - **Multi-recipient Support:** Allows sending emails to multiple recipients by comma-separating their addresses.
- **Fix:** Resolved a network connection issue during Docker builds.

### v2.2.0 (2025-09-17)

- **Feature:** Added a "Save as Image" button to the GitHub Pages report, allowing users to easily capture and share the current news summary.

### v2.1.2 (2025-09-13)

- **Fix:** Implemented message batching for DingTalk to work around its message size limit and prevent notification failures.

### v2.1.1 (2025-09-04)

- **Fix:** Addressed a Docker issue preventing the image from running on certain architectures.
- **CI/CD:** Officially published a multi-architecture Docker image to `wantcat/trendradar`.
- **Docs:** Optimized the Docker deployment process documentation.

### v2.1.0 (2025-08-30)

- **Feature: Push Time Window Control**
  - Optimized push logic to allow configurable time windows (e.g., 09:00-18:00), preventing notifications during off-hours.
  - Added an option to send notifications only once within the specified window or every time the script runs within the window.
  - This feature is disabled by default and must be enabled in `config.yaml`.

### v2.0.4 (2025-08-27)

- **Security:** This release contains no code changes but serves as a critical reminder for users to protect their webhook URLs by storing them in GitHub Secrets, not committing them directly to `config.yaml`.

### v2.0.3 (2025-08-06)

- **Enhancement:** Improved the mobile responsiveness and display of the GitHub Pages report.

### v2.0.2 (2025-07-28)

- **Refactor:** General code refactoring and cleanup.
- **CI/CD:** Resolved an issue where the version number could be missed during updates.

### v2.0.1 (2025-07-27)

- **Fix:** Corrected a line ending issue (CRLF) in Docker shell scripts.
- **Fix:** Addressed a logic issue where an empty `frequency_words.txt` file resulted in no news being sent. The new behavior is to send all news, with recommendations to use GitHub Pages or platforms with larger message limits (like WeCom or Telegram) to handle the volume.

### v2.0.0 (2025-07-17)

- **Major Refactor: Centralized Configuration and Dockerization**
  - **Configuration:** All settings were moved from `main.py` to a central `config/config.yaml` file.
  - **Report Modes:** Introduced three distinct report modes:
    - `daily`: A comprehensive summary of all matched news for the day.
    - `current`: A snapshot of the latest news matching the criteria.
    - `incremental`: Only sends notifications for newly appeared hot topics.
  - **Docker:** Provided a complete Docker deployment solution for containerized execution.

### v1.4.1 (2025-07-09)

- **Feature:** Added `FOCUS_NEW_ONLY` mode (the precursor to `incremental` mode) to only push notifications for new topics.
- **Fix:** Corrected a rare layout issue caused by special characters in news titles.

### v1.3.0 (2025-06-23)

- **Fix:** Implemented message splitting for Enterprise WeChat and Telegram to handle their message length restrictions.

### v1.2.1 (2025-06-21)

- **CI/CD:** Required users to update the `.github/workflows/crawler.yml` file in addition to `main.py` for changes to take effect.

### v1.2.0 (2025-06-19)

- **Feature:** Added support for Telegram and DingTalk notification channels, enabling multi-channel push notifications.

### v1.1.0 (2025-06-18)

- **Feature: Weighted Ranking Algorithm**
  - Introduced a weighted algorithm to rank news items, prioritizing those with higher ranks on source platforms and sustained appearance.
- **Docs:** Updated documentation to reflect new features.

### v1.0.0 (2025-06-16)

- **Feature:** Added a new version update notification to the Feishu push message.

### Initial Releases (2025-05-26 to 2025-06-14)

- **2025/06/13-14:** Removed compatibility code and added a "newly added" section to the bottom of Feishu and HTML reports.
- **2025/06/09:** Introduced the "must-include" keyword feature (`+word`) in `frequency_words.txt`.
- **2025/06/02:** Enabled direct link navigation from web and Feishu reports to the source articles and improved display effects.
- **2025/05/26:** Initial public release with basic functionality, including keyword filtering and Feishu notifications. Optimized Feishu message display.

---
.

---
