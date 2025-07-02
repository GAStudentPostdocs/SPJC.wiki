# 🔧 Repository Management Instructions

Most of the time, the manager of this repository won't need to take any action—everything should run automatically. However, occasionally a manual adjustment might be necessary, or the manager role may need to be handed over. This page outlines how to perform those tasks.

---

## ➕ Adding a New Member

When a new person is added to the spreadsheet:

1. Make sure the **order number** is incremented correctly.
2. Verify the **"Added on"** date is accurate.
3. Adjust the **"Phase Offset"** cell for the new entry using trial and error until the schedule on the `Schedule` sheet correctly with the expected (previously decided) next moderator.

---

## ➖ Removing a Member

Members can be removed upon request or if they fail to select a paper for two of their scheduled turns. To remove someone:

1. In the `Schedule` sheet, copy all rows **up to the current week** (`⌃` + `C` or `⌘` + `C`), then paste them **in place as "Values only"** (`⌃` + `⇧` + `V` or `⌘` + `⇧` + `V`). This locks the entries by removing formula-based content.
2. Delete the member's row from the `List` sheet.
3. Adjust the **order column** to remove the gap.
4. Update the **Phase Offset** in the final entry to ensure the schedule begins correctly from the next week with the expected (previously decided) next moderator.

---

## 🔁 Re-enabling the "Send Emails" Workflow

GitHub may automatically disable scheduled (`cron`) actions on public repositories after prolonged inactivity. This includes the **"Send Emails"** workflow.

To re-enable:

1. Visit the ["Send Emails" workflow page](https://github.com/GAStudentPostdocs/SPJC/actions/workflows/sendEmail.yml).
2. Look for the **"Enable workflow"** button—click it. If it’s not visible, click the three-dot menu (⋯) in the top-right corner and select **"Enable workflow"**.

> ℹ️ GitHub sends a notification to the repository owner when this happens. Be sure to monitor your GitHub notifications.

---
## 🧪 Manually Running or Testing the Workflow

To manually run or test the “Send Emails” workflow:
1. Go to the [workflow page](https://github.com/GAStudentPostdocs/SPJC/actions/workflows/sendEmail.yml).
2. Click “Run workflow”.
3. A checkbox will appear to mark the run as a test. If selected, emails will not be sent to the full list, only a test email will be sent to the mailer itsef.

## 🔐 Required Secrets for the “Send Emails” Workflow

This workflow requires the following [GitHub Actions secrets](https://github.com/GAStudentPostdocs/SPJC/settings/secrets/actions):

| Secret Name          | Description |
|----------------------|-------------|
| `GSHEET_ID`          | The spreadsheet ID—found between `/d/` and `/edit?` in the spreadsheet URL. |
| `GSHEET_CLIENT_EMAIL`| Email address of the service account with access to the spreadsheet. |
| `GSHEET_PRIVATE_KEY` | Private key of the service account. |
| `MAIL_USERNAME`      | Gmail address used to send SPJC emails. |
| `MAIL_PASSWORD`      | App-specific password for the Gmail account. [Instructions to generate it](https://support.google.com/accounts/answer/185833?sjid=8466789168369473379-NC&authuser=1). |
| `ZOOM_DETAILS`      | Physical location and zoom link for the journal club. |

> 🔐 These secrets rarely need to be updated unless you change the spreadsheet or mail account.

### 🛠️ Setting Up Credentials

#### 1. Create a Google Service Account

1. Go to the [Google Cloud Console](https://console.cloud.google.com/) using the SPJC Google account.
2. Enable the **Google Sheets API** in the **Library** section.
3. In the **Credentials** section, click **Create Credentials → Service Account**.
4. Download the generated JSON file containing the service account credentials.
5. Extract:
   - `client_email` (long, auto-generated email address)
   - `private_key` (RSA key that begins with `-----BEGIN PRIVATE KEY-----\n`)

#### 2. Share the Spreadsheet with the Service Account

1. Open the spreadsheet and click **"Share"**.
2. Add the `client_email` from the JSON file with **read access**.

#### 3. Add the Secrets to GitHub

1. Go to the [GitHub Actions secrets page](https://github.com/GAStudentPostdocs/SPJC/settings/secrets/actions).
2. Add secrets for:
   - `GSHEET_CLIENT_EMAIL`
   - `GSHEET_PRIVATE_KEY`
   - `GSHEET_ID`
   - `MAIL_USERNAME`
   - `MAIL_PASSWORD`
   - `ZOOM_DETAILS`

---
## 🔄 Transferring Management

If the manager of this repository changes, complete the following:

### 1. Grant Access to SPJC Mailer Account

To hand off access to the SPJC mailer account to a new manager, follow these steps carefully.

#### 🔑 Step 1: Share Login Credentials Securely

- Provide the new manager with the **SPJC mailer Gmail address and password**.
- **Do not** share these credentials publicly or over insecure channels.

#### 📫 Step 2: Update the Recovery Email

To ensure the new manager can recover the account if needed, update the recovery email:

1. Log in to the SPJC mailer Google account at [https://myaccount.google.com](https://myaccount.google.com).
2. In the left sidebar, click **Security**.
3. Scroll to the **"Ways we can verify it's you"** section.
4. Click on **Recovery email**.
5. Re-enter the account password if prompted.
6. Enter the **new manager's email address** as the recovery email.
7. Click **Save**.

#### ✅ **Best Practices:**

- Use a personal institutional email (not a shared one) as the recovery email.
- Let the new manager confirm they’ve received a **verification email** from Google and accepted it.
- Optionally, update the **recovery phone number** in the same section, or remove it if it's outdated.

### 2. Grant Admin Access on GitHub

1. Visit [Settings > Collaborators and teams](https://github.com/GAStudentPostdocs/SPJC/settings/access).
2. Click **"Add people"**.
3. Enter the new manager’s GitHub username.
4. Set their role to **Admin**.
5. Click **"Send invitation"**.

### 3. Update the Wiki Contact Info

Edit the [wiki home page](https://github.com/GAStudentPostdocs/SPJC/wiki#to-get-added) to update the manager's email address so people know whom to contact to get added to the list.

### 4. Share This Documentation

Ensure the new manager reads this wiki page fully to understand how to manage the system.