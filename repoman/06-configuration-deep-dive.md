# Configuration Deep-Dive

This document provides a comprehensive guide to every configuration option in TrendRadar, covering `config/config.yaml`, `config/frequency_words.txt`, and relevant environment variables.

## 1. `config.yaml` Schema

This is the main configuration file for the application.

### `app` Section

| Key                 | Type    | Default Value                                                | Description                                                              |
| ------------------- | ------- | ------------------------------------------------------------ | ------------------------------------------------------------------------ |
| `version_check_url` | String  | `https://raw.githubusercontent.com/.../version`              | The URL to check for new application versions.                           |
| `show_version_update` | Boolean | `true`                                                       | If `true`, displays a notification when a new version is available.      |

### `crawler` Section

| Key                | Type    | Default Value             | Description                                                              |
| ------------------ | ------- | ------------------------- | ------------------------------------------------------------------------ |
| `request_interval` | Integer | `1000`                    | The delay in milliseconds between requests to news sources.              |
| `enable_crawler`   | Boolean | `true`                    | A master switch to enable or disable the data crawling functionality.    |
| `use_proxy`        | Boolean | `false`                   | If `true`, uses the `default_proxy` for all outbound requests.             |
| `default_proxy`    | String  | `http://127.0.0.1:10086`  | The URL of the proxy server to use when `use_proxy` is `true`.           |

### `report` Section

| Key              | Type    | Default Value | Description                                                              |
| ---------------- | ------- | ------------- | ------------------------------------------------------------------------ |
| `mode`           | String  | `daily`       | The reporting mode. Valid options are `daily`, `incremental`, or `current`. |
| `rank_threshold` | Integer | `5`           | The rank at or below which a news item is considered "hot" and highlighted. |

### `notification` Section

| Key                     | Type    | Default Value     | Description                                                              |
| ----------------------- | ------- | ----------------- | ------------------------------------------------------------------------ |
| `enable_notification`   | Boolean | `true`            | A master switch to enable or disable all notifications.                  |
| `message_batch_size`    | Integer | `4000`            | The maximum size in bytes for a single notification message batch.       |
| `dingtalk_batch_size`   | Integer | `20000`           | The maximum size in bytes for a DingTalk notification.                   |
| `feishu_batch_size`     | Integer | `29000`           | The maximum size in bytes for a Feishu notification.                     |
| `batch_send_interval`   | Integer | `3`               | The delay in seconds between sending message batches.                    |
| `feishu_message_separator`| String  | `━━━━━━━━━━━━━━━━━━━` | The separator used between sections in Feishu messages.                  |
| `push_window.enabled`   | Boolean | `false`           | If `true`, notifications will only be sent within the specified time range. |
| `push_window.time_range.start` | String | `20:00` | The start of the notification window (HH:MM format).                     |
| `push_window.time_range.end` | String | `22:00` | The end of the notification window (HH:MM format).                       |
| `push_window.once_per_day` | Boolean | `true` | If `true`, only one notification is sent per day within the window.      |
| `push_window.push_record_retention_days` | Integer | `7` | The number of days to retain push notification records.                  |

### `weight` Section

| Key                | Type  | Default Value | Description                                                              |
| ------------------ | ----- | ------------- | ------------------------------------------------------------------------ |
| `rank_weight`      | Float | `0.6`         | The weight given to a news item's rank in the total score (60%).         |
| `frequency_weight` | Float | `0.3`         | The weight given to a news item's frequency in the total score (30%).    |
| `hotness_weight`   | Float | `0.1`         | The weight given to a news item's "hotness" in the total score (10%).    |

### `platforms` Section

This is a list of news sources to crawl. Each entry is an object with an `id` and an optional `name`.

**Example**:
```yaml
platforms:
  - id: "weibo"
    name: "Weibo"
  - id: "zhihu"
```

## 2. `frequency_words.txt`

This file defines the keywords, required words, and filter words for news analysis.

- **Normal Words**: Any word on a line is treated as a normal keyword. A title matches if it contains at least one normal word.
- **Required Words**: A word prefixed with `+` is a required word. A title must contain all required words in a group.
- **Filter Words**: A word prefixed with `!` is a filter word. A title is ignored if it contains any filter word.
- **Word Groups**: Groups of words are separated by a blank line. A title only needs to match one group to be included.

**Example**:
```
# Group 1: Matches "Apple event" or "iPhone event"
Apple
iPhone
+event

# Group 2: Matches "Tesla news", but not if it's about stock prices
Tesla
!stock
```

## 3. Environment Variables and Secrets

For security, especially in CI/CD environments like GitHub Actions, it is recommended to configure notification webhooks and secrets using environment variables instead of `config.yaml`.

| Environment Variable      | `config.yaml` Path                            | Description                                |
| ------------------------- | --------------------------------------------- | ------------------------------------------ |
| `FEISHU_WEBHOOK_URL`      | `notification.webhooks.feishu_url`            | The Feishu webhook URL.                    |
| `DINGTALK_WEBHOOK_URL`    | `notification.webhooks.dingtalk_url`          | The DingTalk webhook URL.                  |
| `WEWORK_WEBHOOK_URL`      | `notification.webhooks.wework_url`            | The Wework webhook URL.                    |
| `TELEGRAM_BOT_TOKEN`      | `notification.webhooks.telegram_bot_token`    | The Telegram bot token.                    |
| `TELEGRAM_CHAT_ID`        | `notification.webhooks.telegram_chat_id`      | The Telegram chat ID.                      |
| `EMAIL_FROM`              | `notification.webhooks.email_from`            | The sender's email address.                |
| `EMAIL_PASSWORD`          | `notification.webhooks.email_password`        | The sender's email password or app token.  |
| `EMAIL_TO`                | `notification.webhooks.email_to`              | The recipient's email address.             |
| `NTFY_TOPIC`              | `notification.webhooks.ntfy_topic`            | The ntfy topic to publish to.              |

---

---
