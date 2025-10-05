### 📦 Release Notes – Discord Suggestion Bot (v1.0.0)

**Release Date:** October 2025
**Author:** RunningPico
**Script Type:** Google Apps Script (Discord Webhook Integration)

---

#### 🚀 Overview

This release introduces the **Discord Suggestion Bot**, a lightweight Google Apps Script designed to automatically post a suggestion prompt to a Discord channel using a webhook. The post includes a **clickable Google Form link**, allowing community members to easily share feedback, ideas, and suggestions.

---

#### 🧩 Key Features

* **Discord Webhook Integration:** Posts messages directly to a configured Discord channel.
* **Google Form Link:** Automatically embeds a clickable link for easy access to your suggestion form.
* **Custom Bot Identity:** Option to configure a custom bot name and avatar.
* **Rich Embed Message:** Includes a clean embed with title, description, and color styling.
* **Retry Logic:** Handles rate limits and temporary errors with exponential backoff and jitter.
* **Time-Based Trigger Support:** Optionally schedule daily or weekly posts using built-in trigger helpers.
* **Manual or Automated Execution:** Can be run manually from the Apps Script editor or triggered automatically.

---

#### ⚙️ Configuration Options

| Setting               | Description                                                                  |
| --------------------- | ---------------------------------------------------------------------------- |
| `DISCORD_WEBHOOK_URL` | The Discord webhook URL for your channel. *(Required)*                       |
| `FORM_URL`            | The Google Form link to collect suggestions. *(Required)*                    |
| `BOT_USERNAME`        | The display name for your bot (default: 💡 Suggestion Bot).                  |
| `BOT_AVATAR_URL`      | URL for the bot’s profile image.                                             |
| `MESSAGE_TITLE`       | The heading text of your Discord message.                                    |
| `MESSAGE_BODY`        | The description or body text for your prompt.                                |
| `MENTION`             | Optional mention for roles or everyone (e.g., `@everyone` or `<@&ROLE_ID>`). |
| `MAX_RETRIES`         | Maximum number of retry attempts for failed webhook posts.                   |
| `INITIAL_BACKOFF_MS`  | Initial backoff delay for retries (defaults to 800ms).                       |

---

#### 🧠 How It Works

1. When executed, the script builds a formatted Discord message with your configured title, text, and Google Form link.
2. It sends the message via Discord’s webhook API using `UrlFetchApp`.
3. If rate-limited or encountering an error, the script automatically retries with exponential backoff.
4. Optional: use `scheduleDailyPost_(hour, minute)` to automatically post daily reminders.

---

#### 💡 Example Output

> 💡 **We want your suggestions!**
> Got an idea for streams, events, or community features? Drop it here:
> [[Submit your suggestion here](https://docs.google.com/forms/d/yourFormID/viewform)](https://docs.google.com/forms/d/yourFormID/viewform)

*(Includes an embed titled “Suggestion Form” with a clickable link.)*

---

#### 🧩 Setup Steps

1. Create a new Google Apps Script project.
2. Paste the full script into your `Code.gs` file.
3. Replace `DISCORD_WEBHOOK_URL` and `FORM_URL` with your own values.
4. Save and run `postSuggestionPromptToDiscord()` once to authorize.
5. (Optional) Run `scheduleDailyPost_(10, 0)` to post daily at 10:00 AM.

---

#### 🧾 Changelog

**v1.0.0 – Initial Release**

* Added webhook posting to Discord.
* Added Google Form link embedding.
* Added custom bot avatar and username options.
* Added retry logic for 429 / 5xx errors.
* Added optional scheduling via `scheduleDailyPost_()`.
* Added structured configuration and error validation.