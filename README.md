# CRA Job Alert Bot

Checks for new **Clinical Research Associate / CRA** job postings in India every
30 minutes and emails you the moment one appears — runs free, 24/7, on GitHub's
servers (your laptop can be off).

It uses the official **Adzuna Jobs API** (legitimate, free, no scraping —
scraping LinkedIn/Naukri directly isn't possible and risks account bans).

---

## Setup (about 15 minutes, one-time)

### 1. Get a free Adzuna API key
1. Go to https://developer.adzuna.com/ and click **Register**.
2. After signing up, go to your dashboard — you'll see an **App ID** and
   **App Key**. Copy both.

### 2. Get a Gmail "App Password" (so the script can send from your Gmail)
1. Go to https://myaccount.google.com/security
2. Turn on **2-Step Verification** if it isn't already on.
3. Go to https://myaccount.google.com/apppasswords
4. Create an app password (name it e.g. "job-alert-bot"). Copy the 16-character
   password shown — you won't see it again.
   *(You can use any Gmail account for sending — doesn't have to be your main one.)*

### 3. Create a GitHub repo and upload these files
1. Go to https://github.com/new — create a repo, e.g. `cra-job-alerts`.
   - **Public or Private both work.** Private is fine too — this workflow uses
     very few Action minutes (well under GitHub's free 2,000 min/month even
     for private repos).
2. Upload all the files in this folder (`job_alert.py`, `requirements.txt`,
   `seen_jobs.json`, `.github/workflows/job_alert.yml`, this `README.md`) to
   the repo — either by drag-and-drop on the GitHub website ("Add file" →
   "Upload files"), or via git:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/YOUR_USERNAME/cra-job-alerts.git
   git push -u origin main
   ```

### 4. Add your secrets to the repo
In your repo: **Settings → Secrets and variables → Actions → New repository secret**.
Add each of these one at a time:

| Secret name          | Value                                      |
|-----------------------|---------------------------------------------|
| `ADZUNA_APP_ID`       | your Adzuna App ID                          |
| `ADZUNA_APP_KEY`      | your Adzuna App Key                         |
| `EMAIL_ADDRESS`       | the Gmail address sending the alert         |
| `EMAIL_APP_PASSWORD`  | the 16-character app password from step 2   |
| `TO_EMAIL`            | the email address you want alerts sent to (can be the same as `EMAIL_ADDRESS`) |

### 5. Test it
Go to the **Actions** tab in your repo → click **CRA Job Alert** on the left →
click **Run workflow** → **Run workflow** (green button). After ~30 seconds,
check the run log. If it succeeds, you'll get an email the first time it finds
any matching jobs (the very first run will likely email you a big batch since
everything is "new" — after that, you'll only get alerts for genuinely new
postings).

From then on it runs automatically every 30 minutes, forever, for free.

---

## Customizing your search

Open `job_alert.py` and edit the `SEARCHES` list near the top — add or remove
keywords/locations as you like, e.g.:

```python
SEARCHES = [
    {"what": "Clinical Research Associate", "where": ""},
    {"what": "Senior CRA", "where": ""},
    {"what": "Clinical Research Associate", "where": "Chennai"},
]
```

Commit the change and push — the next scheduled run will use your new search terms.

---

## Also set up LinkedIn's own Job Alerts (do this too — it's instant and free)

This bot covers jobs aggregated by Adzuna, but LinkedIn itself is still one of
the biggest sources for CRA roles in India, and only LinkedIn can alert you on
LinkedIn-exclusive postings. Since you already have Premium:

1. Go to **LinkedIn → Jobs → search "Clinical Research Associate"**, filter by
   location (India / specific cities) and experience level.
2. Click **Create job alert** (toggle at the top of results) and set it to
   **"Every day"** or as-it-happens if offered.
3. In **Settings → Notifications**, make sure job alert emails/push notifications
   are turned on.
4. Turn on **"Open to work"** (visible to recruiters only) with "Clinical
   Research Associate" as a target title — this alone often gets CRO/pharma
   recruiters reaching out to you directly, which is usually faster than
   applying cold.

Using both together (LinkedIn's native alerts + this bot watching the wider
web) gives you the fastest possible coverage without violating anyone's terms
of service.
