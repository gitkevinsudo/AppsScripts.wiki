<h3>📦 Release Notes – Discord Suggestion Bot (v1.0.0)</h3>
<p><strong>Release Date:</strong> October 2025<br>
<strong>Author:</strong> RunningPico<br>
<strong>Script Type:</strong> Google Apps Script (Discord Webhook Integration)</p>
<hr>
<h4>🚀 Overview</h4>
<p>This release introduces the <strong>Discord Suggestion Bot</strong>, a lightweight Google Apps Script designed to automatically post a suggestion prompt to a Discord channel using a webhook. The post includes a <strong>clickable Google Form link</strong>, allowing community members to easily share feedback, ideas, and suggestions.</p>
<hr>
<h4>🧩 Key Features</h4>
<ul>
<li>
<p><strong>Discord Webhook Integration:</strong> Posts messages directly to a configured Discord channel.</p>
</li>
<li>
<p><strong>Google Form Link:</strong> Automatically embeds a clickable link for easy access to your suggestion form.</p>
</li>
<li>
<p><strong>Custom Bot Identity:</strong> Option to configure a custom bot name and avatar.</p>
</li>
<li>
<p><strong>Rich Embed Message:</strong> Includes a clean embed with title, description, and color styling.</p>
</li>
<li>
<p><strong>Retry Logic:</strong> Handles rate limits and temporary errors with exponential backoff and jitter.</p>
</li>
<li>
<p><strong>Time-Based Trigger Support:</strong> Optionally schedule daily or weekly posts using built-in trigger helpers.</p>
</li>
<li>
<p><strong>Manual or Automated Execution:</strong> Can be run manually from the Apps Script editor or triggered automatically.</p>
</li>
</ul>
<hr>
<h4>⚙️ Configuration Options</h4>

Setting | Description
-- | --
DISCORD_WEBHOOK_URL | The Discord webhook URL for your channel. (Required)
FORM_URL | The Google Form link to collect suggestions. (Required)
BOT_USERNAME | The display name for your bot (default: 💡 Suggestion Bot).
BOT_AVATAR_URL | URL for the bot’s profile image.
MESSAGE_TITLE | The heading text of your Discord message.
MESSAGE_BODY | The description or body text for your prompt.
MENTION | Optional mention for roles or everyone (e.g., @everyone or <@&ROLE_ID>).
MAX_RETRIES | Maximum number of retry attempts for failed webhook posts.
INITIAL_BACKOFF_MS | Initial backoff delay for retries (defaults to 800ms).


<hr>
<h4>🧠 How It Works</h4>
<ol>
<li>
<p>When executed, the script builds a formatted Discord message with your configured title, text, and Google Form link.</p>
</li>
<li>
<p>It sends the message via Discord’s webhook API using <code inline="">UrlFetchApp</code>.</p>
</li>
<li>
<p>If rate-limited or encountering an error, the script automatically retries with exponential backoff.</p>
</li>
<li>
<p>Optional: use <code inline="">scheduleDailyPost_(hour, minute)</code> to automatically post daily reminders.</p>
</li>
</ol>
<hr>
<h4>💡 Example Output</h4>
<blockquote>
<p>💡 <strong>We want your suggestions!</strong><br>
Got an idea for streams, events, or community features? Drop it here:<br>
<a href="https://docs.google.com/forms/d/yourFormID/viewform">Submit your suggestion here</a></p>
</blockquote>
<p><em>(Includes an embed titled “Suggestion Form” with a clickable link.)</em></p>
<hr>
<h4>🧩 Setup Steps</h4>
<ol>
<li>
<p>Create a new Google Apps Script project.</p>
</li>
<li>
<p>Paste the full script into your <code inline="">Code.gs</code> file.</p>
</li>
<li>
<p>Replace <code inline="">DISCORD_WEBHOOK_URL</code> and <code inline="">FORM_URL</code> with your own values.</p>
</li>
<li>
<p>Save and run <code inline="">postSuggestionPromptToDiscord()</code> once to authorize.</p>
</li>
<li>
<p>(Optional) Run <code inline="">scheduleDailyPost_(10, 0)</code> to post daily at 10:00 AM.</p>
</li>
</ol>
<hr>
<h4>🧾 Changelog</h4>
<p><strong>v1.0.0 – Initial Release</strong></p>
<ul>
<li>
<p>Added webhook posting to Discord.</p>
</li>
<li>
<p>Added Google Form link embedding.</p>
</li>
<li>
<p>Added custom bot avatar and username options.</p>
</li>
<li>
<p>Added retry logic for 429 / 5xx errors.</p>
</li>
<li>
<p>Added optional scheduling via <code inline="">scheduleDailyPost_()</code>.</p>
</li>
<li>
<p>Added structured configuration and error validation.</p>
</li>
</ul>
<hr>
<p>Would you like me to create a short <strong>README.md</strong> version for GitHub (formatted with headings, code snippets, and setup instructions)? It pairs nicely with your release notes.</p></body></html>Here’s a clean **release note** for your Discord Suggestion Bot Apps Script:

---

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