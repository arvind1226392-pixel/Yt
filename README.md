# Reels Relay — Instagram → YouTube automation (your own content only)

This automates re-publishing **your own** Instagram videos to **your own**
YouTube channel, with an AI-written title and description, once a day.

**Important:** This is built for reposting content you own or have the
rights to. Using it to download and re-upload other people's videos
violates Instagram's and YouTube's Terms of Service and copyright law.

## How it actually runs

GitHub Pages only serves static files — it can't run a scheduled background
job on its own. The automation itself runs on **GitHub Actions** (free,
included with any GitHub repo), on a daily cron schedule. `index.html` is
just the dashboard that shows you what's happened.

```
Instagram (your account) → download → AI writes title/description → YouTube upload
                                                        ↓
                                          data/log.json → index.html dashboard
```

## File overview

| File | Purpose |
|---|---|
| `index.html` | Dashboard — shows pipeline status and upload history. Deploy via GitHub Pages. |
| `config.json` | Your Instagram username, YouTube upload settings |
| `data/log.json` | Auto-updated log of every video processed |
| `scripts/main.py` | The daily pipeline: download → AI caption → upload |
| `scripts/ai_caption.py` | Calls an OpenAI-compatible AI API to write the title/description |
| `scripts/youtube_upload.py` | Uploads the video via the YouTube Data API |
| `scripts/get_instagram_session.py` | Run once locally to log into Instagram |
| `scripts/get_youtube_refresh_token.py` | Run once locally to authorize YouTube |
| `.github/workflows/daily-upload.yml` | The cron job that runs everything daily |

## Setup

### 1. Push this to GitHub
Create a new repo and push all these files to it.

### 2. Turn on GitHub Pages
Repo Settings → Pages → Deploy from branch → select `main` and `/ (root)`.
Your dashboard will be live at `https://yourusername.github.io/reponame/`.

### 3. Get your Instagram session (run locally, once)
```bash
pip install instaloader
python scripts/get_instagram_session.py your_instagram_username
```
This logs in (handles 2FA if needed) and prints two values you'll save as
GitHub secrets in step 5. Logging in fresh from a server every day is what
gets accounts flagged, so this reuses one saved session instead.

### 4. Get YouTube API access (run locally, once)
1. Go to [Google Cloud Console](https://console.cloud.google.com/), create a project.
2. Enable the **YouTube Data API v3**.
3. Create OAuth credentials → Application type **Desktop app** → download the JSON.
4. Save it in this folder as `client_secret.json`.
5. Run:
   ```bash
   pip install google-auth-oauthlib
   python scripts/get_youtube_refresh_token.py
   ```
6. A browser window opens — sign in with the Google account that owns your
   YouTube channel and approve access. Three values print out.

### 5. Add GitHub repo secrets
Repo Settings → Secrets and variables → Actions → New repository secret.
Add each of these:

| Secret name | Value |
|---|---|
| `INSTAGRAM_USERNAME` | from step 3 |
| `INSTAGRAM_SESSION_B64` | from step 3 |
| `YOUTUBE_CLIENT_ID` | from step 4 |
| `YOUTUBE_CLIENT_SECRET` | from step 4 |
| `YOUTUBE_REFRESH_TOKEN` | from step 4 |
| `AI_API_KEY` | *(optional)* your OpenAI-compatible API key |
| `AI_API_URL` | *(optional)* defaults to OpenAI's endpoint if unset |
| `AI_MODEL` | *(optional)* defaults to `gpt-4o-mini` if unset |

If you skip the `AI_*` secrets, titles/descriptions are still generated
using a clean template — the pipeline never breaks from a missing AI key.

### 6. Edit config.json
Set `instagram_username` to your own handle and adjust `youtube_privacy_status`,
`youtube_tags`, etc. to taste.

### 7. Done
The workflow runs automatically every day at 09:00 UTC (edit the `cron`
line in `.github/workflows/daily-upload.yml` to change the time). You can
also trigger it manually any time from the repo's **Actions** tab →
**Daily Instagram to YouTube Upload** → **Run workflow**.

## Limits worth knowing

- **YouTube quota:** the default daily API quota is 10,000 units, and one
  upload costs ~1,600, so you can comfortably upload a handful of videos a
  day — this is set to 1 per run by default (`max_posts_per_run` in
  `config.json`).
- **Instagram automation risk:** even with your own account, frequent
  automated access can trigger checkpoints. Keep `max_posts_per_run` low and
  don't run this more than once a day.
- **Secrets stay secret:** never commit `client_secret.json`, `.session`
  files, or `token.json` — they're already in `.gitignore`.
