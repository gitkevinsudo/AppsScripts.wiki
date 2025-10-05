<h2>🆕 Discord Check-In Bot — Version 1.0.0</h2>
<p><strong>Release Date:</strong> October 2025<br>
<strong>Environment:</strong> Google Apps Script + Discord Webhooks + Google Sheets</p>
<h3>🚀 Overview</h3>
<p>Version 1.0.0 introduces the <strong>initial public release</strong> of the Discord Check-In Bot — a fully automated daily engagement system built on Google Apps Script. It integrates with Discord via webhooks and Google Sheets to track user check-ins, streaks, and leaderboards with minimal setup.</p>
<hr>
<h3>✨ Key Features</h3>
<h4>✅ Daily Check-In Automation</h4>
<ul>
<li>
<p>Posts a <strong>daily Discord message</strong> with a one-click check-in link.</p>
</li>
<li>
<p>Automatically generates and logs each user’s check-in entry to a Google Sheet.</p>
</li>
<li>
<p>Supports optional <strong>personalized links</strong> that auto-tag users by Discord ID.</p>
</li>
</ul>
<h4>🧮 Streak Tracking &amp; Logging</h4>
<ul>
<li>
<p>Tracks each user’s <strong>current streak</strong>, <strong>best streak</strong>, and <strong>last check-in date</strong>.</p>
</li>
<li>
<p>Automatically updates streaks when users check in consecutively.</p>
</li>
<li>
<p>Breaks and resets streaks if a day is missed.</p>
</li>
<li>
<p>Stores a detailed <strong>Checkins log</strong> for auditing and backfill support.</p>
</li>
</ul>
<h4>🌐 Web App Integration</h4>
<ul>
<li>
<p>Includes a published <strong>Google Web App endpoint</strong> (<code inline="">doGet</code>) for direct check-ins.</p>
</li>
<li>
<p>Displays confirmation pages with streak stats and a version footer.</p>
</li>
<li>
<p>Built-in HTML sanitization (<code inline="">escapeHtml</code>) and friendly feedback UI.</p>
</li>
</ul>
<h4>💬 Discord Webhook Integration</h4>
<ul>
<li>
<p>Posts messages safely to Discord with <strong>automatic retries</strong> and <strong>rate limit handling (HTTP 429)</strong>.</p>
</li>
<li>
<p>Configurable via the <code inline="">Settings</code> sheet (<code inline="">DISCORD_WEBHOOK</code>, <code inline="">TIMEZONE</code>, etc.).</p>
</li>
<li>
<p>Supports posting daily check-ins, personalized links, and weekly leaderboards.</p>
</li>
</ul>
<h4>🏆 Weekly Leaderboard</h4>
<ul>
<li>
<p>Sorts users by <strong>current streak</strong> and <strong>best streak</strong>.</p>
</li>
<li>
<p>Posts a ranked top-10 leaderboard to Discord each week.</p>
</li>
<li>
<p>Encourages engagement and friendly competition.</p>
</li>
</ul>
<h4>🛠️ Admin &amp; Maintenance Tools</h4>
<ul>
<li>
<p><code inline="">adminBackfillStreaksFromLog()</code> — rebuilds streak data from the Checkins log.</p>
</li>
<li>
<p><code inline="">getWebAppUrl_()</code> — resolves the deployed web app URL or falls back to <code inline="">WEBAPP_URL</code> in settings.</p>
</li>
<li>
<p>Helpful error handling with clear messages for missing sheets or config keys.</p>
</li>
</ul>
<hr>
<h3>⚙️ Sheets Structure</h3>

Sheet | Purpose | Required Columns
-- | -- | --
Users | Tracks user streaks | userId, username, currentStreak, bestStreak, lastCheckin
Checkins | Daily log of check-ins | Timestamp, Date, userId, username, Source
Settings | Config & URLs | DISCORD_WEBHOOK, WEBAPP_URL, TIMEZONE


<hr>
<h3>🔒 Reliability Improvements</h3>
<ul>
<li>
<p>Added exponential backoff retries for all webhook posts.</p>
</li>
<li>
<p>Handles Discord rate limits gracefully via the <code inline="">retry_after</code> header.</p>
</li>
<li>
<p>Ensures no crash on transient network or API failures.</p>
</li>
<li>
<p>Defensive validation for missing or misnamed Sheets/tabs.</p>
</li>
</ul>
<hr>
<h3>🧾 Version Footer</h3>
<p>All user-facing pages and Discord posts include a version tag (e.g., <code inline="">_v1.0.0_</code>) for traceability and debugging.</p>
<hr>
<h3>🧩 Next Planned Enhancements (v1.1.0+)</h3>
<ul>
<li>
<p>🎯 Optional daily tokens or user authentication for check-ins.</p>
</li>
<li>
<p>📊 Enhanced leaderboard with streak trends and badges.</p>
</li>
<li>
<p>📅 Scheduled triggers for daily/weekly posting automation.</p>
</li>
<li>
<p>📨 Multi-channel support (separate leaderboards per server or role).</p>
</li>
</ul>
<hr>
<p><strong>Developed by:</strong> Runningpico<br>
<strong>Project Type:</strong> Discord Engagement Automation (Google Apps Script)<br>
<strong>Version:</strong> <code inline="">v1.0.0</code></p>
<hr>