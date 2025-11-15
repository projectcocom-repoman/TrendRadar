# 23-roadmap-governance.md

## Project Roadmap

As of the latest review, the TrendRadar project does not have a publicly declared, formal roadmap document or project board (e.g., via GitHub Projects). The future trajectory of the project appears to be guided by the following factors:

1.  **User-Driven Feature Requests:** Development is highly responsive to user feedback and bug reports submitted through GitHub Issues. Many recent features, such as new notification channels (ntfy, email) and fixes for message size limits (Feishu, DingTalk), were direct results of community input.

2.  **Maintainer's Vision:** The primary maintainer (`sansan0`) drives the project's direction. Major updates, like the introduction of the AI analysis server (v3.0.0), reflect the maintainer's interest in expanding the project's capabilities into new areas like natural language data interaction.

3.  **Opportunistic Integration:** The project incorporates useful external tools and services, such as the `newsnow` project for data aggregation and the Model Context Protocol (MCP) for AI integration. Future developments may involve integrating other open-source tools that align with the project's goals.

While there is no formal timeline, recurring themes in user requests and recent development suggest potential future directions could include:
-   **Additional Data Sources:** Integrating more news and social media platforms.
-   **Enhanced AI Analysis:** Expanding the capabilities of the MCP server with more sophisticated analytical tools.
-   **Improved Customization:** More granular control over the ranking algorithm and report generation.
-   **User Interface:** A potential web-based UI for configuration instead of editing YAML files directly.

## Governance Model

TrendRadar follows a classic **Benevolent Dictator for Life (BDFL)** governance model, with `sansan0` as the sole maintainer and final decision-maker.

-   **Decision Making:** All code contributions (pull requests) and major architectural decisions are subject to the approval of the maintainer.
-   **Contributions:** The project is open to contributions from the community, primarily in the form of bug reports, feature suggestions via GitHub Issues, and financial support. Direct code contributions via pull requests are less common but are welcomed.
-   **Community Engagement:** The maintainer actively engages with the community through GitHub Issues and a personal public blog/newsletter, where project updates and related articles are posted.
-   **No Formal RFC Process:** There is no formal Request for Comments (RFC) or voting process for new features. Ideas are typically discussed informally within GitHub issue threads.

This centralized model allows for rapid development and a consistent vision but is heavily reliant on the availability and direction of the single maintainer.

---
.

---
