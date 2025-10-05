Release Notes for
# QOTD 1.0.1

## 🧾 Release Notes — Google Apps Script: Daily Discord Question Poster

**Version:** 1.0.1
**Release Date:** October 2025
**Author:** gitkevinsudo

### 🎯 Summary

This release updates the Daily Discord Question Poster automation for improved reliability, cleaner logging, and webhook-based status alerts. It removes unnecessary date-tracking in the sheet while keeping all posting and refill logic intact.

---

### 🚀 New Features & Improvements

#### 1. **Secondary Webhook for Alerts**

* Added a new configuration variable `ADMIN_ALERT_WEBHOOK`.
* All status notifications (low question stock, refills, and errors) are now sent directly to this **secondary Discord webhook** instead of email.
* This provides instant visibility in Discord without relying on email alerts.

#### 2. **Refill Logic Only When Out of Questions**

* The script now checks remaining unposted questions before every run.
* If **remaining = 0**, it automatically:

  * Randomly selects **25 new questions** from the first 100 rows.
  * Appends them to the end of the sheet.
  * Sends a webhook alert confirming the refill.

#### 3. **Threshold Alerts**

* When the number of remaining questions hits **25, 10, or 1**, the script sends a one-time alert message to the secondary webhook.
* Prevents duplicate notifications for the same threshold.

#### 4. **Simplified Sheet Columns**

* Removed the “Posted Date” column (previously column C).
* Now only two columns are required:

  * **Column A:** Question text
  * **Column B:** “Yes” if already posted

#### 5. **Improved Logging**

* Each successful post appends a timestamped entry to `DiscordPostLog.txt` in Google Drive.
* Log includes post time, row number, and question text for auditability.

#### 6. **Performance & Reliability**

* Uses a single bulk read for all rows (faster than row-by-row reads).
* Includes rate-limit and retry handling for Discord 429/5xx errors.
* Uses `LockService` to prevent overlapping executions if multiple triggers fire.

---

### ⚙️ Configuration Variables

| Variable              | Description                                         |
| --------------------- | --------------------------------------------------- |
| `SHEET_NAME`          | Name of the Google Sheet containing the questions   |
| `QUESTION_COLUMN`     | Column index for the question text (default: 1)     |
| `POSTED_COLUMN`       | Column index for “Yes” marker (default: 2)          |
| `WEBHOOK_URL`         | Primary Discord webhook for posting daily questions |
| `ADMIN_ALERT_WEBHOOK` | Secondary webhook for stock/error alerts            |
| `LOG_FILE_NAME`       | Google Drive text file for post logs                |
| `SCRIPT_PROPERTY_KEY` | Internal key tracking the last post date            |
| `LAST_ALERTED_KEY`    | Internal key tracking the last stock alert sent     |

---

### 🧰 Upgrade Notes

* **No migration required** — existing sheet continues working.
* Ensure your secondary Discord webhook URL is valid and active before deployment.

---

### ✅ Next Steps / Future Enhancements

* Add rich **embed-style alerts** (color-coded messages for warnings/refills).
* Dashboard summary (e.g., total questions posted, average daily usage).
* Adding the ability to make webhook have 